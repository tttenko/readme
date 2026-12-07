```java
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/internal/v1/meta")
@ConditionalOnProperty(
    prefix = "prm-auth",
    name = ["introspect-integration-enabled"],
    havingValue = "true"
)
class InternalMetaIntegrationController(
    private val metaControlObjectService: MetaControlObjectService,
    private val metaNsiService: MetaNsiService,
    private val metaAiAgentService: MetaAiAgentService
) {

    @IntrospectApiKey
    @PostMapping("/edas/control-objects")
    fun synchronizeControlObject(
        @RequestBody request: ObjectNode
    ) {
        metaControlObjectService.synchronize(request)
    }

    @IntrospectApiKey
    @PostMapping("/nsi/items")
    fun synchronizeNsiItem(
        @RequestBody request: ObjectNode
    ) {
        metaNsiService.synchronize(request)
    }

    @IntrospectApiKey
    @PostMapping("/ai-agents")
    fun synchronizeAiAgent(
        @RequestBody request: ObjectNode
    ) {
        metaAiAgentService.synchronize(request)
    }
}

import com.fasterxml.jackson.annotation.JsonIgnoreProperties
import com.fasterxml.jackson.annotation.JsonProperty
import java.time.OffsetDateTime
import java.util.UUID

@JsonIgnoreProperties(ignoreUnknown = true)
data class EdasControlObjectDto(

    val guid: UUID? = null,

    val code: String? = null,

    @JsonProperty("service_desk_id")
    val serviceDeskId: String? = null,

    @JsonProperty("short_name")
    val shortName: String? = null,

    @JsonProperty("full_name")
    val fullName: String? = null,

    val status: String? = null,

    @JsonProperty("date_last_change")
    val dateLastChange: OffsetDateTime? = null
)

import com.fasterxml.jackson.annotation.JsonIgnoreProperties
import com.fasterxml.jackson.annotation.JsonProperty
import java.time.OffsetDateTime
import java.util.UUID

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

import com.fasterxml.jackson.annotation.JsonIgnoreProperties
import com.fasterxml.jackson.annotation.JsonProperty
import com.fasterxml.jackson.databind.JsonNode
import java.time.OffsetDateTime
import java.util.UUID

@JsonIgnoreProperties(ignoreUnknown = true)
data class MetaAiAgentDto(

    val id: UUID? = null,

    val ci: String? = null,

    val crossgoal: String? = null,

    val name: String? = null,

    val description: String? = null,

    @JsonProperty("is_agent")
    val isAgent: Boolean? = null,

    val gigausage: String? = null,

    val maturity: JsonNode? = null,

    val status: String? = null,

    val criticality: String? = null,

    @JsonProperty("module_control_object_id")
    val moduleControlObjectId: UUID? = null,

    @JsonProperty("fp_control_object_id")
    val fpControlObjectId: UUID? = null,

    @JsonProperty("department_dit")
    val departmentDit: String? = null,

    @JsonProperty("owner_dit")
    val ownerDit: String? = null,

    @JsonProperty("process_absent")
    val processAbsent: Boolean? = null,

    val process: JsonNode? = null,

    val ekou: JsonNode? = null,

    @JsonProperty("date_last_change")
    val dateLastChange: OffsetDateTime? = null
)

import com.fasterxml.jackson.core.JsonProcessingException
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Component
import org.springframework.web.server.ResponseStatusException

@Component
class MetaPayloadMapper(
    private val objectMapper: ObjectMapper
) {

    fun <T> map(
        payload: ObjectNode,
        targetClass: Class<T>
    ): T {
        return try {
            objectMapper.treeToValue(payload, targetClass)
        } catch (exception: JsonProcessingException) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "Invalid META payload: ${targetClass.simpleName}",
                exception
            )
        }
    }
}

import com.fasterxml.jackson.databind.node.ObjectNode
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.web.server.ResponseStatusException

@Service
class MetaControlObjectService(
    private val metaPayloadMapper: MetaPayloadMapper
) {

    fun synchronize(payload: ObjectNode) {
        val controlObject = metaPayloadMapper.map(
            payload,
            EdasControlObjectDto::class.java
        )

        validate(controlObject)

        log.info(
            "EDAS control object received: guid={}, code={}, dateLastChange={}",
            controlObject.guid,
            controlObject.code,
            controlObject.dateLastChange
        )
    }

    private fun validate(controlObject: EdasControlObjectDto) {
        if (controlObject.guid == null) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "EDAS control object guid is required"
            )
        }

        if (controlObject.dateLastChange == null) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "EDAS control object date_last_change is required"
            )
        }
    }

    companion object {
        private val log = LoggerFactory.getLogger(
            MetaControlObjectService::class.java
        )
    }
}

import com.fasterxml.jackson.databind.node.ObjectNode
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.web.server.ResponseStatusException

@Service
class MetaNsiService(
    private val metaPayloadMapper: MetaPayloadMapper
) {

    fun synchronize(payload: ObjectNode) {
        val nsiItem = metaPayloadMapper.map(
            payload,
            MetaNsiItemDto::class.java
        )

        validate(nsiItem)

        log.info(
            "META NSI item received: directory={}, ckId={}, ckCode={}, ctModify={}",
            nsiItem.directory,
            nsiItem.ckId,
            nsiItem.ckCode,
            nsiItem.ctModify
        )
    }

    private fun validate(nsiItem: MetaNsiItemDto) {
        if (nsiItem.directory.isNullOrBlank()) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "META NSI directory is required"
            )
        }

        if (nsiItem.ckId == null) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "META NSI ck_id is required"
            )
        }
    }

    companion object {
        private val log = LoggerFactory.getLogger(
            MetaNsiService::class.java
        )
    }
}

import com.fasterxml.jackson.databind.node.ObjectNode
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.web.server.ResponseStatusException

@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper
) {

    fun synchronize(payload: ObjectNode) {
        val aiAgent = metaPayloadMapper.map(
            payload,
            MetaAiAgentDto::class.java
        )

        validate(aiAgent)

        log.info(
            "META AI agent received: id={}, ci={}, crossgoal={}, dateLastChange={}",
            aiAgent.id,
            aiAgent.ci,
            aiAgent.crossgoal,
            aiAgent.dateLastChange
        )
    }

    private fun validate(aiAgent: MetaAiAgentDto) {
        if (aiAgent.id == null) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "META AI agent id is required"
            )
        }

        if (aiAgent.dateLastChange == null) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "META AI agent date_last_change is required"
            )
        }
    }

    companion object {
        private val log = LoggerFactory.getLogger(
            MetaAiAgentService::class.java
        )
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
