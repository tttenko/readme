```java
package ru.sber.prm.sdex.kafka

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
    private const val REQUEST_TOPIC = "pult.meta.edas.request"
    private const val REPLY_TOPIC = "pult.meta.edas.reply"
    private const val EXPECTED_GUID = "550e8400-e29b-41d4-a716-446655440000"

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
            val partitions = consumer.partitionsFor(REPLY_TOPIC, Duration.ofSeconds(10))
                .map { TopicPartition(it.topic(), it.partition()) }

            check(partitions.isNotEmpty()) {
                "Не найдены партиции топика $REPLY_TOPIC"
            }

            consumer.assign(partitions)
            consumer.seekToEnd(partitions)

            partitions.forEach {
                consumer.position(it, Duration.ofSeconds(10))
            }

            KafkaProducer<String, String>(producerProperties).use { producer ->
                val metadata = producer.send(
                    ProducerRecord(REQUEST_TOPIC, "{}")
                ).get(15, TimeUnit.SECONDS)

                println("Запрос успешно отправлен")
                println("Topic: ${metadata.topic()}")
                println("Partition: ${metadata.partition()}")
                println("Offset: ${metadata.offset()}")
            }

            println("Ожидание ответа от СберМока...")

            val deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(30)

            while (System.nanoTime() < deadline) {
                val records = consumer.poll(Duration.ofSeconds(1))

                for (record in records) {
                    if (record.value().contains(EXPECTED_GUID)) {
                        println("Ответ успешно получен")
                        println("Topic: ${record.topic()}")
                        println("Partition: ${record.partition()}")
                        println("Offset: ${record.offset()}")
                        println("Payload: ${record.value()}")
                        return
                    }
                }
            }

            error("Ответ от СберМока не получен за 30 секунд")
        }
    }
}


```
