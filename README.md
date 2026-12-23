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
import org.springframework.kafka.event.ListenerContainerIdleEvent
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
                    failure.description
                )
            }
        } catch (ex: RuntimeException) {
            if (ex !is DataAccessException && ex !is TransactionException) throw ex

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

        progress.afterAck(consumer, group, TopicPartition(topic, partition))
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

                    if (!connection && status !in 400..599) throw ex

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
     * Формирует описание ошибки на основании ответа AiErrorDetails.
     *
     * Извлекает технический код ошибки и разрешённые наименования полей.
     * Исключает произвольные значения входных данных, содержимое ответа
     * и stack trace из диагностического описания.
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

        val fields = error?.get("fieldErrors")
            ?.takeIf { it.isArray }
            ?.mapNotNull { it.get("key")?.textValue() }
            ?.filter { it in VALIDATION_FIELDS }
            ?.distinct()
            .orEmpty()

        val reason = when {
            fields.isNotEmpty() -> "Ошибка валидации полей: ${fields.joinToString()}"
            code == "META_INVALID_PAYLOAD" -> "Некорректный формат данных META"
            status == 400 -> "Некорректные данные запроса"
            status == 401 || status == 403 -> "Ошибка межсервисного доступа"
            status == 404 -> "Ресурс не найден"
            status == 429 -> "Превышен лимит запросов"
            status >= 500 -> "Ошибка обработки в AI Backend или шлюзе"
            else -> "Запрос отклонён"
        }

        return Failure(
            code = code,
            description = "$source, AI Backend HTTP $status. $reason",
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

    /**
     * Временная ошибка, допускающая повторную обработку сообщения.
     */
    private class TemporaryFailure(
        val failure: Failure
    ) : RuntimeException(failure.code)

    private companion object {

        /** Справочники НСИ, используемые при формировании карточек AI-объектов. */
        val NSI_DIRECTORIES = setOf(
            "ai_agent_status",
            "as_criticality_type",
            "as_status_type"
        )

        /** Допустимый формат технического кода ошибки. */
        val ERROR_CODE = Regex("[A-Za-z0-9][A-Za-z0-9_.-]{0,127}")

        /** Наименования полей, разрешённые для диагностических сообщений. */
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
        val TEMPORARY_STATUSES = setOf(408, 429, 500, 502, 503, 504)

        /** Формат допустимого ключа Kafka-сообщения. */
        val UUID_KEY = Regex("(?i)[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}")
    }
}

Часть 2. prm-ai-backend
2.1. MetaPayloadMapper.kt
Добавить импорт:
import ru.sber.prm.exception.FieldError

Заменить метод toNsiValue()
/**
 * Формирует актуальное значение справочника META НСИ.
 *
 * Удалённый элемент всегда сохраняется как неактивный.
 * При отсутствии признака активности неудалённый элемент
 * считается активным.
 *
 * @param dto входящие данные элемента НСИ
 * @param id составной идентификатор элемента справочника
 * @param sourceChangedAt версия записи в источнике
 * @param updatedAt время обработки сообщения
 * @return актуальное состояние элемента справочника
 */
fun toNsiValue(
    dto: MetaNsiItemDto,
    id: MetaNsiValueId,
    sourceChangedAt: OffsetDateTime?,
    updatedAt: OffsetDateTime
): MetaNsiValueEntity =
    MetaNsiValueEntity(
        id = id,
        name = dto.cvName,
        sourceChangedAt = sourceChangedAt,
        isActive = dto.clDeleted != true && dto.clActive != false,
        updatedAt = updatedAt
    )

Заменить метод map()
/**
 * Преобразует исходное JSON-сообщение META в соответствующий DTO.
 *
 * При некорректном формате атрибута формирует контролируемую
 * ошибку валидации с указанием наименования поля.
 *
 * @param payload исходное содержимое сообщения
 * @param type класс целевого DTO
 * @return десериализованное сообщение
 * @throws AiBadRequestException при некорректном формате данных
 */
private fun <T> map(payload: ObjectNode, type: Class<T>): T {
    return try {
        objectMapper.treeToValue<T>(payload, type)
    } catch (exception: JacksonException) {
        val operationDetails = "Десериализация входящего сообщения META"

        val errorMessage = MessageFormat.format(
            messageProvider[META_INVALID_PAYLOAD],
            type.simpleName
        )

        val fieldName = exception.path
            .firstOrNull()
            ?.propertyName
            ?.takeIf { it in DIAGNOSTIC_FIELDS }

        val fieldErrors = fieldName?.let {
            listOf(
                FieldError(
                    key = it,
                    messages = listOf(errorMessage)
                )
            )
        }

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_INVALID_PAYLOAD,
            message = errorMessage,
            fieldErrors = fieldErrors,
            operationDetails = operationDetails
        )
    }
}

