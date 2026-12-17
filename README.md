```java


package ru.sber.prm.sdex.kafka

import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import feign.FeignException
import feign.Request
import io.mockk.*
import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.clients.consumer.ConsumerGroupMetadata
import org.apache.kafka.common.TopicPartition
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.springframework.dao.DataAccessResourceFailureException
import org.springframework.kafka.support.Acknowledgment
import org.springframework.kafka.support.KafkaHeaders
import org.springframework.kafka.support.KafkaNull
import org.springframework.messaging.support.MessageBuilder
import org.springframework.transaction.TransactionSystemException
import ru.sber.prm.sdex.kafka.meta.MetaKafkaMessageProcessor
import ru.sber.prm.sdex.kafka.meta.MetaMessageSource
import ru.sber.prm.sdex.kafka.meta.MetaPartitionProgress
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import java.nio.charset.StandardCharsets
import java.time.Duration

/** Проверяет отправку сообщений META, регистрацию ошибок и порядок подтверждения Kafka offset. */
internal class MetaKafkaMessageProcessorTest {

    private val objectMapper = ObjectMapper()
    private val storage = mockk<MetaIntegrationStorageService>(relaxUnitFun = true)
    private val progress = mockk<MetaPartitionProgress>(relaxUnitFun = true)
    private val consumer = mockk<Consumer<ByteArray, ByteArray>>()
    private val acknowledgment = mockk<Acknowledgment>(relaxUnitFun = true)
    private val topicPartition = TopicPartition(TOPIC, PARTITION)

    private val processor = MetaKafkaMessageProcessor(
        objectMapper = objectMapper,
        storage = storage,
        progress = progress,
        maxAttempts = MAX_ATTEMPTS,
        intervalMs = 1L
    )

    @BeforeEach
    fun setUp() {
        every { consumer.groupMetadata() } returns ConsumerGroupMetadata(GROUP)
    }

    @Test
    fun `отправляет сообщение один раз и передаёт прогресс после ACK`() {
        val json = """{"code":"CI123","additional_field":"additional_value"}"""
        val sent = mutableListOf<ObjectNode>()

        processor.process(message(json.toByteArray()), MetaMessageSource.AI) { sent.add(it) }

        assertThat(sent).hasSize(1)
        assertThat(sent.single()).isEqualTo(objectMapper.readTree(json))
        verifySuccess()
    }

    @Test
    fun `исключает поля К2 агента только на верхнем уровне`() {
        val json = """{"id":"123","block_owner":"secret","execution_aef":true,"nested":{"block_owner":"keep"}}"""
        val expected = """{"id":"123","nested":{"block_owner":"keep"}}"""
        val sent = mutableListOf<ObjectNode>()

        processor.process(message(json.toByteArray()), MetaMessageSource.AI) { sent.add(it) }

        assertThat(sent.single()).isEqualTo(objectMapper.readTree(expected))
        verifySuccess()
    }

    @Test
    fun `очищает EDAS до отправки и записи ошибки без повторов при HTTP 400`() {
        val json = """
            {
                "code": "CI123",
                "centralization_level": "secret",
                "block_owner": "secret",
                "block_owner_name": "secret",
                "technological_status": "secret",
                "outside_sbergile": false
            }
        """.trimIndent()
        val sent = mutableListOf<ObjectNode>()

        processor.process(message(json.toByteArray(), UUID_KEY), MetaMessageSource.EDAS) {
            sent.add(it)
            throw feignException(400)
        }

        assertThat(sent.single()).isEqualTo(objectMapper.readTree(PAYLOAD))
        verifyFailure("FEIGN_400", key = UUID_KEY, expectedJson = PAYLOAD)
    }

    @Test
    fun `передаёт поля НСИ без фильтрации AI и EDAS`() {
        val json = """{"directory":"ai_agent_status","block_owner":"keep","execution_aef":true}"""
        val sent = mutableListOf<ObjectNode>()

        processor.process(message(json.toByteArray()), MetaMessageSource.NSI) { sent.add(it) }

        assertThat(sent.single()).isEqualTo(objectMapper.readTree(json))
        verifySuccess()
    }

    @Test
    fun `отклоняет JSON массив без сохранения исходного тела`() {
        verifyInvalid("[]".toByteArray(), "INVALID_PAYLOAD")
    }

    @Test
    fun `не сохраняет тело повреждённого JSON и не вызывает backend`() {
        verifyInvalid("""{"block_owner":"secret","code":""".toByteArray(), "INVALID_JSON")
    }

    @Test
    fun `отклоняет второй JSON объект после первого`() {
        verifyInvalid("{} {}".toByteArray(), "INVALID_JSON")
    }

    @Test
    fun `обрабатывает KafkaNull без вызова backend`() {
        verifyInvalid(KafkaNull.INSTANCE, "INVALID_PAYLOAD")
    }

    @Test
    fun `отклоняет строковый payload вместо ByteArray`() {
        verifyInvalid(PAYLOAD, "INVALID_PAYLOAD")
    }

    @Test
    fun `при HTTP 500 исчерпывает попытки и сохраняет только очищенный JSON агента`() {
        val raw = """{"code":"CI123","block_owner":"secret","execution_aef":false}"""
        val sent = mutableListOf<ObjectNode>()

        processor.process(message(raw.toByteArray(), "invalid-key"), MetaMessageSource.AI) {
            sent.add(it.deepCopy())
            throw feignException(500)
        }

        assertThat(sent).hasSize(MAX_ATTEMPTS)
        sent.forEach { assertThat(it).isEqualTo(objectMapper.readTree(PAYLOAD)) }
        verifyFailure("FEIGN_500", attempts = MAX_ATTEMPTS, expectedJson = PAYLOAD)
    }

    @Test
    fun `завершает повторы после успешной второй попытки`() {
        var attempts = 0

        processor.process(message(), MetaMessageSource.AI) {
            attempts++
            if (attempts == 1) throw feignException(503)
        }

        assertThat(attempts).isEqualTo(2)
        verifySuccess()
    }

    @Test
    fun `останавливается при постоянной ошибке после временной`() {
        var attempts = 0

        processor.process(message(), MetaMessageSource.AI) {
            attempts++
            throw feignException(if (attempts == 1) 429 else 400)
        }

        assertThat(attempts).isEqualTo(2)
        verifyFailure("FEIGN_400", attempts = 2, expectedJson = PAYLOAD)
    }

    @Test
    fun `пробрасывает неожиданную ошибку без повтора и подтверждения`() {
        val failure = IllegalStateException("AI Backend unavailable")
        var attempts = 0

        val thrown = assertThrows<IllegalStateException> {
            processor.process(message(), MetaMessageSource.AI) {
                attempts++
                throw failure
            }
        }

        assertThat(thrown).isSameAs(failure)
        assertThat(attempts).isEqualTo(1)
        verify { listOf(storage, acknowledgment, progress) wasNot Called }
    }

    @Test
    fun `при сбое записи ошибки вызывает только NACK и не обновляет прогресс`() {
        every {
            storage.saveError(GROUP, TOPIC, PARTITION, OFFSET, null, 1, "INVALID_PAYLOAD", any(), null)
        } throws DataAccessResourceFailureException("database is unavailable")

        processor.process(message("[]".toByteArray()), MetaMessageSource.AI) {
            error("Массив не должен отправляться в backend")
        }

        verifySequence {
            storage.saveError(GROUP, TOPIC, PARTITION, OFFSET, null, 1, "INVALID_PAYLOAD", any(), null)
            acknowledgment.nack(Duration.ofSeconds(5))
        }
        verify { progress wasNot Called }
    }

    @Test
    fun `при сбое транзакции закрытия ошибки вызывает NACK без обновления прогресса`() {
        every { storage.markResolved(GROUP, TOPIC, PARTITION, OFFSET) } throws
            TransactionSystemException("commit failed")

        processor.process(message(), MetaMessageSource.AI) {}

        verifySequence {
            storage.markResolved(GROUP, TOPIC, PARTITION, OFFSET)
            acknowledgment.nack(Duration.ofSeconds(5))
        }
        verify { progress wasNot Called }
    }

    @Test
    fun `не обновляет прогресс если подтверждение offset завершилось ошибкой`() {
        val failure = IllegalStateException("ack failed")
        every { acknowledgment.acknowledge() } throws failure

        val thrown = assertThrows<IllegalStateException> {
            processor.process(message(), MetaMessageSource.AI) {}
        }

        assertThat(thrown).isSameAs(failure)
        verifySequence {
            storage.markResolved(GROUP, TOPIC, PARTITION, OFFSET)
            acknowledgment.acknowledge()
        }
        verify { progress wasNot Called }
    }

    private fun verifyInvalid(raw: Any, code: String) {
        processor.process(message(raw), MetaMessageSource.AI) {
            error("Некорректное сообщение не должно отправляться в backend")
        }
        verifyFailure(code)
    }

    private fun verifySuccess() {
        verifySequence {
            storage.markResolved(GROUP, TOPIC, PARTITION, OFFSET)
            acknowledgment.acknowledge()
            progress.afterAck(consumer, GROUP, topicPartition)
        }
    }

    private fun verifyFailure(code: String, attempts: Int = 1, key: String? = null, expectedJson: String? = null) {
        verifySequence {
            storage.saveError(
                consumerName = GROUP,
                topic = TOPIC,
                partition = PARTITION,
                offset = OFFSET,
                recordKey = key,
                retryCount = attempts,
                errorCode = code,
                errorDescription = match<String> { it.isNotBlank() && !it.contains("secret") },
                payload = matchNullable<ByteArray> { bytes ->
                    if (expectedJson == null) bytes == null
                    else bytes != null && objectMapper.readTree(bytes) == objectMapper.readTree(expectedJson)
                }
            )
            acknowledgment.acknowledge()
            progress.afterAck(consumer, GROUP, topicPartition)
        }
    }

    private fun message(payload: Any = PAYLOAD.toByteArray(), key: String? = null) = MessageBuilder
        .withPayload(payload)
        .setHeader(KafkaHeaders.RECEIVED_TOPIC, TOPIC)
        .setHeader(KafkaHeaders.RECEIVED_PARTITION, PARTITION)
        .setHeader(KafkaHeaders.OFFSET, OFFSET)
        .setHeader(KafkaHeaders.RECEIVED_KEY, key)
        .setHeader(KafkaHeaders.CONSUMER, consumer)
        .setHeader(KafkaHeaders.ACKNOWLEDGMENT, acknowledgment)
        .build()

    private fun feignException(status: Int): FeignException {
        val request = Request.create(
            Request.HttpMethod.POST,
            "/api/meta",
            emptyMap(),
            ByteArray(0),
            StandardCharsets.UTF_8,
            null
        )

        return FeignException.errorStatus(
            "PrmAiBackendFeignClient#receive",
            feign.Response.builder()
                .status(status)
                .reason("Server error")
                .request(request)
                .headers(emptyMap<String, Collection<String>>())
                .build()
        )
    }

    private companion object {
        const val GROUP = "meta-test-consumer"
        const val TOPIC = "meta-test"
        const val PARTITION = 0
        const val OFFSET = 42L
        const val MAX_ATTEMPTS = 4
        const val UUID_KEY = "550e8400-e29b-41d4-a716-446655440001"
        const val PAYLOAD = """{"code":"CI123"}"""
    }
}

```
