```java
package ru.sber.prm.sdex.kafka

import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.ObjectMapper
import org.apache.kafka.clients.consumer.ConsumerConfig
import org.apache.kafka.clients.consumer.KafkaConsumer
import org.apache.kafka.clients.producer.KafkaProducer
import org.apache.kafka.clients.producer.ProducerConfig
import org.apache.kafka.clients.producer.ProducerRecord
import org.apache.kafka.common.TopicPartition
import org.apache.kafka.common.serialization.StringDeserializer
import org.apache.kafka.common.serialization.StringSerializer
import java.io.IOException
import java.time.Duration
import java.util.concurrent.TimeUnit

/**
 * Ручная проверка СберМока для инициативы 455. Запускать main с одним аргументом.
 * Публикует один запрос и проверяет новый ответ. Не использует группу prm-integr.
 * Для НСИ перед запуском выбрать соответствующий ответ в эмуляции.
 */
object SberMockKafkaSmokeTest {

    private const val BROKER = "pvlsq-mock00081.sigma.sbrf.ru:9092"
    private const val TIMEOUT_SECONDS = 30L
    private const val AGENT = "550e8400-e29b-41d4-a716-446655440001"
    private const val MODULE = "550e8400-e29b-41d4-a716-446655440000"
    private const val AGENT_STATUS = "550e8400-e29b-41d4-a716-446655440002"
    private const val CRITICALITY = "550e8400-e29b-41d4-a716-446655440003"
    private const val EDAS_STATUS = "550e8400-e29b-41d4-a716-446655440004"

    private val reader = ObjectMapper().reader().with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)

    private data class Scenario(val source: String, val expected: Map<String, String>) {
        val requestTopic = "pult.meta.$source.request"
        val replyTopic = "pult.meta.$source.reply"
        val versionField = if (source == "nsi") "ct_modify" else "date_last_change"
    }

    private fun nsi(directory: String, id: String, code: String) = Scenario(
        source = "nsi",
        expected = mapOf("directory" to directory, "ck_id" to id, "ck_code" to code)
    )

    private val scenarios = mapOf(
        "ai-agent" to Scenario(
            source = "ai-agent",
            expected = mapOf(
                "id" to AGENT,
                "crossgoal" to "CROSSGOAL-28517",
                "module_control_object_id" to MODULE,
                "status" to AGENT_STATUS,
                "criticality" to CRITICALITY
            )
        ),
        "edas" to Scenario(
            source = "edas",
            expected = mapOf("guid" to MODULE, "service_desk_id" to "CI10148966", "status" to EDAS_STATUS)
        ),
        "nsi-agent-status" to nsi("ai_agent_status", AGENT_STATUS, "DESIGN"),
        "nsi-edas-status" to nsi("as_status_type", EDAS_STATUS, "EXPLOIT"),
        "nsi-criticality" to nsi("as_criticality_type", CRITICALITY, "MISSION_CRITICAL")
    )

    @JvmStatic
    fun main(args: Array<String>) {
        val options = scenarios.keys.joinToString()
        require(args.size == 1) { "Укажи один сценарий в Program arguments. Варианты: $options" }
        val name = args.single().trim()
        val scenario = requireNotNull(scenarios[name]) { "Неизвестный сценарий. Варианты: $options" }
        val broker = System.getenv("META_KAFKA_BROKERS")?.takeIf { it.isNotBlank() } ?: BROKER
        println("Сценарий=$name, broker=$broker, reply=${scenario.replyTopic}")

        val consumerProperties = mapOf<String, Any>(
            ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG to broker,
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG to StringDeserializer::class.java,
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG to StringDeserializer::class.java,
            ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG to false,
            ConsumerConfig.AUTO_OFFSET_RESET_CONFIG to "none"
        )
        val producerProperties = mapOf<String, Any>(
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG to broker,
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG to StringSerializer::class.java,
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG to StringSerializer::class.java,
            ProducerConfig.MAX_BLOCK_MS_CONFIG to 10_000
        )

        KafkaConsumer<String, String>(consumerProperties).use { consumer ->
            observeNewReplies(consumer, scenario.replyTopic)
            KafkaProducer<String, String>(producerProperties).use { producer ->
                val request = ProducerRecord<String, String>(scenario.requestTopic, "{}")
                val sent = producer.send(request).get(15, TimeUnit.SECONDS)
                println("REQUEST topic=${sent.topic()} partition=${sent.partition()} offset=${sent.offset()}")
                awaitReply(consumer, scenario)
            }
        }
    }

    /** Фиксируем границы всех партиций до отправки, чтобы не принять старый ответ. */
    private fun observeNewReplies(consumer: KafkaConsumer<String, String>, topic: String) {
        val timeout = Duration.ofSeconds(10)
        val partitions = consumer.partitionsFor(topic, timeout).map { TopicPartition(it.topic(), it.partition()) }
        check(partitions.isNotEmpty()) { "Нет доступных партиций для $topic" }
        consumer.assign(partitions)
        val ends = consumer.endOffsets(partitions, timeout)
        for (partition in partitions) {
            val position = ends.getValue(partition)
            consumer.seek(partition, position)
            println("START topic=$topic partition=${partition.partition()} offset=$position")
        }
    }

    private fun awaitReply(consumer: KafkaConsumer<String, String>, scenario: Scenario) {
        val start = System.nanoTime()
        var received = 0
        while (System.nanoTime() - start < TimeUnit.SECONDS.toNanos(TIMEOUT_SECONDS)) {
            for (record in consumer.poll(Duration.ofMillis(500))) {
                received++
                val location = "topic=${record.topic()} partition=${record.partition()} offset=${record.offset()}"
                val mismatch = mismatchReason(scenario, record.value())
                if (mismatch != null) {
                    println("SKIP $location | $mismatch")
                    continue
                }

                println("REPLY OK $location")
                println("Ожидаемый committed_offset группы prm-integr для этой партиции >= ${record.offset() + 1}")
                println("Ответ мока получен. Обработку prm-integr и запись в backend проверь отдельно в БД.")
                return
            }
        }
        error("За $TIMEOUT_SECONDS с в ${scenario.replyTopic} получено $received сообщений, подходящего ответа нет. " +
            "Перед повтором проверь настройки мока и БД. Полученные сообщения мог обработать prm-integr.")
    }

    /** Возвращает причину несовпадения без вывода тела сообщения в лог. */
    private fun mismatchReason(scenario: Scenario, raw: String?): String? {
        if (raw.isNullOrBlank()) return "Пустое сообщение"
        val json = try {
            reader.readTree(raw)
        } catch (ex: IOException) {
            return "Некорректный JSON"
        }
        if (json == null || !json.isObject) return "Ожидается JSON-объект"

        for ((field, expected) in scenario.expected) {
            if (json.path(field).textValue() != expected) return "Не совпадает $field, ожидается $expected"
        }
        if (json.path(scenario.versionField).textValue().isNullOrBlank()) {
            return "В тестовом ответе отсутствует ${scenario.versionField}"
        }
        if (scenario.source == "nsi") {
            if (json.path("cl_active").booleanValue() != true || !json.path("cl_deleted").isBoolean ||
                json.path("cl_deleted").booleanValue()) return "Ожидается активная неудалённая запись НСИ"
            if (json.path("cv_name").textValue().isNullOrBlank()) return "Не заполнено cv_name"
        }
        return null
    }
}


ai agent
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "ci": "AG-00000001",
  "crossgoal": "CROSSGOAL-28517",
  "name": "Тестовый ИИ-агент META",
  "description": "Проверка автоматической синхронизации",
  "is_agent": true,
  "gigausage": "GIGAUSAGE-001",
  "maturity": 500,
  "status": "550e8400-e29b-41d4-a716-446655440002",
  "criticality": "550e8400-e29b-41d4-a716-446655440003",
  "module_control_object_id": "550e8400-e29b-41d4-a716-446655440000",
  "process_absent": true,
  "process": [],
  "g1_llm_usage": true,
  "g2_external_sources": true,
  "g3_tools_select": true,
  "g4_agent_cycle": true,
  "g5_reproducibility": true,
  "date_last_change": "2026-12-04T09:00:00Z"
}

edas
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "ci": "AG-00000001",
  "crossgoal": "CROSSGOAL-28517",
  "name": "Тестовый ИИ-агент META",
  "description": "Проверка автоматической синхронизации",
  "is_agent": true,
  "gigausage": "GIGAUSAGE-001",
  "maturity": 500,
  "status": "550e8400-e29b-41d4-a716-446655440002",
  "criticality": "550e8400-e29b-41d4-a716-446655440003",
  "module_control_object_id": "550e8400-e29b-41d4-a716-446655440000",
  "process_absent": true,
  "process": [],
  "g1_llm_usage": true,
  "g2_external_sources": true,
  "g3_tools_select": true,
  "g4_agent_cycle": true,
  "g5_reproducibility": true,
  "date_last_change": "2026-12-04T09:00:00Z"
}


package ru.sber.prm.sdex.kafka

import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.ObjectMapper
import org.apache.kafka.clients.consumer.ConsumerConfig
import org.apache.kafka.clients.consumer.KafkaConsumer
import org.apache.kafka.clients.producer.KafkaProducer
import org.apache.kafka.clients.producer.ProducerConfig
import org.apache.kafka.clients.producer.ProducerRecord
import org.apache.kafka.common.TopicPartition
import org.apache.kafka.common.serialization.StringDeserializer
import org.apache.kafka.common.serialization.StringSerializer
import java.io.IOException
import java.time.Duration
import java.util.concurrent.TimeUnit

/**
 * Ручная проверка СберМока для инициативы 455. Запускать main с одним аргументом.
 * Публикует один запрос и проверяет новый ответ. Не использует группу prm-integr.
 * Для НСИ перед запуском выбрать соответствующий ответ в эмуляции.
 */
object SberMockKafkaSmokeTest {

    private const val BROKER = "pvlsq-mock00081.sigma.sbrf.ru:9092"
    private const val TIMEOUT_SECONDS = 30L
    private const val AGENT = "550e8400-e29b-41d4-a716-446655440001"
    private const val MODULE = "550e8400-e29b-41d4-a716-446655440000"
    private const val AGENT_STATUS = "550e8400-e29b-41d4-a716-446655440002"
    private const val CRITICALITY = "550e8400-e29b-41d4-a716-446655440003"
    private const val EDAS_STATUS = "550e8400-e29b-41d4-a716-446655440004"

    private val reader = ObjectMapper().reader().with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)

    private data class Scenario(val source: String, val expected: Map<String, String>) {
        val requestTopic = "pult.meta.$source.request"
        val replyTopic = "pult.meta.$source.reply"
        val versionField = if (source == "nsi") "ct_modify" else "date_last_change"
    }

    private fun nsi(directory: String, id: String, code: String) = Scenario(
        source = "nsi",
        expected = mapOf("directory" to directory, "ck_id" to id, "ck_code" to code)
    )

    private val scenarios = mapOf(
        "ai-agent" to Scenario(
            source = "ai-agent",
            expected = mapOf(
                "id" to AGENT,
                "crossgoal" to "CROSSGOAL-28517",
                "module_control_object_id" to MODULE,
                "status" to AGENT_STATUS,
                "criticality" to CRITICALITY
            )
        ),
        "edas" to Scenario(
            source = "edas",
            expected = mapOf("guid" to MODULE, "service_desk_id" to "CI10148966", "status" to EDAS_STATUS)
        ),
        "nsi-agent-status" to nsi("ai_agent_status", AGENT_STATUS, "DESIGN"),
        "nsi-edas-status" to nsi("as_status_type", EDAS_STATUS, "EXPLOIT"),
        "nsi-criticality" to nsi("as_criticality_type", CRITICALITY, "MISSION_CRITICAL")
    )

    @JvmStatic
    fun main(args: Array<String>) {
        val options = scenarios.keys.joinToString()
        require(args.size == 1) { "Укажи один сценарий в Program arguments. Варианты: $options" }
        val name = args.single().trim()
        val scenario = requireNotNull(scenarios[name]) { "Неизвестный сценарий. Варианты: $options" }
        val broker = System.getenv("META_KAFKA_BROKERS")?.takeIf { it.isNotBlank() } ?: BROKER
        println("Сценарий=$name, broker=$broker, reply=${scenario.replyTopic}")

        val consumerProperties = mapOf<String, Any>(
            ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG to broker,
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG to StringDeserializer::class.java,
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG to StringDeserializer::class.java,
            ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG to false,
            ConsumerConfig.AUTO_OFFSET_RESET_CONFIG to "none"
        )
        val producerProperties = mapOf<String, Any>(
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG to broker,
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG to StringSerializer::class.java,
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG to StringSerializer::class.java,
            ProducerConfig.MAX_BLOCK_MS_CONFIG to 10_000
        )

        KafkaConsumer<String, String>(consumerProperties).use { consumer ->
            observeNewReplies(consumer, scenario.replyTopic)
            KafkaProducer<String, String>(producerProperties).use { producer ->
                val request = ProducerRecord<String, String>(scenario.requestTopic, "{}")
                val sent = producer.send(request).get(15, TimeUnit.SECONDS)
                println("REQUEST topic=${sent.topic()} partition=${sent.partition()} offset=${sent.offset()}")
                awaitReply(consumer, scenario)
            }
        }
    }

    /** Фиксируем границы всех партиций до отправки, чтобы не принять старый ответ. */
    private fun observeNewReplies(consumer: KafkaConsumer<String, String>, topic: String) {
        val timeout = Duration.ofSeconds(10)
        val partitions = consumer.partitionsFor(topic, timeout).map { TopicPartition(it.topic(), it.partition()) }
        check(partitions.isNotEmpty()) { "Нет доступных партиций для $topic" }
        consumer.assign(partitions)
        val ends = consumer.endOffsets(partitions, timeout)
        for (partition in partitions) {
            val position = ends.getValue(partition)
            consumer.seek(partition, position)
            println("START topic=$topic partition=${partition.partition()} offset=$position")
        }
    }

    private fun awaitReply(consumer: KafkaConsumer<String, String>, scenario: Scenario) {
        val start = System.nanoTime()
        var received = 0
        while (System.nanoTime() - start < TimeUnit.SECONDS.toNanos(TIMEOUT_SECONDS)) {
            for (record in consumer.poll(Duration.ofMillis(500))) {
                received++
                val location = "topic=${record.topic()} partition=${record.partition()} offset=${record.offset()}"
                val mismatch = mismatchReason(scenario, record.value())
                if (mismatch != null) {
                    println("SKIP $location | $mismatch")
                    continue
                }

                println("REPLY OK $location")
                println("Ожидаемый committed_offset группы prm-integr для этой партиции >= ${record.offset() + 1}")
                println("Ответ мока получен. Обработку prm-integr и запись в backend проверь отдельно в БД.")
                return
            }
        }
        error("За $TIMEOUT_SECONDS с в ${scenario.replyTopic} получено $received сообщений, подходящего ответа нет. " +
            "Перед повтором проверь настройки мока и БД. Полученные сообщения мог обработать prm-integr.")
    }

    /** Возвращает причину несовпадения без вывода тела сообщения в лог. */
    private fun mismatchReason(scenario: Scenario, raw: String?): String? {
        if (raw.isNullOrBlank()) return "Пустое сообщение"
        val json = try {
            reader.readTree(raw)
        } catch (ex: IOException) {
            return "Некорректный JSON"
        }
        if (json == null || !json.isObject) return "Ожидается JSON-объект"

        for ((field, expected) in scenario.expected) {
            if (json.path(field).textValue() != expected) return "Не совпадает $field, ожидается $expected"
        }
        if (json.path(scenario.versionField).textValue().isNullOrBlank()) {
            return "В тестовом ответе отсутствует ${scenario.versionField}"
        }
        if (scenario.source == "nsi") {
            if (json.path("cl_active").booleanValue() != true || !json.path("cl_deleted").isBoolean ||
                json.path("cl_deleted").booleanValue()) return "Ожидается активная неудалённая запись НСИ"
            if (json.path("cv_name").textValue().isNullOrBlank()) return "Не заполнено cv_name"
        }
        return null
    }
}

```
