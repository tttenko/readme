```java

package ru.sber.prm.sdex.client.meta.config

import org.apache.kafka.common.TopicPartition
import org.springframework.cloud.stream.binder.kafka.KafkaBindingRebalanceListener
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import org.springframework.kafka.listener.CommonContainerStoppingErrorHandler
import org.springframework.kafka.listener.CommonErrorHandler
import org.springframework.messaging.Message
import ru.sber.prm.sdex.client.meta.feign.PrmAiBackendFeignClient
import ru.sber.prm.sdex.kafka.meta.MetaKafkaMessageProcessor
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import ru.sber.prm.sdex.kafka.meta.MetaMessageSource
import ru.sber.prm.sdex.kafka.meta.MetaPartitionProgress
import java.util.function.Consumer

@Configuration
class MetaKafkaConsumerConfiguration(
    private val metaKafkaMessageProcessor: MetaKafkaMessageProcessor,
    private val prmAiBackendFeignClient: PrmAiBackendFeignClient,
    private val progress: MetaPartitionProgress,
    private val metaIntegrationStorageService: MetaIntegrationStorageService
) {

    @Bean
    fun edasControlObjectConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                MetaMessageSource.EDAS,
                prmAiBackendFeignClient::receiveEdasControlObject
            )
        }

    @Bean
    fun metaNsiItemConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                MetaMessageSource.NSI,
                prmAiBackendFeignClient::receiveMetaNsiItem
            )
        }

    @Bean
    fun metaAiAgentConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                MetaMessageSource.AI,
                prmAiBackendFeignClient::receiveMetaAiAgent
            )
        }

    /**
     * Фиксирует начальные границы партиций и подтвержденные offsets
     * при назначении партиций консьюмеру.
     */
    @Bean
    fun metaKafkaRebalanceListener(): KafkaBindingRebalanceListener =
        object : KafkaBindingRebalanceListener {

            override fun onPartitionsAssigned(
                bindingName: String,
                consumer: org.apache.kafka.clients.consumer.Consumer<*, *>,
                partitions: Collection<TopicPartition>,
                initial: Boolean
            ) {
                if (bindingName !in MetaPartitionProgress.BINDINGS || partitions.isEmpty()) {
                    return
                }

                val consumerName = consumer.groupMetadata().groupId()
                val beginningOffsets = consumer.beginningOffsets(partitions)
                val endOffsets = consumer.endOffsets(partitions)
                val committedOffsets = consumer.committed(partitions.toSet())

                partitions.forEach { partition ->
                    metaIntegrationStorageService.initializePartition(
                        consumerName = consumerName,
                        topic = partition.topic(),
                        partition = partition.partition(),
                        initialStartOffset = beginningOffsets.getValue(partition),
                        initialEndOffset = endOffsets.getValue(partition),
                        committedOffset = committedOffsets[partition]?.offset()
                    )
                }
                progress.reportInitialLoad(consumer)
            }
        }

    /**
     * Останавливает Kafka-контейнер при непредвиденной ошибке,
     * не обработанной процессором сообщений.
     */
    @Bean
    fun metaKafkaUnexpectedErrorHandler(): CommonErrorHandler =
        CommonContainerStoppingErrorHandler()
}

========== PrmAiBackendFeignClientConfiguration.kt ==========

package ru.sber.prm.sdex.client.meta.config

import feign.Logger
import feign.RequestInterceptor
import feign.Retryer
import org.springframework.context.annotation.Bean
import ru.sber.prm.sdex.client.auth.service.impl.PrmAuthAccessTokenService
import ru.sber.prm.sdex.client.pult.interceptor.AuthorizationRequestInterceptor

class PrmAiBackendFeignClientConfiguration {

    @Bean
    fun authorizationRequestInterceptor(
        prmAuthAccessTokenService: PrmAuthAccessTokenService
    ): RequestInterceptor {
        return AuthorizationRequestInterceptor(prmAuthAccessTokenService)
    }

    @Bean
    fun metaFeignLogLevel(): Logger.Level = Logger.Level.NONE

    @Bean
    fun retryer(): Retryer = Retryer.NEVER_RETRY
}

========== PrmAiBackendFeignClient.kt ==========

package ru.sber.prm.sdex.client.meta.feign

import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.cloud.openfeign.FeignClient
import org.springframework.http.MediaType
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import ru.sber.prm.sdex.client.meta.config.PrmAiBackendFeignClientConfiguration

@FeignClient(
    name = "prm-ai-backend",
    url = "\${subsystems.prm-ai-backend.base-url}",
    configuration = [PrmAiBackendFeignClientConfiguration::class]
)
interface PrmAiBackendFeignClient {

    @PostMapping(
        value = ["/internal/v1/meta/edas/control-objects"],
        consumes = [MediaType.APPLICATION_JSON_VALUE]
    )
    fun receiveEdasControlObject(@RequestBody request: ObjectNode)

    @PostMapping(
        value = ["/internal/v1/meta/nsi/items"],
        consumes = [MediaType.APPLICATION_JSON_VALUE]
    )
    fun receiveMetaNsiItem(@RequestBody request: ObjectNode)

    @PostMapping(
        value = ["/internal/v1/meta/ai-agents"],
        consumes = [MediaType.APPLICATION_JSON_VALUE]
    )
    fun receiveMetaAiAgent(@RequestBody request: ObjectNode)
}

========== MetaKafkaMessageProcessor.kt ==========

package ru.sber.prm.sdex.kafka.meta

import java.io.IOException
import org.springframework.beans.factory.annotation.Value
import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import feign.FeignException
import feign.RetryableException
import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.common.TopicPartition
import org.slf4j.LoggerFactory
import org.springframework.dao.DataAccessException
import org.springframework.kafka.support.Acknowledgment
import org.springframework.kafka.support.KafkaHeaders
import org.springframework.kafka.support.KafkaNull
import org.springframework.messaging.Message
import org.springframework.retry.support.RetryTemplate
import org.springframework.stereotype.Component
import org.springframework.transaction.TransactionException
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import java.time.Duration

/** Поля К2 исключаются только на верхнем уровне соответствующего сообщения. */
enum class MetaMessageSource(val excludedFields: Set<String>) {
    AI(setOf("block_owner", "execution_aef")),
    EDAS(setOf("centralization_level", "block_owner", "block_owner_name", "technological_status", "outside_sbergile")),
    NSI(emptySet())
}

@Component
class MetaKafkaMessageProcessor(
    private val objectMapper: ObjectMapper,
    private val storage: MetaIntegrationStorageService,
    private val progress: MetaPartitionProgress,
    @Value("\${meta.kafka.retry.max-attempts:4}") maxAttempts: Int,
    @Value("\${meta.kafka.retry.interval-ms:1000}") intervalMs: Long
) {
    private val log = LoggerFactory.getLogger(javaClass)
    private val reader = objectMapper.reader().with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)
    private val retry = RetryTemplate.builder()
        .maxAttempts(maxAttempts)
        .fixedBackoff(intervalMs)
        .retryOn(TemporaryFailure::class.java)
        .build()

    /** Вызывается синхронно в потоке Kafka без внешней транзакции БД. */
    fun process(message: Message<*>, source: MetaMessageSource, sender: (ObjectNode) -> Unit) {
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
                    recordKey = (headers[KafkaHeaders.RECEIVED_KEY] as? String)?.takeIf { UUID_KEY.matches(it) },
                    retryCount = failure.attempts,
                    errorCode = failure.code,
                    errorDescription = failure.description,
                    payload = failure.payload
                )
                log.warn(
                    "META consumerName={} topic={} partition={} offset={} attempts={} code={} reason={}",
                    group, topic, partition, offset, failure.attempts, failure.code, failure.description
                )
            }
        } catch (ex: RuntimeException) {
            if (ex !is DataAccessException && ex !is TransactionException) throw ex
            log.error("META storage failure consumerName={} topic={} partition={} offset={} type={}",
                group, topic, partition, offset, ex.javaClass.simpleName)
            ack.nack(Duration.ofSeconds(5))
            return
        }

        ack.acknowledge()
        progress.afterAck(consumer, group, TopicPartition(topic, partition))
    }

    /** Неразбираемые данные не сохраняем. Для диагностики оставляем тип ошибки и размер. */
    private fun forward(raw: Any, source: MetaMessageSource, sender: (ObjectNode) -> Unit): Failure? {
        if (raw is KafkaNull) return Failure("INVALID_PAYLOAD", "Пустое сообщение META")
        if (raw !is ByteArray) return Failure("INVALID_PAYLOAD", "Ожидался ByteArray, получен ${raw.javaClass.simpleName}")

        val payload = try {
            reader.readTree(raw)
        } catch (ex: IOException) {
            return Failure("INVALID_JSON", "Некорректный JSON, байт=${raw.size}, тип=${ex.javaClass.simpleName}")
        }
        if (payload !is ObjectNode) return Failure("INVALID_PAYLOAD", "Ожидался JSON-объект, байт=${raw.size}")
        for (field in source.excludedFields) payload.remove(field)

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

                    val code = if (connection) "FEIGN_CONNECTION_ERROR" else "FEIGN_$status"
                    val reason = if (connection) "Ошибка соединения с AI Backend" else "AI Backend вернул HTTP $status"
                    val failure = Failure(code, "$reason (${ex.javaClass.simpleName})", attempt)
                    if (connection || status in TEMPORARY_STATUSES) throw TemporaryFailure(failure)
                    failure
                }
            }
        } catch (ex: TemporaryFailure) {
            ex.failure
        }
        return result?.let { it.copy(payload = objectMapper.writeValueAsBytes(payload)) }
    }

    private data class Failure(
        val code: String,
        val description: String,
        val attempts: Int = 1,
        val payload: ByteArray? = null
    )

    private class TemporaryFailure(val failure: Failure) : RuntimeException(failure.code)

    private companion object {
        val TEMPORARY_STATUSES = setOf(408, 429, 500, 502, 503, 504)
        val UUID_KEY = Regex("(?i)[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}")
    }
}

========== MetaPartitionProgress.kt ==========

package ru.sber.prm.sdex.kafka.meta

import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.common.TopicPartition
import org.slf4j.LoggerFactory
import org.springframework.core.env.Environment
import org.springframework.stereotype.Component
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService

/** Проверяет начальные границы по всей группе, включая партиции других экземпляров. */
@Component
class MetaPartitionProgress(
    private val storage: MetaIntegrationStorageService,
    private val environment: Environment
) {
    private val log = LoggerFactory.getLogger(javaClass)

    /** После ACK можно обновлять только техническую проекцию. Повторный nack здесь недопустим. */
    fun afterAck(consumer: Consumer<*, *>, group: String, partition: TopicPartition) {
        try {
            val committed = consumer.committed(setOf(partition))[partition]?.offset()
            if (committed == null) {
                log.warn("META commit unavailable consumerName={} partition={}", group, partition)
                return
            }
            if (storage.updateCommittedOffset(group, partition.topic(), partition.partition(), committed)) {
                reportInitialLoad(consumer)
            }
        } catch (ex: RuntimeException) {
            log.error("META progress update failed consumerName={} partition={} type={}",
                group, partition, ex.javaClass.simpleName)
        }
    }

    /** Проверяем после назначения партиций и при пересечении начальной границы. */
    fun reportInitialLoad(consumer: Consumer<*, *>) {
        try {
            val expected = BINDINGS.associate { binding ->
                val prefix = "spring.cloud.stream.bindings.$binding"
                val group = environment.getRequiredProperty("$prefix.group")
                val topic = environment.getRequiredProperty("$prefix.destination")
                val partitions = consumer.partitionsFor(topic).map { it.partition() }.toSet()
                (group to topic) to partitions
            }
            val complete = storage.isInitialLoadComplete(expected)
            log.info("META initialLoadComplete={}", complete)
        } catch (ex: RuntimeException) {
            log.warn("META initial load status unknown type={}", ex.javaClass.simpleName)
        }
    }

    companion object {
        val BINDINGS = setOf(
            "edasControlObjectConsumer-in-0",
            "metaNsiItemConsumer-in-0",
            "metaAiAgentConsumer-in-0"
        )
    }
}

========== MetaIntegrationStorageService.kt — сохранить package и imports ==========

@Service
class MetaIntegrationStorageService(
    private val metaIntegrationErrorRepository: MetaIntegrationErrorRepository,
    private val metaIntegrationPartitionStateRepository: MetaIntegrationPartitionStateRepository,
    private val objectMapper: ObjectMapper
) {

    /**
     * Сохраняет ошибку обработки Kafka-сообщения.
     *
     * При повторной регистрации ошибки обновляет существующую запись.
     */
    @Transactional(propagation = org.springframework.transaction.annotation.Propagation.REQUIRES_NEW)
    fun saveError(
        consumerName: String,
        topic: String,
        partition: Int,
        offset: Long,
        recordKey: String?,
        retryCount: Int,
        errorCode: String?,
        errorDescription: String,
        payload: ByteArray?
    ) {
        val rawPayload = payload?.let {
            objectMapper.createObjectNode()
                .put("rawBase64", Base64.getEncoder().encodeToString(it))
        }

        val existingError = metaIntegrationErrorRepository
            .findByConsumerNameAndTopicAndPartitionAndMessageOffset(
                consumerName = consumerName,
                topic = topic,
                partition = partition,
                messageOffset = offset
            )

        val error = existingError ?: MetaIntegrationErrorEntity(
            consumerName = consumerName,
            topic = topic,
            partition = partition,
            messageOffset = offset,
            errorDescription = errorDescription
        )

        error.recordKey = recordKey
        error.retryCount += retryCount
        error.errorCode = errorCode
        error.errorDescription = errorDescription
        error.payload = rawPayload
        error.status = MetaIntegrationErrorStatus.PENDING
        error.resolvedAt = null
        error.updatedAt = OffsetDateTime.now()

        metaIntegrationErrorRepository.save(error)
    }

    /**
     * Закрывает ранее зарегистрированную ошибку
     * при успешной повторной обработке Kafka-сообщения.
     */
    @Transactional
    fun markResolved(
        consumerName: String,
        topic: String,
        partition: Int,
        offset: Long
    ) {
        metaIntegrationErrorRepository.markResolved(
            consumerName = consumerName,
            topic = topic,
            partition = partition,
            messageOffset = offset,
            pendingStatus = MetaIntegrationErrorStatus.PENDING,
            resolvedStatus = MetaIntegrationErrorStatus.RESOLVED,
            resolvedAt = OffsetDateTime.now()
        )
    }

    /**
     * Регистрирует техническое состояние партиции.
     *
     * При повторном назначении партиции первоначальные границы
     * сохраняются, а подтвержденный offset актуализируется.
     */
    @Transactional
    fun initializePartition(
        consumerName: String,
        topic: String,
        partition: Int,
        initialStartOffset: Long,
        initialEndOffset: Long,
        committedOffset: Long?
    ) {
        val id = MetaIntegrationPartitionStateId(
            consumerName = consumerName,
            topic = topic,
            partition = partition
        )

        val state = metaIntegrationPartitionStateRepository.findById(id)
            .orElseGet {
                MetaIntegrationPartitionStateEntity(
                    id = id,
                    initialStartOffset = initialStartOffset,
                    initialEndOffset = initialEndOffset
                )
            }

        state.committedOffset = committedOffset
        state.updatedAt = OffsetDateTime.now()

        metaIntegrationPartitionStateRepository.save(state)
    }

    /**
     * Актуализирует подтвержденную позицию чтения партиции.
     */
    @Transactional
    fun updateCommittedOffset(
        consumerName: String,
        topic: String,
        partition: Int,
        committedOffset: Long
    ): Boolean {
        val id = MetaIntegrationPartitionStateId(
            consumerName = consumerName,
            topic = topic,
            partition = partition
        )

        val state = metaIntegrationPartitionStateRepository.findById(id)
            .orElseThrow {
                IllegalStateException(
                    "META partition state not found: consumerName=$consumerName, topic=$topic, partition=$partition"
                )
            }

        val crossed = (state.committedOffset ?: state.initialStartOffset) < state.initialEndOffset &&
            committedOffset >= state.initialEndOffset
        state.committedOffset = committedOffset
        metaIntegrationPartitionStateRepository.save(state)
        return crossed
    }

    /** Проверяем полный список партиций. Отсутствие строки в БД означает, что загрузка ещё не подтверждена. */
    @Transactional(readOnly = true)
    fun isInitialLoadComplete(expected: Map<Pair<String, String>, Set<Int>>): Boolean {
        if (expected.size != 3 || expected.values.any { it.isEmpty() }) return false
        val ids = expected.flatMap { (source, partitions) ->
            partitions.map { partition ->
                MetaIntegrationPartitionStateId(consumerName = source.first, topic = source.second, partition = partition)
            }
        }
        val states = metaIntegrationPartitionStateRepository.findAllById(ids).associateBy { it.id }
        return ids.all { id ->
            val state = states[id] ?: return@all false
            state.initialStartOffset == state.initialEndOffset ||
                (state.committedOffset ?: return@all false) >= state.initialEndOffset
        }
    }
}

```
