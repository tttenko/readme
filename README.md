```java

{
  "guid": "550e8400-e29b-41d4-a716-446655440100",
  "kafka_id": 9001,
  "code": "MODULE-9001",
  "service_desk_id": "CI00000901",
  "short_name": "Тестовый модуль",
  "full_name": "Тестовый объект управления EDAS",
  "short_description": "Проверка синхронизации META",
  "status": "550e8400-e29b-41d4-a716-446655440103",
  "ai_technologies": true,
  "is_reusable": false,
  "released_in_pilot_operation_date": "2026-11-01T10:00:00Z",
  "released_in_production_operation_date": "2026-12-01T10:00:00Z",
  "release_name_trial": "release-1.0",
  "release_url_trial": "https://example.com/releases/1.0",
  "release_name_production": "release-2.0",
  "release_url_production": "https://example.com/releases/2.0",
  "date_create": "2026-11-01T09:00:00Z",
  "date_last_change": "2026-12-14T09:00:00Z"
}

{
  "id": "550e8400-e29b-41d4-a716-446655440101",
  "ci": "AG-00000901",
  "crossgoal": "CROSSGOAL-12345",
  "name": "Тестовый ИИ-агент META",
  "description": "Проверка автоматической синхронизации",
  "is_agent": true,
  "gigausage": "GIGAUSAGE-9001",
  "status": "550e8400-e29b-41d4-a716-446655440102",
  "criticality": "550e8400-e29b-41d4-a716-446655440104",
  "maturity": 500,
  "process_absent": false,
  "process": [
    "550e8400-e29b-41d4-a716-446655440105"
  ],
  "ekou": [100, 200],
  "g1_llm_usage": true,
  "g2_external_sources": true,
  "g3_tools_select": true,
  "g4_agent_cycle": true,
  "g5_reproducibility": true,
  "validation": true,
  "risk_assessment": false,
  "module_control_object_id": "550e8400-e29b-41d4-a716-446655440100",
  "fp_control_object_id": null,
  "date_last_change": "2026-12-14T09:00:00Z"
}

{
  "directory": "ai_agent_status",
  "ck_id": "550e8400-e29b-41d4-a716-446655440102",
  "ck_parent": null,
  "ck_code": "DESIGN",
  "cv_name": "Проектирование",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}

{
  "directory": "as_status_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440103",
  "ck_parent": null,
  "ck_code": "EXPLOIT",
  "cv_name": "Промышленная эксплуатация",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}

{
  "directory": "as_criticality_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440104",
  "ck_parent": null,
  "ck_code": "MISSION_CRITICAL",
  "cv_name": "Mission Critical",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}


package ru.sber.prm.sdex.kafka

import com.fasterxml.jackson.databind.ObjectMapper
import org.apache.kafka.clients.consumer.ConsumerConfig
import org.apache.kafka.clients.consumer.KafkaConsumer
import org.apache.kafka.clients.producer.KafkaProducer
import org.apache.kafka.clients.producer.ProducerConfig
import org.apache.kafka.clients.producer.ProducerRecord
import org.apache.kafka.common.TopicPartition
import org.apache.kafka.common.serialization.StringDeserializer
import org.apache.kafka.common.serialization.StringSerializer
import java.time.Duration
import java.util.concurrent.TimeUnit

/**
 * Проверяет получение сообщений из Kafka-эмуляций СберМока.
 *
 * Позволяет инициировать отправку сообщений:
 * - из всех трех топиков;
 * - из одного выбранного топика;
 * - из нескольких выбранных топиков.
 *
 * Не влияет на offset рабочих consumer group приложения.
 */
object SberMockKafkaSmokeTest {

    private const val BROKER =
        "pvlsq-mock00081.sigma.sbrf.ru:9092"

    private const val TIMEOUT_SECONDS = 30L

    private val objectMapper = ObjectMapper()

    /**
     * Конфигурация тестируемой Kafka-эмуляции.
     */
    private data class TopicConfig(
        val source: String,
        val name: String,
        val requestTopic: String,
        val replyTopic: String,
        val identifierField: String,
        val expectedGuids: Set<String>
    )

    /**
     * Тестируемые топики и ожидаемые идентификаторы объектов.
     */
    private val topics = listOf(
        TopicConfig(
            source = "edas",
            name = "EDAS Control Objects",
            requestTopic = "pult.meta.edas.request",
            replyTopic = "pult.meta.edas.reply",
            identifierField = "guid",
            expectedGuids = setOf(
                "550e8400-e29b-41d4-a716-446655440100"
            )
        ),
        TopicConfig(
            source = "nsi",
            name = "META NSI Directories",
            requestTopic = "pult.meta.nsi.request",
            replyTopic = "pult.meta.nsi.reply",
            identifierField = "ck_id",
            expectedGuids = setOf(
                "550e8400-e29b-41d4-a716-446655440102",
                "550e8400-e29b-41d4-a716-446655440103",
                "550e8400-e29b-41d4-a716-446655440104"
            )
        ),
        TopicConfig(
            source = "ai-agent",
            name = "META AI Agent Registry",
            requestTopic = "pult.meta.ai-agent.request",
            replyTopic = "pult.meta.ai-agent.reply",
            identifierField = "id",
            expectedGuids = setOf(
                "550e8400-e29b-41d4-a716-446655440101"
            )
        )
    )

    @JvmStatic
    fun main(args: Array<String>) {

        val selectedTopics = selectTopics(args)

        val consumerProperties = mapOf<String, Any>(
            ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG to BROKER,
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG to StringDeserializer::class.java,
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG to StringDeserializer::class.java,
            ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG to false
        )

        val producerProperties = mapOf<String, Any>(
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG to BROKER,
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG to StringSerializer::class.java,
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG to StringSerializer::class.java,
            ProducerConfig.MAX_BLOCK_MS_CONFIG to 10_000
        )

        println("==========================================")
        println("Запуск проверки Kafka-топиков СберМока")
        println("Broker: $BROKER")
        println("Топики: ${selectedTopics.joinToString { it.source }}")
        println("==========================================")

        KafkaConsumer<String, String>(consumerProperties).use { consumer ->

            // Получаем все партиции выбранных reply-топиков.
            val partitions = selectedTopics.flatMap { topic ->

                val topicPartitions = consumer
                    .partitionsFor(
                        topic.replyTopic,
                        Duration.ofSeconds(10)
                    )
                    .map {
                        TopicPartition(
                            it.topic(),
                            it.partition()
                        )
                    }

                check(topicPartitions.isNotEmpty()) {
                    "Не найдены партиции топика ${topic.replyTopic}"
                }

                println(
                    "Топик ${topic.replyTopic}: " +
                        "найдено партиций ${topicPartitions.size}"
                )

                topicPartitions
            }

            // Назначаем партиции тестовому консьюмеру.
            consumer.assign(partitions)

            // Начинаем чтение с конца топиков,
            // чтобы не обрабатывать ранее опубликованные сообщения.
            consumer.seekToEnd(partitions)

            // Фиксируем начальные позиции до отправки запросов.
            partitions.forEach { partition ->
                val position = consumer.position(
                    partition,
                    Duration.ofSeconds(10)
                )

                println(
                    "Начальная позиция: " +
                        "topic=${partition.topic()}, " +
                        "partition=${partition.partition()}, " +
                        "offset=$position"
                )
            }

            // Отправляем запросы в выбранные request-топики.
            KafkaProducer<String, String>(producerProperties).use { producer ->

                selectedTopics.forEach { topic ->

                    val metadata = producer.send(
                        ProducerRecord<String, String>(
                            topic.requestTopic,
                            "{}"
                        )
                    ).get(15, TimeUnit.SECONDS)

                    println()
                    println("Запрос успешно отправлен: ${topic.name}")
                    println("Topic: ${metadata.topic()}")
                    println("Partition: ${metadata.partition()}")
                    println("Offset: ${metadata.offset()}")
                }
            }

            // Храним топики, от которых еще ожидаем ответы.
            val pendingTopics = selectedTopics
                .associateBy { it.replyTopic }
                .toMutableMap()

            println()
            println("Ожидание ответов от СберМока...")

            val deadline = System.nanoTime() +
                TimeUnit.SECONDS.toNanos(TIMEOUT_SECONDS)

            while (
                System.nanoTime() < deadline &&
                pendingTopics.isNotEmpty()
            ) {
                val records = consumer.poll(Duration.ofSeconds(1))

                for (record in records) {

                    val topic = pendingTopics[record.topic()]
                        ?: continue

                    val payload = record.value()
                        ?: continue

                    if (payload.isBlank()) {
                        continue
                    }

                    // Проверяем корректность JSON и идентификатор объекта.
                    if (!isExpectedPayload(topic, payload)) {
                        continue
                    }

                    println()
                    println("==========================================")
                    println("Ответ успешно получен: ${topic.name}")
                    println("Topic: ${record.topic()}")
                    println("Partition: ${record.partition()}")
                    println("Offset: ${record.offset()}")
                    println("Payload:")
                    println(prettyPrintPayload(payload))
                    println("==========================================")

                    pendingTopics.remove(record.topic())
                }
            }

            // Выводим итоговый результат проверки.
            println()
            println("========== РЕЗУЛЬТАТ ПРОВЕРКИ ==========")

            selectedTopics.forEach { topic ->

                val status = if (topic.replyTopic in pendingTopics) {
                    "FAILED"
                } else {
                    "SUCCESS"
                }

                println("${topic.name}: $status")
            }

            println("==========================================")

            check(pendingTopics.isEmpty()) {
                "Не получены ожидаемые ответы за " +
                    "$TIMEOUT_SECONDS секунд: " +
                    pendingTopics.keys.joinToString()
            }

            println()
            println("Все выбранные топики успешно проверены!")
        }
    }

    /**
     * Определяет топики для проверки на основании аргументов запуска.
     *
     * Без аргументов проверяются все топики.
     */
    private fun selectTopics(
        args: Array<String>
    ): List<TopicConfig> {

        if (args.isEmpty()) {
            return topics
        }

        val supportedSources = topics
            .map { it.source }
            .toSet()

        val unknownSources = args.toSet() - supportedSources

        require(unknownSources.isEmpty()) {
            "Неизвестные источники: ${unknownSources.joinToString()}. " +
                "Допустимые значения: ${supportedSources.joinToString()}"
        }

        return topics.filter { topic ->
            topic.source in args
        }
    }

    /**
     * Проверяет, что полученное сообщение содержит корректный
     * JSON-объект с ожидаемым идентификатором.
     */
    private fun isExpectedPayload(
        topic: TopicConfig,
        payload: String
    ): Boolean {

        val payloadJson = runCatching {
            objectMapper.readTree(payload)
        }.getOrNull()

        if (payloadJson == null || !payloadJson.isObject) {
            println(
                "Пропущено некорректное JSON-сообщение: " +
                    "topic=${topic.replyTopic}"
            )

            return false
        }

        val actualGuid = payloadJson
            .path(topic.identifierField)
            .asText()

        if (actualGuid !in topic.expectedGuids) {
            println(
                "Пропущено сообщение с неожиданным GUID: " +
                    "topic=${topic.replyTopic}, " +
                    "actualGuid=$actualGuid"
            )

            return false
        }

        return true
    }

    /**
     * Форматирует JSON для удобного отображения в консоли.
     */
    private fun prettyPrintPayload(
        payload: String
    ): String {

        return runCatching {
            val payloadJson = objectMapper.readTree(payload)

            objectMapper
                .writerWithDefaultPrettyPrinter()
                .writeValueAsString(payloadJson)
        }.getOrDefault(payload)
    }
}




```
