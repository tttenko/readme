```java
package ru.sber.prm.sdex.kafka.meta

import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import feign.FeignException
import feign.RetryableException
import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.common.TopicPartition
import org.slf4j.LoggerFactory
import org.springframework.beans.factory.annotation.Value
import org.springframework.dao.DataAccessException
import org.springframework.kafka.support.Acknowledgment
import org.springframework.kafka.support.KafkaHeaders
import org.springframework.kafka.support.KafkaNull
import org.springframework.messaging.Message
import org.springframework.retry.support.RetryTemplate
import org.springframework.stereotype.Component
import org.springframework.transaction.TransactionException
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import java.io.IOException
import java.time.Duration

/**
 * Обрабатывает входящие Kafka-сообщения интеграции с META.
 *
 * Выполняет десериализацию, исключение запрещённых атрибутов,
 * передачу данных в AI Backend и повторную обработку временных ошибок.
 *
 * Подтверждает Kafka offset после успешной обработки сообщения
 * или сохранения окончательной ошибки в журнале интеграции.
 */
@Component
class MetaKafkaMessageProcessor(
    private val objectMapper: ObjectMapper,
    private val storage: MetaIntegrationStorageService,
    private val progress: MetaPartitionProgress,
    @Value("\${meta.kafka.retry.max-attempts:4}") maxAttempts: Int,
    @Value("\${meta.kafka.retry.interval-ms:1000}") intervalMs: Long
) {

    private val log = LoggerFactory.getLogger(javaClass)

    private val reader = objectMapper.reader()
        .with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)

    private val retry = RetryTemplate.builder()
        .maxAttempts(maxAttempts)
        .fixedBackoff(intervalMs)
        .retryOn(TemporaryFailure::class.java)
        .build()

    /**
     * Обрабатывает Kafka-сообщение в потоке потребителя.
     *
     * При успешной обработке закрывает ранее зарегистрированную ошибку.
     * При окончательной ошибке сохраняет диагностические данные в БД.
     *
     * @param message входящее сообщение Kafka
     * @param source источник данных META
     * @param sender функция передачи сообщения в AI Backend
     */
    fun process(
        message: Message<*>,
        source: MetaMessageSource,
        sender: (ObjectNode) -> Unit
    ) {
        val headers = message.headers

        val topic = requireNotNull(headers[KafkaHeaders.RECEIVED_TOPIC] as? String)
        val partition = requireNotNull(headers[KafkaHeaders.RECEIVED_PARTITION] as? Int)
        val offset = requireNotNull(headers[KafkaHeaders.OFFSET] as? Long)
        val consumer = requireNotNull(headers[KafkaHeaders.CONSUMER] as? Consumer<*, *>)
        val ack = requireNotNull(headers[KafkaHeaders.ACKNOWLEDGMENT] as? Acknowledgment)

        val group = consumer.groupMetadata().groupId()

        val failure = forward(message.payload, source, sender)

        try {
            if (failure == null) {
                storage.markResolved(group, topic, partition, offset)
            } else {
                storage.saveError(
                    consumerName = group,
                    topic = topic,
                    partition = partition,
                    offset = offset,
                    recordKey = (headers[KafkaHeaders.RECEIVED_KEY] as? String)
                        ?.takeIf { UUID_KEY.matches(it) },
                    retryCount = failure.attempts,
                    errorCode = failure.code,
                    errorDescription = failure.description,
                    payload = failure.payload
                )

                log.warn(
                    "META consumerName={} topic={} partition={} offset={} attempts={} code={} reason={}",
                    group,
                    topic,
                    partition,
                    offset,
                    failure.attempts,
                    failure.code,
                    failure.description.lineSequence().first()
                )
            }
        } catch (ex: RuntimeException) {
            if (ex !is DataAccessException && ex !is TransactionException) {
                throw ex
            }

            log.error(
                "META storage failure consumerName={} topic={} partition={} offset={} type={}",
                group,
                topic,
                partition,
                offset,
                ex.javaClass.simpleName
            )

            ack.nack(Duration.ofSeconds(5))

            return
        }

        ack.acknowledge()

        progress.afterAck(
            consumer,
            group,
            TopicPartition(topic, partition)
        )
    }

    /**
     * Десериализует входящее сообщение и передаёт его в AI Backend.
     *
     * Исключает атрибуты К2 до передачи и сохранения диагностических данных.
     * Пропускает сообщения НСИ из необрабатываемых справочников.
     *
     * @param raw исходное содержимое Kafka-сообщения
     * @param source источник данных META
     * @param sender функция передачи сообщения в AI Backend
     * @return окончательная ошибка или null при успешной обработке
     */
    private fun forward(
        raw: Any,
        source: MetaMessageSource,
        sender: (ObjectNode) -> Unit
    ): Failure? {
        if (raw is KafkaNull) {
            return Failure(
                code = "INVALID_PAYLOAD",
                description = "Пустое сообщение META"
            )
        }

        if (raw !is ByteArray) {
            return Failure(
                code = "INVALID_PAYLOAD",
                description = "Ожидался ByteArray, получен ${raw.javaClass.simpleName}"
            )
        }

        val payload = try {
            reader.readTree(raw)
        } catch (ex: IOException) {
            return Failure(
                code = "INVALID_JSON",
                description = "Некорректный JSON, байт=${raw.size}, тип=${ex.javaClass.simpleName}"
            )
        }

        if (payload !is ObjectNode) {
            return Failure(
                code = "INVALID_PAYLOAD",
                description = "Ожидался JSON-объект, байт=${raw.size}"
            )
        }

        for (field in source.excludedFields) {
            payload.remove(field)
        }

        if (source == MetaMessageSource.NSI) {
            val directory = payload.get("directory")?.textValue()

            if (!directory.isNullOrBlank() && directory !in NSI_DIRECTORIES) {
                return null
            }
        }

        val result = try {
            retry.execute<Failure?, RuntimeException> { context ->
                val attempt = context.retryCount + 1

                try {
                    sender(payload)

                    null
                } catch (ex: FeignException) {
                    val status = ex.status()
                    val connection = ex is RetryableException && status == -1

                    if (!connection && status !in 400..599) {
                        throw ex
                    }

                    val failure = if (connection) {
                        Failure(
                            code = "FEIGN_CONNECTION_ERROR",
                            description = "Ошибка соединения с AI Backend",
                            attempts = attempt
                        )
                    } else {
                        backendFailure(ex, source, attempt)
                    }

                    if (connection || status in TEMPORARY_STATUSES) {
                        throw TemporaryFailure(failure)
                    }

                    failure
                }
            }
        } catch (ex: TemporaryFailure) {
            ex.failure
        }

        return result?.let {
            it.copy(payload = objectMapper.writeValueAsBytes(payload))
        }
    }

    /**
     * Формирует описание ошибки на основании стандартного ответа AiErrorDetails.
     *
     * Сохраняет технический код, сведения о проблемных полях
     * и безопасную диагностическую информацию.
     *
     * @param ex исключение Feign-клиента
     * @param source источник данных META
     * @param attempt номер попытки обработки
     * @return сведения для регистрации ошибки интеграции
     */
    private fun backendFailure(
        ex: FeignException,
        source: MetaMessageSource,
        attempt: Int
    ): Failure {
        val status = ex.status()

        val error = try {
            val body = ex.responseBody().orElse(null)

            if (body != null && body.remaining() in 1..65536) {
                val bytes = ByteArray(body.remaining())

                body.duplicate().get(bytes)

                reader.readTree(bytes) as? ObjectNode
            } else {
                null
            }
        } catch (ex: IOException) {
            null
        }

        val code = error?.get("errorCode")
            ?.textValue()
            ?.takeIf { ERROR_CODE.matches(it) }
            ?: "FEIGN_$status"

        val technicalDetails = error?.get("message")
            ?.textValue()
            ?.takeIf {
                code == "META_PROCESSING_ERROR" &&
                    it.length <= 2048 &&
                    TECHNICAL_DETAILS.matches(it)
            }

        val fields = error?.get("fieldErrors")
            ?.takeIf { it.isArray }
            ?.mapNotNull { it.get("key")?.textValue() }
            ?.filter { it in VALIDATION_FIELDS }
            ?.distinct()
            .orEmpty()

        val reason = when {
            fields.isNotEmpty() -> "Ошибка валидации полей: ${fields.joinToString()}"
            status == 400 -> "Некорректные данные запроса"
            status == 401 -> "Ошибка межсервисной аутентификации"
            status == 403 -> "Отсутствуют права доступа"
            status == 404 -> "Ресурс не найден"
            status == 408 -> "Превышено время ожидания запроса"
            status == 429 -> "Превышен лимит запросов"
            status == 502 -> "Ошибка шлюза"
            status == 503 -> "AI Backend недоступен"
            status == 504 -> "Превышено время ожидания ответа AI Backend"
            status >= 500 -> "Внутренняя ошибка AI Backend"
            else -> "Запрос отклонён"
        }

        return Failure(
            code = code,
            description = buildString {
                append("$source, AI Backend HTTP $status. $reason")
                technicalDetails?.let { append("\n").append(it) }
            },
            attempts = attempt
        )
    }

    /**
     * Сведения об окончательной ошибке обработки Kafka-сообщения.
     *
     * @property code технический код ошибки
     * @property description диагностическое описание
     * @property attempts количество выполненных попыток
     * @property payload очищенное содержимое сообщения
     */
    private data class Failure(
        val code: String,
        val description: String,
        val attempts: Int = 1,
        val payload: ByteArray? = null
    )

    /** Временная ошибка, допускающая повторную обработку сообщения. */
    private class TemporaryFailure(
        val failure: Failure
    ) : RuntimeException(failure.code)

    private companion object {

        /** Допустимый формат технического кода ошибки. */
        val ERROR_CODE = Regex("[A-Za-z0-9][A-Za-z0-9_.-]{0,127}")

        /** Формат безопасного технического описания ошибки. */
        val TECHNICAL_DETAILS = Regex(
            """exceptions=[A-Za-z0-9_.$]+(?: -> [A-Za-z0-9_.$]+)*(?:; SQLSTATE=[A-Z0-9]{5})?"""
        )

        /** Поддерживаемые справочники META НСИ. */
        val NSI_DIRECTORIES = setOf(
            "ai_agent_status",
            "as_criticality_type",
            "as_status_type"
        )

        /** Наименования полей, разрешённые для диагностики. */
        val VALIDATION_FIELDS = setOf(
            "id",
            "guid",
            "date_last_change",
            "module_control_object_id",
            "directory",
            "ck_id",
            "ct_modify",
            "cl_active",
            "cl_deleted"
        )

        /** HTTP-статусы, допускающие повторную обработку. */
        val TEMPORARY_STATUSES = setOf(
            408, 429, 500, 502, 503, 504
        )

        /** Допустимый формат ключа Kafka-сообщения. */
        val UUID_KEY = Regex(
            "(?i)[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}"
        )
    }
}

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.meta.MetaAiAgentDto
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.FieldError
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Сохраняет актуальное состояние AI-агента META
 * и инициирует пересчёт его связей с инициативами.
 *
 * Обеспечивает атомарное обновление снимка,
 * связанных объектов и истории изменений.
 */
@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /**
     * Обрабатывает новую версию AI-агента META.
     *
     * Перед сохранением снимка фиксирует прежнюю связь,
     * CROSSGOAL и GUID модуля объекта управления.
     *
     * Пересчитывает затронутые инициативы и регистрирует
     * фактические изменения пользовательских данных.
     *
     * @param payload полное актуальное состояние AI-агента
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val sanitizedPayload = MetaSnapshotSanitizer.sanitizeAgent(payload)

        val aiAgent = metaPayloadMapper.mapAiAgent(sanitizedPayload)

        validate(aiAgent)

        val metaAgentGuid = requireNotNull(aiAgent.id)

        val sourceChangedAt = MetaSnapshotVersionPolicy.normalize(
            requireNotNull(aiAgent.dateLastChange)
        )

        metaSnapshotLockService.lockSynchronization()

        metaSnapshotLockService.lock(
            namespace = "meta_ai_agent_state",
            objectKey = metaAgentGuid.toString()
        )

        val existingState = metaAiAgentStateRepository
            .findById(metaAgentGuid)
            .orElse(null)

        if (existingState != null) {
            val sameContent = existingState.rawPayload == sanitizedPayload

            val shouldUpdate = MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "AI_AGENT",
                objectId = metaAgentGuid,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = sameContent
            )

            if (!shouldUpdate) return
        }

        val previous = metaAiObjectSynchronizationService.capturePreviousState(
            guid = metaAgentGuid,
            crossgoal = existingState?.crossgoal,
            moduleGuid = existingState?.moduleControlObjectId
        )

        val affectedInitiativeIds = metaAiObjectSynchronizationService.affectedByAi(
            metaAgentGuid,
            aiAgent.crossgoal
        ) + setOfNotNull(previous.initiativeId)

        val before = metaAiObjectsHistoryService.captureVisibleState(
            affectedInitiativeIds
        )

        val state = metaPayloadMapper.toAiAgentState(
            dto = aiAgent,
            payload = sanitizedPayload,
            sourceChangedAt = sourceChangedAt,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaAiAgentStateRepository.saveAndFlush(state)

        metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
            metaAgentGuid = metaAgentGuid,
            previous = previous,
            reason = MetaRecalculationReason.AGENT_SNAPSHOT
        )

        metaAiObjectsHistoryService.writeMetaSyncEvents(
            before,
            affectedInitiativeIds
        )

        log.info(
            "META AI agent state processed: id={}, moduleChanged={}, version={}, operation={}",
            metaAgentGuid,
            previous.moduleGuid != state.moduleControlObjectId,
            sourceChangedAt,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Проверяет обязательные технические атрибуты сообщения AI-агента.
     *
     * @param aiAgent входящие данные AI-агента
     * @throws AiBadRequestException при отсутствии обязательных атрибутов
     */
    private fun validate(aiAgent: MetaAiAgentDto) {
        val missingFields = buildList {
            if (aiAgent.id == null) add("id")
            if (aiAgent.dateLastChange == null) add("date_last_change")
        }

        if (missingFields.isEmpty()) return

        val operationDetails = "Валидация сообщения ИИ-агента META"

        val fieldErrors = missingFields.map { field ->
            FieldError(
                key = field,
                messages = listOf(
                    MessageFormat.format(
                        messageProvider[META_REQUIRED_FIELD],
                        "META AI Agent",
                        field
                    )
                )
            )
        }

        val errorMessage = fieldErrors
            .flatMap { it.messages }
            .joinToString(", ")

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails,
            fieldErrors = fieldErrors
        )
    }
}

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.synchronization.MetaAiObjectRelationService
import ru.sber.prm.service.meta.synchronization.MetaInitiativeLookupService
import ru.sber.prm.service.meta.synchronization.MetaLocalObjectReconciliationService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import java.util.UUID

/**
 * Состояние AI-агента и его привязки до сохранения нового снимка.
 *
 * @property agentGuid GUID AI-агента
 * @property relationId идентификатор действующей связи
 * @property initiativeId идентификатор связанной инициативы
 * @property relationCrossgoal сохранённый ключ действующей связи
 * @property agentCrossgoal CROSSGOAL предыдущего снимка
 * @property moduleGuid GUID предыдущего модуля объекта управления
 */
data class PreviousMetaAgentState(
    val agentGuid: UUID,
    val relationId: Long?,
    val initiativeId: Long?,
    val relationCrossgoal: String?,
    val agentCrossgoal: String?,
    val moduleGuid: UUID?
)

/**
 * Причина пересчёта связей AI-агентов.
 *
 * Снятие действующей привязки допускается при обработке
 * новой версии снимка AI согласно правилам BE-9.
 */
enum class MetaRecalculationReason {
    AGENT_SNAPSHOT,
    CONTROL_OBJECT,
    INITIATIVE
}

/**
 * Управляет синхронизацией связанных AI-объектов инициатив.
 *
 * Использует единый алгоритм пересчёта при изменении
 * AI, EDAS, источников CROSSGOAL и локальных КЭ.
 */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectSynchronizationService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val initiativeLookup: MetaInitiativeLookupService,
    private val affectedInitiatives: MetaAffectedInitiativesService,
    private val relationService: MetaAiObjectRelationService,
    private val reconciliationService: MetaLocalObjectReconciliationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService
) {

    /**
     * Фиксирует прежнюю связь AI-агента до сохранения нового снимка.
     *
     * @param guid GUID AI-агента
     * @param crossgoal CROSSGOAL предыдущего снимка
     * @param moduleGuid GUID предыдущего модуля
     * @return неизменяемое представление предыдущего состояния
     */
    fun capturePreviousState(
        guid: UUID,
        crossgoal: String?,
        moduleGuid: UUID?
    ): PreviousMetaAgentState {
        metaSnapshotLockService.lockSynchronization()

        val relation = findActiveRelation(guid)

        return PreviousMetaAgentState(
            agentGuid = guid,
            relationId = relation?.id,
            initiativeId = relation?.initiative?.id,
            relationCrossgoal = relation?.crossgoal,
            agentCrossgoal = crossgoal,
            moduleGuid = moduleGuid
        )
    }

    /**
     * Пересчитывает прежнюю и целевую инициативы
     * после принятия новой версии AI-агента.
     */
    fun synchronizeByMetaAgentId(
        metaAgentGuid: UUID,
        previous: PreviousMetaAgentState,
        reason: MetaRecalculationReason
    ): Set<Long> {
        require(
            previous.agentGuid == metaAgentGuid &&
                reason == MetaRecalculationReason.AGENT_SNAPSHOT
        )

        metaSnapshotLockService.lockSynchronization()

        return synchronizeAgents(
            guids = listOf(metaAgentGuid),
            reason = reason,
            previous = previous
        )
    }

    /**
     * Пересчитывает агентов объекта управления EDAS
     * с сохранением действующих привязок.
     */
    fun synchronizeByControlObjectGuid(
        controlObjectGuid: UUID
    ): Set<Long> =
        synchronizeByControlObjectGuid(controlObjectGuid, emptySet())

    /**
     * Пересчитывает связанных агентов и инициативы,
     * содержащие локальные КЭ объекта управления.
     */
    fun synchronizeByControlObjectGuid(
        controlObjectGuid: UUID,
        affectedInitiativeIds: Set<Long>
    ): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        val agents = metaAiAgentStateRepository
            .findAllByModuleControlObjectId(controlObjectGuid)

        val guids = agents
            .map { it.metaAgentGuid }
            .distinct()
            .sorted()

        return synchronizeAgents(
            guids = guids,
            reason = MetaRecalculationReason.CONTROL_OBJECT,
            initialIds = affectedInitiativeIds
        )
    }

    /** Повторяет поиск соответствий по указанным ключам CROSSGOAL. */
    fun synchronizeByCrossgoals(
        crossgoals: Set<String>
    ): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        val guids = initiativeLookup.findAgentsByKeys(crossgoals)

        return synchronizeAgents(
            guids,
            MetaRecalculationReason.INITIATIVE
        )
    }

    /**
     * Пересчитывает связи инициативы после изменения
     * локальных КЭ или данных Jira.
     */
    fun synchronizeByInitiative(
        initiativeId: Long,
        crossgoals: Set<String>
    ): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        return synchronizeInitiative(initiativeId, crossgoals)
    }

    /**
     * Выполняет изменение источников CROSSGOAL и пересчитывает
     * связи по предыдущему и актуальному ключам инициативы.
     *
     * Используется при изменении jira_issue или agent_jira_url.
     * Изменение данных и запись истории выполняются в одной транзакции.
     */
    fun <T> updateCrossgoalSources(
        initiativeId: Long,
        change: () -> T
    ): T {
        metaSnapshotLockService.lockSynchronization()

        val previousCrossgoal = initiativeLookup
            .resolveEffectiveCrossgoal(initiativeId)

        val result = change()

        initiativeMetaAiObjectRepository.flush()

        val currentCrossgoal = initiativeLookup
            .resolveEffectiveCrossgoal(initiativeId)

        val crossgoals = setOfNotNull(
            previousCrossgoal,
            currentCrossgoal
        )

        val affectedInitiativeIds = affectedInitiatives.findByInitiative(
            initiativeId,
            crossgoals
        )

        val before = metaAiObjectsHistoryService.captureVisibleState(
            affectedInitiativeIds
        )

        synchronizeInitiative(initiativeId, crossgoals)

        metaAiObjectsHistoryService.writeMetaSyncEvents(
            before,
            affectedInitiativeIds
        )

        return result
    }

    /** Возвращает инициативы, затронутые изменением агента META. */
    fun affectedByAi(
        guid: UUID,
        crossgoal: String?
    ): Set<Long> =
        affectedInitiatives.findByAgent(guid, crossgoal)

    /** Возвращает инициативы, затронутые изменением EDAS. */
    fun affectedByEdas(
        guid: UUID,
        ciSolutions: Set<String>
    ): Set<Long> =
        affectedInitiatives.findByControlObject(guid, ciSolutions)

    /** Возвращает действующие и потенциальные связи инициативы. */
    fun affectedByInitiative(
        initiativeId: Long,
        crossgoals: Set<String>
    ): Set<Long> =
        affectedInitiatives.findByInitiative(initiativeId, crossgoals)

    /** Определяет актуальный CROSSGOAL инициативы. */
    @Transactional(readOnly = true)
    fun resolveEffectiveCrossgoal(initiativeId: Long): String? =
        initiativeLookup.resolveEffectiveCrossgoal(initiativeId)

    /**
     * Находит связанных и потенциальных AI-агентов инициативы
     * и пересчитывает их связи.
     */
    private fun synchronizeInitiative(
        initiativeId: Long,
        crossgoals: Set<String>
    ): Set<Long> {
        val activeGuids = initiativeMetaAiObjectRepository
            .findActiveMetaAgentGuidsByInitiativeId(initiativeId)

        val currentCrossgoal = initiativeLookup
            .resolveEffectiveCrossgoal(initiativeId)

        val candidateGuids = initiativeLookup.findAgentsByKeys(
            crossgoals + listOfNotNull(currentCrossgoal)
        )

        val guids = (activeGuids + candidateGuids)
            .distinct()
            .sorted()

        return synchronizeAgents(
            guids = guids,
            reason = MetaRecalculationReason.INITIATIVE,
            initialIds = setOf(initiativeId)
        )
    }

    /**
     * Пересчитывает связи всех переданных AI-агентов,
     * после чего выполняет согласование локальных строк.
     */
    private fun synchronizeAgents(
        guids: List<UUID>,
        reason: MetaRecalculationReason,
        initialIds: Set<Long> = emptySet(),
        previous: PreviousMetaAgentState? = null
    ): Set<Long> {
        val affectedInitiativeIds = initialIds.toMutableSet()

        for (guid in guids) {
            synchronizeAgent(
                guid,
                reason,
                affectedInitiativeIds,
                previous
            )
        }

        reconciliationService.reconcileInitiatives(
            affectedInitiativeIds
        )

        return affectedInitiativeIds
    }

    /**
     * Обновляет действующую связь либо создаёт новую
     * при однозначном совпадении CROSSGOAL.
     *
     * Снимает привязку только при получении новой версии AI,
     * если CROSSGOAL отличается от сохранённого ключа связи
     * либо отсутствует.
     */
    private fun synchronizeAgent(
        guid: UUID,
        reason: MetaRecalculationReason,
        affected: MutableSet<Long>,
        previous: PreviousMetaAgentState?
    ) {
        val agent = metaAiAgentStateRepository
            .findById(guid)
            .orElse(null)
            ?: return

        val crossgoal = MetaAiObjectCrossgoalResolver
            .normalize(agent.crossgoal)

        val relation = findActiveRelation(guid)

        if (previous != null) {
            check(
                previous.relationId == relation?.id &&
                    previous.initiativeId == relation?.initiative?.id
            ) {
                "Привязка META изменилась во время пересчёта"
            }

            previous.initiativeId?.let(affected::add)
        }

        if (relation != null) {
            val initiative = requireNotNull(relation.initiative)

            aiAgentRepository.findByIdForUpdate(initiative.id)

            affected.add(initiative.id)

            val previousKey = MetaAiObjectCrossgoalResolver.normalize(
                previous?.relationCrossgoal ?: relation.crossgoal
            )

            val canRelease =
                reason == MetaRecalculationReason.AGENT_SNAPSHOT &&
                    (crossgoal == null || crossgoal != previousKey)

            if (!canRelease) {
                relationService.updateRelation(
                    relation,
                    initiative,
                    agent,
                    requireNotNull(relation.crossgoal)
                )

                return
            }

            relationService.releaseRelation(relation)

            initiativeMetaAiObjectRepository.flush()
        }

        if (crossgoal == null) return

        val initiativeId = initiativeLookup
            .findInitiativeId(crossgoal)
            ?: return

        val initiative = aiAgentRepository
            .findByIdForUpdate(initiativeId)
            ?.takeIf { it.disabled != true }
            ?: return

        affected.add(initiativeId)

        relationService.createAutomaticRelation(
            initiative,
            agent,
            crossgoal
        )
    }

    /**
     * Возвращает единственную действующую связь AI-агента.
     *
     * При нарушении уникальности прерывает обработку
     * с откатом текущей транзакции.
     */
    private fun findActiveRelation(
        guid: UUID
    ): InitiativeMetaAiObjectEntity? {
        val activeRelations = initiativeMetaAiObjectRepository
            .findAllByMetaAgentGuid(guid)
            .filter { it.isActive }

        check(activeRelations.size <= 1) {
            "Для GUID $guid найдено несколько активных связей"
        }

        return activeRelations.singleOrNull()
    }
}

package ru.sber.prm.service.meta

import org.slf4j.LoggerFactory
import org.springframework.boot.context.event.ApplicationReadyEvent
import org.springframework.context.ApplicationEventPublisher
import org.springframework.context.event.EventListener
import org.springframework.stereotype.Service
import org.springframework.transaction.support.TransactionSynchronization
import org.springframework.transaction.support.TransactionSynchronizationManager
import ru.sber.prm.client.meta.InternalMetaInitialLoadFeignClient
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus

/**
 * Определяет статус локальной строки AI-объекта
 * с учётом состояния первоначальной загрузки META.
 *
 * Получает актуальное состояние из prm-integr.
 * Кэширует подтверждённое завершение первоначальной загрузки.
 */
@Service
class MetaLocalSyncStatusResolver(
    private val integr: InternalMetaInitialLoadFeignClient,
    private val publisher: ApplicationEventPublisher
) {

    private val log = LoggerFactory.getLogger(javaClass)

    @Volatile
    private var completed = false

    /**
     * Фиксирует завершение первоначальной загрузки
     * после успешной транзакции пересчёта локальных строк.
     */
    fun confirmCompletion() {
        completed = true
    }

    /**
     * Проверяет состояние первоначальной загрузки при запуске приложения.
     *
     * Обеспечивает восстановление оставшихся PENDING_SYNC
     * после перезапуска AI Backend.
     */
    @EventListener(ApplicationReadyEvent::class)
    fun onReady() {
        if (completed || !readStatus()) return

        try {
            publisher.publishEvent(MetaLoadConfirmed())
        } catch (ex: RuntimeException) {
            log.warn(
                "META initial load recovery failed: {}",
                ex.javaClass.simpleName
            )
        }
    }

    /**
     * Определяет статус локальной строки, для которой
     * пока отсутствует соответствующий AI-агент META.
     *
     * Выполняет максимум один запрос состояния
     * в рамках текущей транзакции.
     *
     * @return PENDING_SYNC до завершения первоначальной загрузки
     * или NOT_FOUND_IN_META после её завершения
     */
    fun resolve(): InitiativeMetaAiObjectSyncStatus {
        if (completed) {
            return InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        }

        val transaction =
            TransactionSynchronizationManager.isSynchronizationActive() &&
                TransactionSynchronizationManager.isActualTransactionActive()

        val known = if (transaction) {
            TransactionSynchronizationManager.getSynchronizations()
                .filterIsInstance<StatusInTransaction>()
                .firstOrNull()
                ?.ready
        } else {
            null
        }

        val ready = known ?: readStatus().also {
            if (transaction) {
                TransactionSynchronizationManager.registerSynchronization(
                    StatusInTransaction(it)
                )
            }

            if (it) {
                publisher.publishEvent(MetaLoadConfirmed())
            }
        }

        return if (ready) {
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        } else {
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        }
    }

    /**
     * Получает состояние первоначальной загрузки из prm-integr.
     *
     * При временной недоступности сохраняет возможность
     * повторной проверки при следующем обращении.
     */
    private fun readStatus(): Boolean =
        try {
            integr.isInitialLoadComplete()
        } catch (ex: RuntimeException) {
            log.warn(
                "META initial load status unknown: {}",
                ex.javaClass.simpleName
            )

            false
        }

    /** Хранит результат проверки в пределах одной транзакции. */
    private class StatusInTransaction(
        val ready: Boolean
    ) : TransactionSynchronization
}

/** Событие подтверждения завершения первоначальной загрузки META. */
class MetaLoadConfirmed

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import org.springframework.transaction.event.TransactionalEventListener
import org.springframework.transaction.support.TransactionSynchronization
import org.springframework.transaction.support.TransactionSynchronizationManager
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import java.time.LocalDateTime

/**
 * Обрабатывает завершение первоначальной загрузки META.
 *
 * Переводит действующие локальные строки без AI-агента
 * из PENDING_SYNC в NOT_FOUND_IN_META.
 *
 * Регистрирует по одному событию META_SYNC на каждую
 * инициативу с количеством изменённых строк.
 */
@Service
class MetaInitialLoadCompletionService(
    private val lockService: MetaSnapshotLockService,
    private val localSyncStatusResolver: MetaLocalSyncStatusResolver,
    private val objectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository
) {

    /**
     * Выполняет восстановление статусов после получения подтверждения
     * о завершении первоначальной загрузки из prm-integr.
     *
     * При наличии текущей транзакции запускает пересчёт после её commit.
     * При запуске приложения выполняет пересчёт сразу.
     */
    @TransactionalEventListener(
        classes = [MetaLoadConfirmed::class],
        fallbackExecution = true
    )
    @Transactional(
        propagation = Propagation.REQUIRES_NEW,
        isolation = Isolation.READ_COMMITTED
    )
    fun recoverPending() {
        completeInitialLoad()
    }

    /**
     * Завершает ожидание META у оставшихся локальных строк.
     *
     * Обновление статусов и регистрация истории выполняются
     * атомарно под общей блокировкой синхронизации.
     *
     * Повторный вызов не создаёт дублирующих событий истории.
     */
    @Transactional(
        isolation = Isolation.READ_COMMITTED,
        rollbackFor = [Exception::class]
    )
    fun completeInitialLoad() {
        lockService.lockSynchronization()

        val now = LocalDateTime.now()

        val changes = objectRepository.completePendingSync(now)

        if (changes.isNotEmpty()) {
            historyRepository.saveAll(
                changes.map { change ->
                    InitiativeAiObjectHistoryEntity(
                        initiative = aiAgentRepository.getReferenceById(
                            change.initiativeId
                        ),
                        eventType = InitiativeAiObjectEventType.META_SYNC,
                        changedObjectsCount = change.changedCount,
                        createdAt = now
                    )
                }
            )
        }

        TransactionSynchronizationManager.registerSynchronization(
            object : TransactionSynchronization {

                override fun afterCommit() {
                    localSyncStatusResolver.confirmCompletion()
                }
            }
        )
    }
}


```
