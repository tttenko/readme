```java

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Modifying
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.sdex.entity.MetaIntegrationErrorEntity
import ru.sber.prm.sdex.enumerator.MetaIntegrationErrorStatus
import java.time.OffsetDateTime

/**
 * Доступ к ошибкам обработки Kafka-сообщений META.
 */
@Repository
interface MetaIntegrationErrorRepository : JpaRepository<MetaIntegrationErrorEntity, Long> {

    /**
     * Возвращает зарегистрированную ошибку обработки Kafka-сообщения.
     */
    fun findByConsumerNameAndTopicAndPartitionAndMessageOffset(
        consumerName: String,
        topic: String,
        partition: Int,
        messageOffset: Long
    ): MetaIntegrationErrorEntity?

    /**
     * Закрывает ранее зарегистрированную ошибку обработки сообщения.
     */
    @Modifying
    @Query("""
        UPDATE MetaIntegrationErrorEntity error
        SET error.status = :resolvedStatus,
            error.resolvedAt = :resolvedAt,
            error.updatedAt = :resolvedAt
        WHERE error.consumerName = :consumerName
          AND error.topic = :topic
          AND error.partition = :partition
          AND error.messageOffset = :messageOffset
          AND error.status = :pendingStatus
    """)
    fun markResolved(
        @Param("consumerName") consumerName: String,
        @Param("topic") topic: String,
        @Param("partition") partition: Int,
        @Param("messageOffset") messageOffset: Long,
        @Param("pendingStatus") pendingStatus: MetaIntegrationErrorStatus,
        @Param("resolvedStatus") resolvedStatus: MetaIntegrationErrorStatus,
        @Param("resolvedAt") resolvedAt: OffsetDateTime
    ): Int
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

package ru.sber.prm.sdex.kafka

import com.fasterxml.jackson.core.JsonProcessingException
import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.JsonNode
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
import ru.sber.prm.sdex.service.MetaIntegrationStorageService
import java.time.Duration
import java.util.function.Predicate

@Component
class MetaKafkaMessageProcessor(
    private val objectMapper: ObjectMapper,
    private val metaIntegrationStorageService: MetaIntegrationStorageService
) {

    private val log = LoggerFactory.getLogger(javaClass)

    private val retryTemplate = RetryTemplate.builder()
        .maxAttempts(4)
        .fixedBackoff(1000L)
        .retryOn(Predicate<Throwable> { exception ->
            exception is FeignException && (
                exception.status() in 500..599 ||
                exception.status() == 408 ||
                exception.status() == 429 ||
                (exception is RetryableException && exception.status() == -1)
            )
        })
        .build()

    /**
     * Обрабатывает входящее Kafka-сообщение и передает его в AI Backend.
     *
     * Подтверждает offset после успешной обработки сообщения
     * либо успешного сохранения ошибки в БД.
     */
    fun process(
        message: Message<*>,
        sender: (ObjectNode) -> Unit
    ) {
        val topic = requireNotNull(message.headers[KafkaHeaders.RECEIVED_TOPIC] as? String)
        val partition = requireNotNull(message.headers[KafkaHeaders.RECEIVED_PARTITION] as? Int)
        val offset = requireNotNull(message.headers[KafkaHeaders.OFFSET] as? Long)
        val recordKey = message.headers[KafkaHeaders.RECEIVED_KEY]?.toString()

        val consumer = requireNotNull(message.headers[KafkaHeaders.CONSUMER] as? Consumer<*, *>)
        val acknowledgment = requireNotNull(message.headers[KafkaHeaders.ACKNOWLEDGMENT] as? Acknowledgment)

        val consumerName = consumer.groupMetadata().groupId()
        val rawPayload = getRawPayload(message.payload)

        log.info(
            "Received META Kafka message: consumerName={}, topic={}, partition={}, offset={}",
            consumerName, topic, partition, offset
        )

        val processingFailure = processPayload(message.payload, sender)

        try {
            if (processingFailure != null) {
                metaIntegrationStorageService.saveError(
                    consumerName = consumerName,
                    topic = topic,
                    partition = partition,
                    offset = offset,
                    recordKey = recordKey,
                    retryCount = processingFailure.attempts,
                    errorCode = processingFailure.errorCode,
                    errorDescription = processingFailure.errorDescription,
                    payload = rawPayload
                )

                log.warn(
                    "META Kafka message saved to error table: topic={}, partition={}, offset={}, errorCode={}, attempts={}",
                    topic, partition, offset, processingFailure.errorCode, processingFailure.attempts
                )
            } else {
                metaIntegrationStorageService.markResolved(
                    consumerName = consumerName,
                    topic = topic,
                    partition = partition,
                    offset = offset
                )

                log.info(
                    "META Kafka message successfully forwarded: topic={}, partition={}, offset={}",
                    topic, partition, offset
                )
            }
        } catch (exception: RuntimeException) {
            if (exception !is DataAccessException && exception !is TransactionException) {
                throw exception
            }

            log.error(
                "Failed to save META integration state: topic={}, partition={}, offset={}, errorType={}",
                topic, partition, offset, exception.javaClass.simpleName
            )

            acknowledgment.nack(Duration.ofSeconds(5))

            return
        }

        acknowledgment.acknowledge()

        updatePartitionState(
            consumer = consumer,
            consumerName = consumerName,
            topic = topic,
            partition = partition
        )

        log.info(
            "META Kafka message processing finished: topic={}, partition={}, offset={}",
            topic, partition, offset
        )
    }

    /**
     * Десериализует сообщение и отправляет его в AI Backend.
     *
     * Повторные попытки выполняются только при временных ошибках Feign.
     */
    private fun processPayload(
        rawPayload: Any,
        sender: (ObjectNode) -> Unit
    ): ProcessingFailure? {
        if (rawPayload !is ByteArray) {
            return ProcessingFailure(
                errorCode = "INVALID_PAYLOAD",
                errorDescription = if (rawPayload is KafkaNull) {
                    "Пустое Kafka-сообщение META"
                } else {
                    "Некорректный тип Kafka-сообщения: ${rawPayload.javaClass.simpleName}"
                }
            )
        }

        val payload = try {
            objectMapper.reader()
                .with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)
                .readTree(rawPayload)
        } catch (exception: JsonProcessingException) {
            return ProcessingFailure(
                errorCode = "INVALID_JSON",
                errorDescription = "Некорректный JSON сообщения META"
            )
        }

        if (payload !is ObjectNode) {
            return ProcessingFailure(
                errorCode = "INVALID_PAYLOAD",
                errorDescription = "Kafka-сообщение META должно содержать JSON-объект"
            )
        }

        var attempts = 0

        return try {
            retryTemplate.execute<Unit, Exception> { context ->
                attempts = context.retryCount + 1

                sender(payload)
            }

            null
        } catch (exception: FeignException) {
            val status = exception.status()
            val connectionError = exception is RetryableException && status == -1

            if (status !in 400..599 && !connectionError) {
                throw exception
            }

            ProcessingFailure(
                errorCode = if (connectionError) {
                    "FEIGN_CONNECTION_ERROR"
                } else {
                    "FEIGN_$status"
                },
                errorDescription = if (connectionError) {
                    "Ошибка подключения к AI Backend"
                } else {
                    "Ошибка вызова AI Backend: HTTP $status"
                },
                attempts = attempts
            )
        }
    }

    /**
     * Получает содержимое сообщения для сохранения в таблицу ошибок.
     */
    private fun getRawPayload(payload: Any): ByteArray? =
        when (payload) {
            is ByteArray -> payload
            is String -> payload.toByteArray(Charsets.UTF_8)
            is JsonNode -> objectMapper.writeValueAsBytes(payload)
            is KafkaNull -> null
            else -> throw IllegalStateException(
                "Unsupported META Kafka payload type: ${payload.javaClass.simpleName}"
            )
        }

    /**
     * Актуализирует техническое состояние партиции
     * после подтверждения Kafka offset.
     */
    private fun updatePartitionState(
        consumer: Consumer<*, *>,
        consumerName: String,
        topic: String,
        partition: Int
    ) {
        try {
            val topicPartition = TopicPartition(topic, partition)

            val committedOffset = consumer.committed(setOf(topicPartition))
                .get(topicPartition)?.offset() ?: return

            metaIntegrationStorageService.updateCommittedOffset(
                consumerName = consumerName,
                topic = topic,
                partition = partition,
                committedOffset = committedOffset
            )
        } catch (exception: Exception) {
            log.error(
                "Failed to update META partition state: topic={}, partition={}, errorType={}",
                topic, partition, exception.javaClass.simpleName
            )
        }
    }

    /**
     * Результат неуспешной обработки Kafka-сообщения.
     */
    private data class ProcessingFailure(
        val errorCode: String,
        val errorDescription: String,
        val attempts: Int = 1
    )
}

```
