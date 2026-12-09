```java

cloud:
    function:
      definition: edasControlObjectConsumer;metaNsiItemConsumer;metaAiAgentConsumer

    stream:
      default-binder: kafka

      bindings:
        producer-out-0:
          destination: register-upload

        producer-out-1:
          destination: sdex_dataset_status

        edasControlObjectConsumer-in-0:
          destination: ${EDAS_CONTROL_OBJECT_TOPIC:pult.meta.edas.reply}
          group: ${EDAS_CONTROL_OBJECT_GROUP:prm-integr-edas}
          consumer:
            use-native-decoding: true
            max-attempts: 1

        metaNsiItemConsumer-in-0:
          destination: ${META_NSI_ITEM_TOPIC:pult.meta.nsi.reply}
          group: ${META_NSI_ITEM_GROUP:prm-integr-nsi}
          consumer:
            use-native-decoding: true
            max-attempts: 1

        metaAiAgentConsumer-in-0:
          destination: ${META_AI_AGENT_TOPIC:pult.meta.ai-agent.reply}
          group: ${META_AI_AGENT_GROUP:prm-integr-ai-agent}
          consumer:
            use-native-decoding: true
            max-attempts: 1

      memory:
        binder:
          worker-pool-size: -1
          queue-size: 2048

      kafka:
        binder:
          brokers: ${META_KAFKA_BROKERS:localhost:29094}
          configuration:
            key:
              serializer: org.apache.kafka.common.serialization.StringSerializer
              deserializer: org.apache.kafka.common.serialization.StringDeserializer
            value:
              serializer: org.apache.kafka.common.serialization.ByteArraySerializer
              deserializer: org.apache.kafka.common.serialization.ByteArrayDeserializer
            auto:
              offset:
                reset: earliest

        bindings:
          edasControlObjectConsumer-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
              start-offset: earliest
              reset-offsets: false
              enable-dlq: false
              common-error-handler-bean-name: metaKafkaUnexpectedErrorHandler
              configuration:
                enable.auto.commit: false
                max.poll.records: 1

          metaNsiItemConsumer-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
              start-offset: earliest
              reset-offsets: false
              enable-dlq: false
              common-error-handler-bean-name: metaKafkaUnexpectedErrorHandler
              configuration:
                enable.auto.commit: false
                max.poll.records: 1

          metaAiAgentConsumer-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
              start-offset: earliest
              reset-offsets: false
              enable-dlq: false
              common-error-handler-bean-name: metaKafkaUnexpectedErrorHandler
              configuration:
                enable.auto.commit: false
                max.poll.records: 1

<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="create-meta-integration-error" author="KoptenkoMV">

        <createTable tableName="meta_integration_error" remarks="Ошибки обработки сообщений интеграции с META">

            <column name="id" type="BIGSERIAL" autoIncrement="true" remarks="Идентификатор записи">
                <constraints primaryKey="true" primaryKeyName="pk_meta_integration_error" nullable="false"/>
            </column>

            <column name="consumer_name" type="VARCHAR(255)" remarks="Идентификатор consumer group">
                <constraints nullable="false"/>
            </column>

            <column name="topic" type="VARCHAR(255)" remarks="Наименование топика">
                <constraints nullable="false"/>
            </column>

            <column name="partition" type="INTEGER" remarks="Номер партиции">
                <constraints nullable="false"/>
            </column>

            <column name="message_offset" type="BIGINT" remarks="Offset сообщения">
                <constraints nullable="false"/>
            </column>

            <column name="record_key" type="TEXT" remarks="Ключ Kafka-сообщения"/>

            <column name="retry_count" type="INTEGER" defaultValueNumeric="0" remarks="Количество попыток обработки">
                <constraints nullable="false"/>
            </column>

            <column name="error_code" type="VARCHAR(255)" remarks="Код последней ошибки"/>

            <column name="error_description" type="TEXT" remarks="Описание последней ошибки">
                <constraints nullable="false"/>
            </column>

            <column name="payload" type="JSONB" remarks="Исходное Kafka-сообщение"/>

            <column name="status" type="VARCHAR(32)" defaultValue="PENDING" remarks="Статус обработки ошибки">
                <constraints nullable="false"/>
            </column>

            <column name="created_at" type="TIMESTAMP WITH TIME ZONE" defaultValueComputed="CURRENT_TIMESTAMP" remarks="Дата регистрации ошибки">
                <constraints nullable="false"/>
            </column>

            <column name="updated_at" type="TIMESTAMP WITH TIME ZONE" defaultValueComputed="CURRENT_TIMESTAMP" remarks="Дата последнего обновления">
                <constraints nullable="false"/>
            </column>

            <column name="resolved_at" type="TIMESTAMP WITH TIME ZONE" remarks="Дата успешной повторной обработки"/>

        </createTable>

        <addUniqueConstraint
                tableName="meta_integration_error"
                columnNames="consumer_name, topic, partition, message_offset"
                constraintName="uk_meta_integration_error_message"/>

        <createIndex tableName="meta_integration_error" indexName="idx_meta_integration_error_status_created_at">
            <column name="status"/>
            <column name="created_at"/>
        </createIndex>

        <rollback>
            <dropTable tableName="meta_integration_error"/>
        </rollback>

    </changeSet>

</databaseChangeLog>

<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="create-meta-integration-partition-state" author="KoptenkoMV">

        <createTable tableName="meta_integration_partition_state" remarks="Техническое состояние партиций Kafka интеграции с META">

            <column name="consumer_name" type="VARCHAR(255)" remarks="Идентификатор consumer group">
                <constraints nullable="false"/>
            </column>

            <column name="topic" type="VARCHAR(255)" remarks="Наименование топика">
                <constraints nullable="false"/>
            </column>

            <column name="partition" type="INTEGER" remarks="Номер партиции">
                <constraints nullable="false"/>
            </column>

            <column name="initial_start_offset" type="BIGINT" remarks="Начальный доступный offset при первоначальном наполнении">
                <constraints nullable="false"/>
            </column>

            <column name="initial_end_offset" type="BIGINT" remarks="Конечный offset при первоначальном наполнении">
                <constraints nullable="false"/>
            </column>

            <column name="committed_offset" type="BIGINT" remarks="Подтвержденная позиция чтения Kafka"/>

            <column name="created_at" type="TIMESTAMP WITH TIME ZONE" defaultValueComputed="CURRENT_TIMESTAMP" remarks="Дата регистрации партиции">
                <constraints nullable="false"/>
            </column>

            <column name="updated_at" type="TIMESTAMP WITH TIME ZONE" defaultValueComputed="CURRENT_TIMESTAMP" remarks="Дата последнего обновления">
                <constraints nullable="false"/>
            </column>

        </createTable>

        <addPrimaryKey
                tableName="meta_integration_partition_state"
                columnNames="consumer_name, topic, partition"
                constraintName="pk_meta_integration_partition_state"/>

        <rollback>
            <dropTable tableName="meta_integration_partition_state"/>
        </rollback>

    </changeSet>

</databaseChangeLog>

<!-- META integration scripts -->
<include file="D-01.031.00/schema/create-meta-integration-error.xml" relativeToChangelogFile="true"/>

<include file="D-01.031.00/schema/create-meta-integration-partition-state.xml" relativeToChangelogFile="true"/>

package ru.sber.prm.sdex.entity

import com.fasterxml.jackson.databind.JsonNode
import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.EnumType
import jakarta.persistence.Enumerated
import jakarta.persistence.GeneratedValue
import jakarta.persistence.GenerationType
import jakarta.persistence.Id
import jakarta.persistence.PrePersist
import jakarta.persistence.PreUpdate
import jakarta.persistence.Table
import org.hibernate.annotations.JdbcTypeCode
import org.hibernate.type.SqlTypes
import ru.sber.prm.sdex.enumerator.MetaIntegrationErrorStatus
import java.time.OffsetDateTime

/**
 * Ошибка обработки входящего Kafka-сообщения META.
 */
@Entity
@Table(name = "meta_integration_error")
open class MetaIntegrationErrorEntity(

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    var id: Long? = null,

    @Column(name = "consumer_name", nullable = false, length = 255)
    var consumerName: String,

    @Column(name = "topic", nullable = false, length = 255)
    var topic: String,

    @Column(name = "partition", nullable = false)
    var partition: Int,

    @Column(name = "message_offset", nullable = false)
    var messageOffset: Long,

    @Column(name = "record_key", columnDefinition = "TEXT")
    var recordKey: String? = null,

    @Column(name = "retry_count", nullable = false)
    var retryCount: Int = 0,

    @Column(name = "error_code", length = 255)
    var errorCode: String? = null,

    @Column(name = "error_description", nullable = false, columnDefinition = "TEXT")
    var errorDescription: String,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "payload", columnDefinition = "JSONB")
    var payload: JsonNode? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 32)
    var status: MetaIntegrationErrorStatus = MetaIntegrationErrorStatus.PENDING,

    @Column(name = "created_at", nullable = false, updatable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var createdAt: OffsetDateTime? = null,

    @Column(name = "updated_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var updatedAt: OffsetDateTime? = null,

    @Column(name = "resolved_at", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var resolvedAt: OffsetDateTime? = null

) {

    @PrePersist
    fun onCreate() {
        val now = OffsetDateTime.now()
        createdAt = now
        updatedAt = now
    }

    @PreUpdate
    fun onUpdate() {
        updatedAt = OffsetDateTime.now()
    }
}

package ru.sber.prm.sdex.entity

import jakarta.persistence.Column
import jakarta.persistence.Embeddable
import java.io.Serializable

/**
 * Составной идентификатор состояния партиции Kafka.
 */
@Embeddable
data class MetaIntegrationPartitionStateId(

    @Column(name = "consumer_name", nullable = false, length = 255)
    var consumerName: String = "",

    @Column(name = "topic", nullable = false, length = 255)
    var topic: String = "",

    @Column(name = "partition", nullable = false)
    var partition: Int = 0

) : Serializable

package ru.sber.prm.sdex.entity

import jakarta.persistence.Column
import jakarta.persistence.EmbeddedId
import jakarta.persistence.Entity
import jakarta.persistence.PrePersist
import jakarta.persistence.PreUpdate
import jakarta.persistence.Table
import java.time.OffsetDateTime

/**
 * Техническое состояние партиции Kafka интеграции с META.
 */
@Entity
@Table(name = "meta_integration_partition_state")
open class MetaIntegrationPartitionStateEntity(

    @EmbeddedId
    var id: MetaIntegrationPartitionStateId,

    @Column(name = "initial_start_offset", nullable = false, updatable = false)
    var initialStartOffset: Long,

    @Column(name = "initial_end_offset", nullable = false, updatable = false)
    var initialEndOffset: Long,

    @Column(name = "committed_offset")
    var committedOffset: Long? = null,

    @Column(name = "created_at", nullable = false, updatable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var createdAt: OffsetDateTime? = null,

    @Column(name = "updated_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var updatedAt: OffsetDateTime? = null

) {

    @PrePersist
    fun onCreate() {
        val now = OffsetDateTime.now()
        createdAt = now
        updatedAt = now
    }

    @PreUpdate
    fun onUpdate() {
        updatedAt = OffsetDateTime.now()
    }
}

/**
 * Статус обработки ошибочного Kafka-сообщения.
 */
enum class MetaIntegrationErrorStatus {
    PENDING,
    RESOLVED
}

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository
import ru.sber.prm.sdex.entity.MetaIntegrationErrorEntity

/**
 * Доступ к ошибкам обработки Kafka-сообщений META.
 */
@Repository
interface MetaIntegrationErrorRepository : JpaRepository<MetaIntegrationErrorEntity, Long> {

    /**
     * Возвращает зарегистрированную ошибку обработки конкретного Kafka-сообщения.
     */
    fun findByConsumerNameAndTopicAndPartitionAndMessageOffset(
        consumerName: String,
        topic: String,
        partition: Int,
        messageOffset: Long
    ): MetaIntegrationErrorEntity?
}

package ru.sber.prm.sdex.repository

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateEntity
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateId

/**
 * Доступ к техническому состоянию партиций Kafka.
 */
@Repository
interface MetaIntegrationPartitionStateRepository :
    JpaRepository<MetaIntegrationPartitionStateEntity, MetaIntegrationPartitionStateId>

package ru.sber.prm.sdex.service

import com.fasterxml.jackson.databind.ObjectMapper
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.sdex.entity.MetaIntegrationErrorEntity
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateEntity
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateId
import ru.sber.prm.sdex.enumerator.MetaIntegrationErrorStatus
import ru.sber.prm.sdex.repository.MetaIntegrationErrorRepository
import ru.sber.prm.sdex.repository.MetaIntegrationPartitionStateRepository
import java.time.OffsetDateTime
import java.util.Base64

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
    @Transactional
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
     * Закрывает ранее зарегистрированную ошибку при успешной
     * повторной обработке Kafka-сообщения.
     */
    @Transactional
    fun markResolved(
        consumerName: String,
        topic: String,
        partition: Int,
        offset: Long
    ) {
        val error = metaIntegrationErrorRepository
            .findByConsumerNameAndTopicAndPartitionAndMessageOffset(
                consumerName = consumerName,
                topic = topic,
                partition = partition,
                messageOffset = offset
            ) ?: return

        if (error.status == MetaIntegrationErrorStatus.RESOLVED) {
            return
        }

        error.status = MetaIntegrationErrorStatus.RESOLVED
        error.resolvedAt = OffsetDateTime.now()

        metaIntegrationErrorRepository.save(error)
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
    ) {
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

        state.committedOffset = committedOffset

        metaIntegrationPartitionStateRepository.save(state)
    }
}

package ru.sber.prm.sdex.configuration

import org.apache.kafka.clients.consumer.Consumer as KafkaConsumer
import org.apache.kafka.common.TopicPartition
import org.springframework.cloud.stream.binder.kafka.KafkaBindingRebalanceListener
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import org.springframework.kafka.listener.CommonContainerStoppingErrorHandler
import org.springframework.kafka.listener.CommonErrorHandler
import org.springframework.messaging.Message
import ru.sber.prm.sdex.client.aibackend.PrmAiBackendFeignClient
import ru.sber.prm.sdex.kafka.MetaKafkaMessageProcessor
import ru.sber.prm.sdex.service.MetaIntegrationStorageService
import java.util.function.Consumer

@Configuration
class MetaKafkaConsumerConfiguration(
    private val metaKafkaMessageProcessor: MetaKafkaMessageProcessor,
    private val prmAiBackendFeignClient: PrmAiBackendFeignClient,
    private val metaIntegrationStorageService: MetaIntegrationStorageService
) {

    @Bean
    fun edasControlObjectConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                prmAiBackendFeignClient::receiveEdasControlObject
            )
        }

    @Bean
    fun metaNsiItemConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                prmAiBackendFeignClient::receiveMetaNsiItem
            )
        }

    @Bean
    fun metaAiAgentConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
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
                consumer: KafkaConsumer<*, *>,
                partitions: Collection<TopicPartition>,
                initial: Boolean
            ) {
                if (bindingName !in META_BINDINGS || partitions.isEmpty()) {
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
            }
        }

    /**
     * Останавливает Kafka-контейнер при непредвиденной ошибке,
     * не обработанной процессором сообщений.
     */
    @Bean
    fun metaKafkaUnexpectedErrorHandler(): CommonErrorHandler =
        CommonContainerStoppingErrorHandler()

    companion object {

        private val META_BINDINGS = setOf(
            "edasControlObjectConsumer-in-0",
            "metaNsiItemConsumer-in-0",
            "metaAiAgentConsumer-in-0"
        )
    }
}

package ru.sber.prm.sdex.kafka

import com.fasterxml.jackson.core.JsonProcessingException
import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import feign.FeignException
import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.common.TopicPartition
import org.slf4j.LoggerFactory
import org.springframework.kafka.support.Acknowledgment
import org.springframework.kafka.support.KafkaHeaders
import org.springframework.kafka.support.KafkaNull
import org.springframework.messaging.Message
import org.springframework.retry.support.RetryTemplate
import org.springframework.stereotype.Component
import ru.sber.prm.sdex.service.MetaIntegrationStorageService
import java.time.Duration

@Component
class MetaKafkaMessageProcessor(
    private val objectMapper: ObjectMapper,
    private val metaIntegrationStorageService: MetaIntegrationStorageService
) {

    private val log = LoggerFactory.getLogger(javaClass)

    private val retryTemplate = RetryTemplate.builder()
        .maxAttempts(3)
        .fixedBackoff(1000L)
        .build()

    /**
     * Обрабатывает входящее Kafka-сообщение и передает его в AI Backend.
     *
     * При ошибке обработки сохраняет сообщение в таблицу ошибок.
     * Подтверждает offset после успешной обработки сообщения
     * либо успешного сохранения ошибки.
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

        val rawPayload = when (val payload = message.payload) {
            is ByteArray -> payload
            is KafkaNull -> null
            else -> throw IllegalStateException(
                "Unexpected META Kafka payload type: ${payload.javaClass.simpleName}"
            )
        }

        log.info(
            "Received META Kafka message: consumerName={}, topic={}, partition={}, offset={}",
            consumerName, topic, partition, offset
        )

        var attempts = 0

        val processingError = try {
            retryTemplate.execute<Unit, Exception> { context ->
                attempts = context.retryCount + 1

                val payload = deserialize(rawPayload)

                sender(payload)
            }

            null
        } catch (exception: Exception) {
            exception
        }

        try {
            if (processingError != null) {
                metaIntegrationStorageService.saveError(
                    consumerName = consumerName,
                    topic = topic,
                    partition = partition,
                    offset = offset,
                    recordKey = recordKey,
                    retryCount = attempts,
                    errorCode = getErrorCode(processingError),
                    errorDescription = getErrorDescription(processingError),
                    payload = rawPayload
                )

                log.warn(
                    "META Kafka message saved to error table: topic={}, partition={}, offset={}, errorCode={}",
                    topic, partition, offset, getErrorCode(processingError)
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
        } catch (exception: Exception) {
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
     * Десериализует входящее сообщение в JSON-объект.
     */
    private fun deserialize(rawPayload: ByteArray?): ObjectNode {
        requireNotNull(rawPayload) {
            "META Kafka message payload is empty"
        }

        val payload = objectMapper.reader()
            .with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)
            .readTree(rawPayload)

        require(payload is ObjectNode) {
            "META Kafka message payload must be a JSON object"
        }

        return payload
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
                [topicPartition]?.offset() ?: return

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
     * Определяет код ошибки обработки сообщения.
     */
    private fun getErrorCode(exception: Exception): String =
        when (exception) {
            is FeignException -> "FEIGN_${exception.status()}"
            is JsonProcessingException -> "INVALID_JSON"
            is IllegalArgumentException -> "INVALID_PAYLOAD"
            else -> exception.javaClass.simpleName
        }

    /**
     * Формирует описание ошибки без вывода исходного payload.
     */
    private fun getErrorDescription(exception: Exception): String =
        when (exception) {
            is FeignException -> "Ошибка вызова AI Backend: HTTP ${exception.status()}"
            is JsonProcessingException -> "Некорректный JSON сообщения META"
            is IllegalArgumentException -> "Некорректное содержимое сообщения META"
            else -> "Ошибка обработки сообщения: ${exception.javaClass.simpleName}"
        }
}
```
