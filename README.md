```java
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.cloud.openfeign.FeignClient
import org.springframework.http.MediaType
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody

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

class PrmAiBackendFeignClientConfiguration {

    @Bean
    fun authorizationRequestInterceptor(
        prmAuthAccessTokenService: PrmAuthAccessTokenService
    ): RequestInterceptor {
        return AuthorizationRequestInterceptor(prmAuthAccessTokenService)
    }
}

import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import org.springframework.messaging.Message
import ru.sber.prm.sdex.client.meta.feign.PrmAiBackendFeignClient
import ru.sber.prm.sdex.service.meta.MetaKafkaMessageProcessor
import java.util.function.Consumer

@Configuration
class MetaKafkaConsumerConfiguration(
    private val metaKafkaMessageProcessor: MetaKafkaMessageProcessor,
    private val prmAiBackendFeignClient: PrmAiBackendFeignClient
) {

    @Bean
    fun edasControlObjectConsumer(): Consumer<Message<ByteArray>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                prmAiBackendFeignClient::receiveEdasControlObject
            )
        }

    @Bean
    fun metaNsiItemConsumer(): Consumer<Message<ByteArray>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                prmAiBackendFeignClient::receiveMetaNsiItem
            )
        }

    @Bean
    fun metaAiAgentConsumer(): Consumer<Message<ByteArray>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                prmAiBackendFeignClient::receiveMetaAiAgent
            )
        }
}

@Component
class MetaKafkaMessageProcessor(
    private val objectMapper: ObjectMapper
) {

    companion object {
        private val log = LoggerFactory.getLogger(MetaKafkaMessageProcessor::class.java)
    }

    /**
     * Обрабатывает входящее Kafka-сообщение
     * и передаёт его в сервис AI Backend.
     *
     * @param message входящее Kafka-сообщение
     * @param sender функция отправки сообщения в AI Backend
     */
    fun process(
        message: Message<ByteArray>,
        sender: (ObjectNode) -> Unit
    ) {
        val topic = message.headers[KafkaHeaders.RECEIVED_TOPIC]
        val partition = message.headers[KafkaHeaders.RECEIVED_PARTITION]
        val offset = message.headers[KafkaHeaders.OFFSET]

        log.info(
            "Received META Kafka message: topic={}, partition={}, offset={}",
            topic, partition, offset
        )

        val payload = objectMapper.reader()
            .with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)
            .readTree(message.payload)

        require(payload is ObjectNode) {
            "META Kafka message payload must be a JSON object"
        }

        sender(payload)

        log.info(
            "META Kafka message successfully forwarded: topic={}, partition={}, offset={}",
            topic, partition, offset
        )
    }
}



```
