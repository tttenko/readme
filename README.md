```java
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

object SberMockKafkaSmokeTest {

    private const val BROKER = "pvlsq-mock00081.sigma.sbrf.ru:9092"
    private const val TIMEOUT_SECONDS = 30L

    private data class TopicConfig(
        val name: String,
        val requestTopic: String,
        val replyTopic: String,
        val expectedGuid: String? = null
    )

    private val topics = listOf(
        TopicConfig(
            name = "EDAS Control Objects",
            requestTopic = "pult.meta.edas.request",
            replyTopic = "pult.meta.edas.reply"
        ),
        TopicConfig(
            name = "META NSI Directories",
            requestTopic = "pult.meta.nsi.request",
            replyTopic = "pult.meta.nsi.reply",
            expectedGuid = "550e8400-e29b-41d4-a716-446655440002"
        ),
        TopicConfig(
            name = "META AI Agent Registry",
            requestTopic = "pult.meta.ai-agent.request",
            replyTopic = "pult.meta.ai-agent.reply"
        )
    )

    @JvmStatic
    fun main(args: Array<String>) {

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

        KafkaConsumer<String, String>(consumerProperties).use { consumer ->

            // Получаем партиции всех reply-топиков
            val partitions = topics.flatMap { topic ->

                val topicPartitions = consumer
                    .partitionsFor(topic.replyTopic, Duration.ofSeconds(10))
                    .map { TopicPartition(it.topic(), it.partition()) }

                check(topicPartitions.isNotEmpty()) {
                    "Не найдены партиции топика ${topic.replyTopic}"
                }

                println(
                    "Топик ${topic.replyTopic}: " +
                        "найдено партиций ${topicPartitions.size}"
                )

                topicPartitions
            }

            // Подключаемся ко всем партициям
            consumer.assign(partitions)

            // Читаем только новые сообщения
            consumer.seekToEnd(partitions)

            partitions.forEach {
                consumer.position(it, Duration.ofSeconds(10))
            }

            // Отправляем запросы во все request-топики
            KafkaProducer<String, String>(producerProperties).use { producer ->

                topics.forEach { topic ->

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

            // Топики, от которых ещё ожидаем ответ
            val pendingTopics = topics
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

                    if (
                        topic.expectedGuid != null &&
                        !payload.contains(topic.expectedGuid)
                    ) {
                        continue
                    }

                    println()
                    println("========================================")
                    println("Ответ успешно получен: ${topic.name}")
                    println("Topic: ${record.topic()}")
                    println("Partition: ${record.partition()}")
                    println("Offset: ${record.offset()}")
                    println("Payload: $payload")
                    println("========================================")

                    pendingTopics.remove(record.topic())
                }
            }

            // Выводим итоговый результат
            println()
            println("========== РЕЗУЛЬТАТ ПРОВЕРКИ ==========")

            topics.forEach { topic ->
                val status = if (topic.replyTopic in pendingTopics) {
                    "FAILED"
                } else {
                    "SUCCESS"
                }

                println("${topic.name}: $status")
            }

            println("========================================")

            check(pendingTopics.isEmpty()) {
                "Не получены ответы за $TIMEOUT_SECONDS секунд: " +
                    pendingTopics.keys.joinToString()
            }

            println("Все три топика успешно проверены!")
        }
    }
}
```