Добавить в companion object
private companion object {

    /** Атрибуты META, разрешённые для диагностики ошибок десериализации. */
    val DIAGNOSTIC_FIELDS = setOf(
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
}

Если companion object уже существует, добавь в него только DIAGNOSTIC_FIELDS.
2.2. MetaNsiService.kt
Заменить целиком.
package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.FieldError
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Обрабатывает сообщения нормативно-справочной информации META.
 *
 * Сохраняет актуальные значения используемых справочников,
 * контролирует версии входящих сообщений и формирует историю
 * фактических изменений отображаемых данных AI-объектов.
 */
@Service
class MetaNsiService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaNsiValueRepository: MetaNsiValueRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /**
     * Синхронизирует элемент справочника META НСИ.
     *
     * Обрабатывает только поддерживаемые справочники.
     * Принимает новую запись или более позднюю версию существующей записи.
     * Повторные и устаревшие сообщения пропускает без изменения данных.
     *
     * @param payload входящее сообщение META НСИ
     * @throws AiBadRequestException при отсутствии обязательных атрибутов
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val directory = getDirectory(payload)

        if (directory !in MetaNsiLookupService.SUPPORTED_DIRECTORIES) {
            log.debug("Unsupported META NSI directory ignored")

            return
        }

        val item = metaPayloadMapper.mapNsiItem(payload)

        val ckId = item.ckId ?: missingField("ck_id")

        val id = MetaNsiValueId(
            directory = directory,
            value = ckId.toString()
        )

        val incomingVersion = item.ctModify?.let {
            MetaSnapshotVersionPolicy.normalize(it)
        }

        metaSnapshotLockService.lockSynchronization()

        metaSnapshotLockService.lock(
            namespace = "meta_nsi_value",
            objectKey = "$directory:$ckId"
        )

        val stored = metaNsiValueRepository.findById(id).orElse(null)

        val state = metaPayloadMapper.toNsiValue(
            dto = item,
            id = id,
            sourceChangedAt = incomingVersion,
            updatedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        if (stored != null) {
            val storedVersion = stored.sourceChangedAt

            if (incomingVersion == null || (storedVersion != null && !incomingVersion.isAfter(storedVersion))) {
                val sameVersion = incomingVersion == null && storedVersion == null ||
                        incomingVersion != null &&
                        storedVersion != null &&
                        incomingVersion.isEqual(storedVersion)

                if (sameVersion && (stored.name != state.name || stored.isActive != state.isActive)) {
                    log.warn(
                        "Conflicting NSI version: directory={}, ckId={}",
                        directory,
                        ckId
                    )
                }

                return
            }
        }

        val affectedInitiativeIds = metaAiObjectsHistoryService.affectedByNsi(
            directory,
            id.value
        )

        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        metaNsiValueRepository.saveAndFlush(state)

        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)
    }

    /**
     * Получает техническое наименование справочника из входящего сообщения.
     *
     * @param payload входящее сообщение META НСИ
     * @return техническое наименование справочника
     * @throws AiBadRequestException при отсутствии обязательного поля directory
     */
    private fun getDirectory(payload: ObjectNode): String {
        return payload.path("directory")
            .takeIf { it.isTextual }
            ?.asText()
            ?.takeIf { it.isNotBlank() }
            ?: missingField("directory")
    }

    /**
     * Формирует ошибку валидации обязательного атрибута НСИ.
     *
     * @param field наименование отсутствующего атрибута
     * @throws AiBadRequestException ошибка валидации входящего сообщения
     */
    private fun missingField(field: String): Nothing {
        val operationDetails = "Валидация сообщения справочника META НСИ"

        val errorMessage = MessageFormat.format(
            messageProvider[META_REQUIRED_FIELD],
            "META NSI",
            field
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails,
            fieldErrors = listOf(
                FieldError(
                    key = field,
                    messages = listOf(errorMessage)
                )
            )
        )
    }
}

2.3. MetaAiAgentService.kt
Добавить импорт:
import ru.sber.prm.exception.FieldError

Заменить метод validate().
/**
 * Проверяет обязательные технические атрибуты сообщения AI-агента META.
 *
 * @param aiAgent входящие данные AI-агента
 * @throws AiBadRequestException при отсутствии идентификатора
 * или даты изменения записи в источнике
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

2.4. MetaControlObjectService.kt
Добавить импорт:
import ru.sber.prm.exception.FieldError

Заменить метод validate().
/**
 * Проверяет обязательные технические атрибуты
 * входящего сообщения объекта управления ЕДАС.
 *
 * @param controlObject входящие данные объекта управления
 * @throws AiBadRequestException при отсутствии идентификатора
 * или даты изменения записи в источнике
 */
private fun validate(controlObject: EdasControlObjectDto) {
    val missingFields = buildList {
        if (controlObject.guid == null) add("guid")
        if (controlObject.dateLastChange == null) add("date_last_change")
    }

    if (missingFields.isEmpty()) return

    val operationDetails = "Валидация сообщения объекта управления EDAS"

    val fieldErrors = missingFields.map { field ->
        FieldError(
            key = field,
            messages = listOf(
                MessageFormat.format(
                    messageProvider[META_REQUIRED_FIELD],
                    "EDAS",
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



```
