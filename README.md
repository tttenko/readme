```java
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.http.HttpStatus
import org.springframework.http.MediaType
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.ResponseStatus
import org.springframework.web.bind.annotation.RestController
import ru.sber.prm.auth.aspect.IntrospectApiKey
import ru.sber.prm.service.meta.MetaIntegrationService

@RestController
@RequestMapping(
    value = ["/internal/v1/meta"],
    consumes = [MediaType.APPLICATION_JSON_VALUE]
)
@ConditionalOnProperty(
    prefix = "prm-auth",
    name = ["introspect-integration-enabled"],
    havingValue = "true"
)
class InternalMetaIntegrationController(
    private val metaIntegrationService: MetaIntegrationService
) {

    @IntrospectApiKey
    @PostMapping("/edas/control-objects")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    fun receiveEdasControlObject(@RequestBody request: ObjectNode) {
        metaIntegrationService.processEdasControlObject(request)
    }

    @IntrospectApiKey
    @PostMapping("/nsi/items")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    fun receiveMetaNsiItem(@RequestBody request: ObjectNode) {
        metaIntegrationService.processMetaNsiItem(request)
    }

    @IntrospectApiKey
    @PostMapping("/ai-agents")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    fun receiveMetaAiAgent(@RequestBody request: ObjectNode) {
        metaIntegrationService.processMetaAiAgent(request)
    }
}

import com.fasterxml.jackson.annotation.JsonProperty
import java.time.OffsetDateTime
import java.util.UUID

@JsonIgnoreProperties(ignoreUnknown = true)
data class EdasControlObjectDto(

    val guid: UUID? = null,

    val code: String? = null,

    @JsonProperty("short_name")
    val shortName: String? = null,

    @JsonProperty("full_name")
    val fullName: String? = null,

    @JsonProperty("date_last_change")
    val dateLastChange: OffsetDateTime? = null
)

@JsonIgnoreProperties(ignoreUnknown = true)
data class MetaNsiItemDto(

    val directory: String? = null,

    @JsonProperty("ck_id")
    val ckId: UUID? = null,

    @JsonProperty("ck_parent")
    val ckParent: UUID? = null,

    @JsonProperty("ck_code")
    val ckCode: String? = null,

    @JsonProperty("cv_name")
    val cvName: String? = null,

    @JsonProperty("cl_active")
    val clActive: Boolean? = null,

    @JsonProperty("cl_deleted")
    val clDeleted: Boolean? = null,

    @JsonProperty("ct_modify")
    val ctModify: OffsetDateTime? = null
)

@JsonIgnoreProperties(ignoreUnknown = true)
data class MetaAiAgentDto(

    val id: UUID? = null,

    val ci: String? = null,

    val crossgoal: String? = null,

    val name: String? = null,

    val gigausage: String? = null,

    val description: String? = null,

    val status: String? = null,

    @JsonProperty("is_agent")
    val isAgent: Boolean? = null,

    @JsonProperty("department_dit")
    val departmentDit: String? = null,

    @JsonProperty("owner_dit")
    val ownerDit: String? = null,

    @JsonProperty("module_control_object_id")
    val moduleControlObjectId: UUID? = null,

    @JsonProperty("fp_control_object_id")
    val fpControlObjectId: UUID? = null,

    val ekou: List<JsonNode?>? = null,

    @JsonProperty("date_last_change")
    val dateLastChange: OffsetDateTime? = null
)

import com.fasterxml.jackson.core.JsonProcessingException
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.web.server.ResponseStatusException
import ru.sber.prm.dto.meta.EdasControlObjectDto
import ru.sber.prm.dto.meta.MetaAiAgentDto
import ru.sber.prm.dto.meta.MetaNsiItemDto

@Service
class MetaIntegrationService(
    private val objectMapper: ObjectMapper
) {

    companion object {
        private val log = LoggerFactory.getLogger(MetaIntegrationService::class.java)
    }

    /**
     * Обрабатывает сведения об объекте контроля EDAS.
     */
    fun processEdasControlObject(payload: ObjectNode) {
        val request = deserialize(payload, EdasControlObjectDto::class.java)

        validate(request.guid != null, "EDAS message does not contain guid")
        validate(request.dateLastChange != null, "EDAS message does not contain date_last_change")

        log.info(
            "EDAS control object received: guid={}, code={}, dateLastChange={}",
            request.guid, request.code, request.dateLastChange
        )
    }

    /**
     * Обрабатывает сведения об элементе справочника META NSI.
     */
    fun processMetaNsiItem(payload: ObjectNode) {
        val request = deserialize(payload, MetaNsiItemDto::class.java)

        validate(!request.directory.isNullOrBlank(), "META NSI message does not contain directory")
        validate(request.ckId != null, "META NSI message does not contain ck_id")

        log.info(
            "META NSI item received: directory={}, ckId={}, ctModify={}",
            request.directory, request.ckId, request.ctModify
        )
    }

    /**
     * Обрабатывает сведения об AI-агенте или LLM-решении META.
     */
    fun processMetaAiAgent(payload: ObjectNode) {
        val request = deserialize(payload, MetaAiAgentDto::class.java)

        validate(request.id != null, "META AI Agent message does not contain id")
        validate(request.dateLastChange != null, "META AI Agent message does not contain date_last_change")

        log.info(
            "META AI agent received: id={}, crossgoal={}, ci={}, dateLastChange={}",
            request.id, request.crossgoal, request.ci, request.dateLastChange
        )
    }

    private fun <T> deserialize(payload: ObjectNode, type: Class<T>): T {
        return try {
            objectMapper.treeToValue(payload, type)
        } catch (exception: JsonProcessingException) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "Invalid META message",
                exception
            )
        }
    }

    private fun validate(condition: Boolean, message: String) {
        if (!condition) {
            throw ResponseStatusException(HttpStatus.BAD_REQUEST, message)
        }
    }
}

import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertNull
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.springframework.messaging.support.MessageBuilder

class MetaKafkaMessageProcessorTest {

    private val objectMapper = ObjectMapper()
    private val processor = MetaKafkaMessageProcessor(objectMapper)

    @Test
    fun `should successfully forward Kafka message`() {
        val payload = """
            {
                "code": "CI123",
                "additional_field": "additional_value"
            }
        """.trimIndent()

        val message = MessageBuilder
            .withPayload(payload.toByteArray())
            .build()

        var forwardedPayload: ObjectNode? = null

        processor.process(message) {
            forwardedPayload = it
        }

        assertEquals(objectMapper.readTree(payload), forwardedPayload)
    }

    @Test
    fun `should not forward non-object JSON`() {
        val message = MessageBuilder
            .withPayload("[]".toByteArray())
            .build()

        var forwardedPayload: ObjectNode? = null

        assertThrows<IllegalArgumentException> {
            processor.process(message) {
                forwardedPayload = it
            }
        }

        assertNull(forwardedPayload)
    }

    @Test
    fun `should propagate sending exception`() {
        val message = MessageBuilder
            .withPayload("""{"code":"CI123"}""".toByteArray())
            .build()

        val exception = assertThrows<IllegalStateException> {
            processor.process(message) {
                throw IllegalStateException("AI Backend unavailable")
            }
        }

        assertEquals("AI Backend unavailable", exception.message)
    }
}

```
