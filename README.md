```java
import com.fasterxml.jackson.annotation.JsonIgnoreProperties
import com.fasterxml.jackson.annotation.JsonProperty
import com.fasterxml.jackson.databind.JsonNode
import com.fasterxml.jackson.databind.PropertyNamingStrategies
import com.fasterxml.jackson.databind.annotation.JsonNaming
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Входящее сообщение из реестра ИИ-агентов META.
 *
 * Содержит полное актуальное состояние ИИ-агента.
 * Отсутствующие атрибуты интерпретируются как null.
 */
@JsonIgnoreProperties(ignoreUnknown = true)
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy::class)
data class MetaAiAgentDto(

    val id: UUID? = null,

    val ci: String? = null,

    val crossgoal: String? = null,

    val name: String? = null,

    val description: String? = null,

    val status: String? = null,

    val blockOwner: String? = null,

    val departmentOwner: String? = null,

    val owner: String? = null,

    val departmentDit: String? = null,

    val ownerDit: String? = null,

    @JsonProperty("is_agent")
    val isAgent: Boolean? = null,

    val maturity: JsonNode? = null,

    val criticality: String? = null,

    val designer: JsonNode? = null,

    val processAbsent: Boolean? = null,

    val process: JsonNode? = null,

    val gigausage: String? = null,

    val certificateGigaNumber: String? = null,

    val certificateGigaPeriod: OffsetDateTime? = null,

    val moduleControlObjectId: UUID? = null,

    val fpControlObjectId: UUID? = null,

    val cafoLinkId: UUID? = null,

    val g1LlmUsage: Boolean? = null,

    val g2ExternalSources: Boolean? = null,

    val g3ToolsSelect: Boolean? = null,

    val g4AgentCycle: Boolean? = null,

    val g5Reproducibility: Boolean? = null,

    @JsonProperty("is_use_assistant")
    val isUseAssistant: Boolean? = null,

    val validation: Boolean? = null,

    val riskAssessment: Boolean? = null,

    val linkTestBaskets: String? = null,

    val linkTrainingBaskets: String? = null,

    val linkValidationBaskets: String? = null,

    val executionAef: Boolean? = null,

    val ekou: JsonNode? = null,

    val degreeSignificance: String? = null,

    val dateLastChange: OffsetDateTime? = null
)

import com.fasterxml.jackson.annotation.JsonAlias
import com.fasterxml.jackson.annotation.JsonIgnoreProperties
import com.fasterxml.jackson.annotation.JsonProperty
import com.fasterxml.jackson.databind.PropertyNamingStrategies
import com.fasterxml.jackson.databind.annotation.JsonNaming
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Входящее сообщение об объекте управления EDAS.
 *
 * Содержит полное актуальное состояние объекта управления.
 * Используется для сохранения snapshot и последующего
 * сопоставления ИИ-агентов META с КЭ инициатив.
 */
@JsonIgnoreProperties(ignoreUnknown = true)
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy::class)
data class EdasControlObjectDto(

    val guid: UUID? = null,

    val kafkaId: Long? = null,

    val timestampColumn: Long? = null,

    val code: String? = null,

    val shortName: String? = null,

    val fullName: String? = null,

    val nickname: String? = null,

    val shortDescription: String? = null,

    val cloudReady: String? = null,

    val platformReady: String? = null,

    val releasedInOperationDate: OffsetDateTime? = null,

    val serviceDeskId: String? = null,

    val status: String? = null,

    val centralizationLevel: String? = null,

    val systemCriticality: String? = null,

    val criticalityDate: OffsetDateTime? = null,

    val criticalityLink: String? = null,

    val criticalityRemovalBasis: String? = null,

    val targetStatus: String? = null,

    val parentId: UUID? = null,

    val systemType: String? = null,

    val receivedDataConfidentialLevel: String? = null,

    val receivedDataIntegrityLevel: String? = null,

    val dateDecommissioning: OffsetDateTime? = null,

    val dateLastChange: OffsetDateTime? = null,

    val authorLastChange: String? = null,

    val location: String? = null,

    val departmentOwner: String? = null,

    val departmentOwnerName: String? = null,

    val departmentOwnerCode: String? = null,

    val blockOwner: String? = null,

    val blockOwnerName: String? = null,

    val tribeOwner: String? = null,

    val tribeOwnerName: String? = null,

    val idApp: String? = null,

    val dateCreate: OffsetDateTime? = null,

    val authorCreate: String? = null,

    val datePlannedDecommissioning: OffsetDateTime? = null,

    val releasedInPilotOperationDate: OffsetDateTime? = null,

    val releasedInProductionOperationDate: OffsetDateTime? = null,

    val releasedInArchiveOperationDate: OffsetDateTime? = null,

    val itService: Boolean? = null,

    @JsonProperty("is_out")
    val isOut: Boolean? = null,

    val transformationStrategy: String? = null,

    val targetStatusNew: String? = null,

    val technologicalStatus: String? = null,

    @JsonProperty("special_purpose")
    @JsonAlias("special_purposes")
    val specialPurposes: String? = null,

    val numberArchMeeting: String? = null,

    val dateArchMeeting: OffsetDateTime? = null,

    val plannedCategoryKii: String? = null,

    val datePlannedCategoryKii: String? = null,

    val factCategoryKii: String? = null,

    val dateFactCategoryKii: OffsetDateTime? = null,

    val forbiddenArchStatus: Boolean? = null,

    val forbiddenUpdate: Boolean? = null,

    val forbiddenUpdateDate: OffsetDateTime? = null,

    val capabilityGuid: String? = null,

    val tag: String? = null,

    val dictionaryPlatformGuid: String? = null,

    val ecosystemGuid: String? = null,

    val planningDateCompleteMigrationL2p: OffsetDateTime? = null,

    val dateCompleteMigrationL2p: OffsetDateTime? = null,

    val functionalTransformation: String? = null,

    val targetReadinessSolutionGuid: String? = null,

    val developmentRestrictions: String? = null,

    val integrationComponent: Boolean? = null,

    val ckClassificationIds: String? = null,

    val ckOptionalClassificationIds: String? = null,

    val responsible: String? = null,

    val containsCriticalData: Boolean? = null,

    val needApprovalSecurityExpert: Boolean? = null,

    val notNeedApprovalSecurityExpertReason: String? = null,

    val aiTechnologies: Boolean? = null,

    @JsonProperty("is_reusable")
    val isReusable: Boolean? = null,

    val outsideSbergile: Boolean? = null,

    val releaseNameTrial: String? = null,

    val releaseUrlTrial: String? = null,

    val releaseNameProduction: String? = null,

    val releaseUrlProduction: String? = null,

    val creationWay: String? = null,

    val updateMethod: String? = null,

    val creationInitiator: String? = null,

    val authorCreator: String? = null
)

import com.fasterxml.jackson.annotation.JsonIgnoreProperties
import com.fasterxml.jackson.databind.PropertyNamingStrategies
import com.fasterxml.jackson.databind.annotation.JsonNaming
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Входящее сообщение со значением справочника META НСИ.
 *
 * Идентификатор элемента определяется связкой directory + ckId.
 * Версия элемента определяется по ctModify при наличии.
 */
@JsonIgnoreProperties(ignoreUnknown = true)
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy::class)
data class MetaNsiItemDto(

    val directory: String? = null,

    val ckId: UUID? = null,

    val ckParent: UUID? = null,

    val ckCode: String? = null,

    val cvName: String? = null,

    val leaf: Boolean? = null,

    val cvDescription: String? = null,

    val cvOwner: String? = null,

    val clActive: Boolean? = null,

    val clDeleted: Boolean? = null,

    val ctCreate: OffsetDateTime? = null,

    val ctModify: OffsetDateTime? = null,

    val ckUser: String? = null
)

import com.fasterxml.jackson.core.JsonProcessingException
import com.fasterxml.jackson.databind.JsonNode
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.ObjectNode
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Component
import org.springframework.web.server.ResponseStatusException
import java.time.OffsetDateTime

/**
 * Выполняет преобразование входящих сообщений META, EDAS и НСИ
 * в DTO и сущности актуального состояния.
 *
 * Для META и EDAS сохраняет полный исходный JSON.
 * При формировании сущностей использует стратегию full replacement:
 * отсутствующие в сообщении поля записываются как null.
 */
@Component
class MetaPayloadMapper(
    private val objectMapper: ObjectMapper
) {

    private val log = LoggerFactory.getLogger(javaClass)

    /**
     * Преобразует исходный JSON ИИ-агента в DTO.
     */
    fun mapAiAgent(payload: ObjectNode): MetaAiAgentDto =
        map(payload, MetaAiAgentDto::class.java)

    /**
     * Преобразует исходный JSON объекта управления EDAS в DTO.
     */
    fun mapControlObject(payload: ObjectNode): EdasControlObjectDto =
        map(payload, EdasControlObjectDto::class.java)

    /**
     * Преобразует исходный JSON элемента НСИ в DTO.
     */
    fun mapNsiItem(payload: ObjectNode): MetaNsiItemDto =
        map(payload, MetaNsiItemDto::class.java)

    /**
     * Формирует полное актуальное состояние ИИ-агента META.
     *
     * Обязательные поля должны быть предварительно проверены сервисом.
     */
    fun toAiAgentState(
        dto: MetaAiAgentDto,
        payload: ObjectNode,
        sourceChangedAt: OffsetDateTime,
        receivedAt: OffsetDateTime
    ): MetaAiAgentStateEntity =
        MetaAiAgentStateEntity(
            metaAgentGuid = requireNotNull(dto.id),
            sourceChangedAt = sourceChangedAt,
            receivedAt = receivedAt,
            rawPayload = payload.deepCopy(),
            ci = dto.ci,
            name = dto.name,
            description = dto.description,
            status = dto.status,
            blockOwner = dto.blockOwner,
            departmentOwner = dto.departmentOwner,
            owner = dto.owner,
            departmentDit = dto.departmentDit,
            ownerDit = dto.ownerDit,
            isAgent = dto.isAgent,
            maturity = mapMaturity(dto.maturity),
            criticality = dto.criticality,
            designer = dto.designer.asNullableJson(),
            processAbsent = dto.processAbsent,
            process = dto.process.asNullableJson(),
            crossgoal = dto.crossgoal,
            gigausage = dto.gigausage,
            certificateGigaNumber = dto.certificateGigaNumber,
            moduleControlObjectId = dto.moduleControlObjectId,
            fpControlObjectId = dto.fpControlObjectId,
            cafoLinkId = dto.cafoLinkId,
            g1LlmUsage = dto.g1LlmUsage,
            g2ExternalSources = dto.g2ExternalSources,
            g3ToolsSelect = dto.g3ToolsSelect,
            g4AgentCycle = dto.g4AgentCycle,
            g5Reproducibility = dto.g5Reproducibility,
            isUseAssistant = dto.isUseAssistant,
            validation = dto.validation,
            riskAssessment = dto.riskAssessment,
            linkTestBaskets = dto.linkTestBaskets,
            linkTrainingBaskets = dto.linkTrainingBaskets,
            linkValidationBaskets = dto.linkValidationBaskets,
            executionAef = dto.executionAef,
            ekou = dto.ekou.asNullableJson(),
            certificateGigaPeriod = dto.certificateGigaPeriod,
            degreeSignificance = dto.degreeSignificance
        )

    /**
     * Формирует полное актуальное состояние объекта управления EDAS.
     *
     * Сохраняет все предусмотренные моделью данных атрибуты,
     * включая полный исходный JSON сообщения.
     */
    fun toControlObjectState(
        dto: EdasControlObjectDto,
        payload: ObjectNode,
        dateLastChange: OffsetDateTime,
        receivedAt: OffsetDateTime
    ): MetaControlObjectStateEntity =
        MetaControlObjectStateEntity(
            guid = requireNotNull(dto.guid),
            dateLastChange = dateLastChange,
            receivedAt = receivedAt,
            rawPayload = payload.deepCopy(),
            kafkaId = dto.kafkaId,
            timestampColumn = dto.timestampColumn,
            code = dto.code,
            shortName = dto.shortName,
            fullName = dto.fullName,
            nickname = dto.nickname,
            shortDescription = dto.shortDescription,
            cloudReady = dto.cloudReady,
            platformReady = dto.platformReady,
            releasedInOperationDate = dto.releasedInOperationDate,
            serviceDeskId = dto.serviceDeskId,
            status = dto.status,
            centralizationLevel = dto.centralizationLevel,
            systemCriticality = dto.systemCriticality,
            criticalityDate = dto.criticalityDate,
            criticalityLink = dto.criticalityLink,
            criticalityRemovalBasis = dto.criticalityRemovalBasis,
            targetStatus = dto.targetStatus,
            parentId = dto.parentId,
            systemType = dto.systemType,
            receivedDataConfidentialLevel = dto.receivedDataConfidentialLevel,
            receivedDataIntegrityLevel = dto.receivedDataIntegrityLevel,
            dateDecommissioning = dto.dateDecommissioning,
            authorLastChange = dto.authorLastChange,
            location = dto.location,
            departmentOwner = dto.departmentOwner,
            departmentOwnerName = dto.departmentOwnerName,
            departmentOwnerCode = dto.departmentOwnerCode,
            blockOwner = dto.blockOwner,
            blockOwnerName = dto.blockOwnerName,
            tribeOwner = dto.tribeOwner,
            tribeOwnerName = dto.tribeOwnerName,
            idApp = dto.idApp,
            dateCreate = dto.dateCreate,
            authorCreate = dto.authorCreate,
            datePlannedDecommissioning = dto.datePlannedDecommissioning,
            releasedInPilotOperationDate = dto.releasedInPilotOperationDate,
            releasedInProductionOperationDate = dto.releasedInProductionOperationDate,
            releasedInArchiveOperationDate = dto.releasedInArchiveOperationDate,
            itService = dto.itService,
            isOut = dto.isOut,
            transformationStrategy = dto.transformationStrategy,
            targetStatusNew = dto.targetStatusNew,
            technologicalStatus = dto.technologicalStatus,
            specialPurposes = dto.specialPurposes,
            numberArchMeeting = dto.numberArchMeeting,
            dateArchMeeting = dto.dateArchMeeting,
            plannedCategoryKii = dto.plannedCategoryKii,
            datePlannedCategoryKii = dto.datePlannedCategoryKii,
            factCategoryKii = dto.factCategoryKii,
            dateFactCategoryKii = dto.dateFactCategoryKii,
            forbiddenArchStatus = dto.forbiddenArchStatus,
            forbiddenUpdate = dto.forbiddenUpdate,
            forbiddenUpdateDate = dto.forbiddenUpdateDate,
            capabilityGuid = dto.capabilityGuid,
            tag = dto.tag,
            dictionaryPlatformGuid = dto.dictionaryPlatformGuid,
            ecosystemGuid = dto.ecosystemGuid,
            planningDateCompleteMigrationL2p = dto.planningDateCompleteMigrationL2p,
            dateCompleteMigrationL2p = dto.dateCompleteMigrationL2p,
            functionalTransformation = dto.functionalTransformation,
            targetReadinessSolutionGuid = dto.targetReadinessSolutionGuid,
            developmentRestrictions = dto.developmentRestrictions,
            integrationComponent = dto.integrationComponent,
            ckClassificationIds = dto.ckClassificationIds,
            ckOptionalClassificationIds = dto.ckOptionalClassificationIds,
            responsible = dto.responsible,
            containsCriticalData = dto.containsCriticalData,
            needApprovalSecurityExpert = dto.needApprovalSecurityExpert,
            notNeedApprovalSecurityExpertReason = dto.notNeedApprovalSecurityExpertReason,
            aiTechnologies = dto.aiTechnologies,
            isReusable = dto.isReusable,
            outsideSbergile = dto.outsideSbergile,
            releaseNameTrial = dto.releaseNameTrial,
            releaseUrlTrial = dto.releaseUrlTrial,
            releaseNameProduction = dto.releaseNameProduction,
            releaseUrlProduction = dto.releaseUrlProduction,
            creationWay = dto.creationWay,
            updateMethod = dto.updateMethod,
            creationInitiator = dto.creationInitiator,
            authorCreator = dto.authorCreator
        )

    /**
     * Формирует актуальное значение справочника META НСИ.
     *
     * В качестве идентификатора используется directory + ckId.
     * Удалённое значение сохраняется как неактивное.
     */
    fun toNsiValue(
        dto: MetaNsiItemDto,
        id: MetaNsiValueId,
        sourceChangedAt: OffsetDateTime?,
        updatedAt: OffsetDateTime
    ): MetaNsiValueEntity =
        MetaNsiValueEntity(
            id = id,
            name = dto.cvName,
            sourceChangedAt = sourceChangedAt,
            isActive = dto.clActive == true && dto.clDeleted != true,
            updatedAt = updatedAt
        )

    /**
     * Преобразует maturity в целочисленное значение.
     *
     * Контракт META допускает число и строку.
     * Некорректное значение не препятствует сохранению остальных
     * атрибутов и остаётся доступным в rawPayload.
     */
    private fun mapMaturity(value: JsonNode?): Int? {
        if (value == null || value.isNull) {
            return null
        }

        val maturity = when {
            value.isIntegralNumber && value.canConvertToInt() -> value.intValue()
            value.isTextual -> value.textValue().trim().toIntOrNull()
            else -> null
        }

        if (maturity == null) {
            log.warn("Unsupported META AI agent maturity value")
        }

        return maturity
    }

    /**
     * Преобразует JSON null в Kotlin null для корректного
     * сохранения отсутствующих значений в PostgreSQL.
     */
    private fun JsonNode?.asNullableJson(): JsonNode? =
        this?.takeUnless { it.isNull }

    /**
 * Преобразует исходный JSON сообщения в соответствующий DTO.
 *
 * При некорректном формате входящих данных формирует
 * контролируемую ошибку HTTP 400.
 *
 * @param payload исходный JSON сообщения
 * @param type класс целевого DTO
 */
private fun <T> map(payload: ObjectNode, type: Class<T>): T {
    return try {
        objectMapper.treeToValue(payload, type)
    } catch (exception: JsonProcessingException) {
        val operationDetails = "Десериализация входящего сообщения META"

        val errorMessage = MessageFormat.format(
            messageProvider[META_INVALID_PAYLOAD],
            type.simpleName
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_INVALID_PAYLOAD,
            message = errorMessage,
            operationDetails = operationDetails
        ).apply {
            initCause(exception)
        }
    }
}

import org.slf4j.LoggerFactory
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.time.temporal.ChronoUnit

/**
 * Единые правила определения актуальности входящих состояний
 * META, EDAS и НСИ.
 *
 * Обеспечивает идемпотентность обработки повторных сообщений
 * и предотвращает перезапись актуальных данных старыми версиями.
 */
object MetaSnapshotVersionPolicy {

    private val log = LoggerFactory.getLogger(javaClass)

    /**
     * Приводит версию объекта к UTC и точности PostgreSQL.
     *
     * PostgreSQL хранит timestamp с точностью до микросекунд.
     * Нормализация позволяет корректно сравнивать повторно
     * полученные даты с сохранёнными в БД.
     */
    fun normalize(version: OffsetDateTime): OffsetDateTime =
        version.withOffsetSameInstant(ZoneOffset.UTC)
            .truncatedTo(ChronoUnit.MICROS)

    /**
     * Определяет необходимость обновления существующего состояния.
     *
     * @param objectType тип обрабатываемого объекта
     * @param objectId идентификатор объекта
     * @param incomingVersion версия входящего сообщения
     * @param storedVersion версия сохранённого состояния
     * @param sameContent признак совпадения содержимого
     * @return true, если входящее состояние необходимо сохранить
     */
    fun shouldUpdate(
        objectType: String,
        objectId: Any,
        incomingVersion: OffsetDateTime?,
        storedVersion: OffsetDateTime?,
        sameContent: Boolean
    ): Boolean {

        if (incomingVersion == null) {
            if (storedVersion != null || !sameContent) {
                log.warn(
                    "META message without version ignored: type={}, id={}, storedVersion={}",
                    objectType, objectId, storedVersion
                )
            }

            return false
        }

        if (storedVersion == null || incomingVersion.isAfter(storedVersion)) {
            return true
        }

        if (incomingVersion.isBefore(storedVersion)) {
            log.debug(
                "Outdated META message ignored: type={}, id={}, incomingVersion={}, storedVersion={}",
                objectType, objectId, incomingVersion, storedVersion
            )

            return false
        }

        if (sameContent) {
            log.debug(
                "Duplicate META message ignored: type={}, id={}, version={}",
                objectType, objectId, incomingVersion
            )
        } else {
            log.warn(
                "META version conflict: same version with different payload, type={}, id={}, version={}",
                objectType, objectId, incomingVersion
            )
        }

        return false
    }
}

import jakarta.persistence.EntityManager
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional

/**
 * Обеспечивает последовательную обработку сообщений,
 * относящихся к одному объекту META, EDAS или НСИ.
 *
 * Использует транзакционные advisory-блокировки PostgreSQL,
 * работающие между всеми экземплярами приложения.
 *
 * Блокировка автоматически освобождается при commit или rollback.
 */
@Service
class MetaSnapshotLockService(
    private val entityManager: EntityManager
) {

    /**
     * Блокирует обработку конкретного объекта до завершения транзакции.
     *
     * Должен вызываться перед чтением существующего состояния из БД.
     *
     * @param namespace пространство блокировки, например имя таблицы
     * @param objectKey уникальный идентификатор объекта
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun lock(namespace: String, objectKey: String) {
        entityManager.createNativeQuery(
            "SELECT 1 FROM pg_advisory_xact_lock(:namespace, :objectKey)"
        )
            .setParameter("namespace", namespace.hashCode())
            .setParameter("objectKey", objectKey.hashCode())
            .singleResult
    }
}

import com.fasterxml.jackson.databind.node.ObjectNode
import org.slf4j.LoggerFactory
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import org.springframework.web.server.ResponseStatusException
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Обрабатывает актуальные состояния ИИ-агентов,
 * полученные из реестра META.
 *
 * Выполняет валидацию, контроль версии и идемпотентное
 * сохранение данных в meta_ai_agent_state.
 */
@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService
) {

    private val log = LoggerFactory.getLogger(javaClass)

    /**
     * Сохраняет актуальное состояние ИИ-агента META.
     *
     * При отсутствии объекта создаёт новую запись.
     * При поступлении более новой версии заменяет полное состояние.
     * Повторные и устаревшие сообщения игнорирует.
     *
     * Все операции выполняются в одной транзакции.
     *
     * @param payload полный исходный JSON ИИ-агента
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val aiAgent = metaPayloadMapper.mapAiAgent(payload)

        validate(aiAgent)

        val metaAgentGuid = requireNotNull(aiAgent.id)

        val sourceChangedAt = MetaSnapshotVersionPolicy.normalize(
            requireNotNull(aiAgent.dateLastChange)
        )

        metaSnapshotLockService.lock(
            namespace = "meta_ai_agent_state",
            objectKey = metaAgentGuid.toString()
        )

        val existingState = metaAiAgentStateRepository
            .findById(metaAgentGuid)
            .orElse(null)

        if (existingState != null && !MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "AI_AGENT",
                objectId = metaAgentGuid,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = existingState.rawPayload == payload
            )
        ) {
            return
        }

        val state = metaPayloadMapper.toAiAgentState(
            dto = aiAgent,
            payload = payload,
            sourceChangedAt = sourceChangedAt,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaAiAgentStateRepository.saveAndFlush(state)

        log.info(
            "META AI agent state saved: id={}, crossgoal={}, version={}, operation={}",
            metaAgentGuid,
            state.crossgoal,
            sourceChangedAt,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Проверяет обязательные поля сообщения ИИ-агента.
     *
     * CROSSGOAL и остальные прикладные атрибуты могут отсутствовать:
     * это не препятствует сохранению snapshot.
     */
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
}

const val META_REQUIRED_FIELD = "meta.required.field"
const val META_INVALID_PAYLOAD = "meta.invalid.payload"

meta.required.field=В сообщении источника {0} отсутствует обязательное поле {1}
meta.invalid.payload=Некорректный формат входящего сообщения {0}

/**
 * Обрабатывает актуальные состояния ИИ-агентов,
 * полученные из реестра META.
 *
 * Выполняет валидацию обязательных атрибутов,
 * контроль версий и идемпотентное сохранение данных.
 */
@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /**
     * Сохраняет актуальное состояние ИИ-агента META.
     *
     * При отсутствии объекта создаёт новую запись.
     * При поступлении более новой версии заменяет полное состояние.
     * Повторные и устаревшие сообщения игнорирует.
     *
     * @param payload полный исходный JSON ИИ-агента
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val aiAgent = metaPayloadMapper.mapAiAgent(payload)

        validate(aiAgent)

        val metaAgentGuid = requireNotNull(aiAgent.id)

        val sourceChangedAt = MetaSnapshotVersionPolicy.normalize(
            requireNotNull(aiAgent.dateLastChange)
        )

        metaSnapshotLockService.lock(
            namespace = "meta_ai_agent_state",
            objectKey = metaAgentGuid.toString()
        )

        val existingState = metaAiAgentStateRepository
            .findById(metaAgentGuid)
            .orElse(null)

        if (existingState != null && !MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "AI_AGENT",
                objectId = metaAgentGuid,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = existingState.rawPayload == payload
            )
        ) {
            return
        }

        val state = metaPayloadMapper.toAiAgentState(
            dto = aiAgent,
            payload = payload,
            sourceChangedAt = sourceChangedAt,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaAiAgentStateRepository.saveAndFlush(state)

        log.info(
            "META AI agent state saved: id={}, crossgoal={}, version={}, operation={}",
            metaAgentGuid,
            state.crossgoal,
            sourceChangedAt,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Проверяет обязательные атрибуты сообщения ИИ-агента.
     *
     * Отсутствие CROSSGOAL и остальных прикладных атрибутов
     * не препятствует сохранению актуального состояния.
     */
    private fun validate(aiAgent: MetaAiAgentDto) {
        val missingField = when {
            aiAgent.id == null -> "id"
            aiAgent.dateLastChange == null -> "date_last_change"
            else -> return
        }

        val operationDetails = "Валидация сообщения ИИ-агента META"

        val errorMessage = MessageFormat.format(
            messageProvider[META_REQUIRED_FIELD],
            "META AI Agent",
            missingField
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails
        )
    }
}

/**
 * Обрабатывает актуальные состояния объектов управления EDAS.
 *
 * Выполняет валидацию обязательных атрибутов,
 * контроль версий и идемпотентное сохранение данных.
 */
@Service
class MetaControlObjectService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /**
     * Сохраняет актуальное состояние объекта управления EDAS.
     *
     * Объект управления сохраняется независимо от наличия
     * связанных с ним ИИ-агентов.
     *
     * Повторные и устаревшие сообщения игнорируются.
     *
     * @param payload полный исходный JSON объекта управления
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val controlObject = metaPayloadMapper.mapControlObject(payload)

        validate(controlObject)

        val guid = requireNotNull(controlObject.guid)

        val dateLastChange = MetaSnapshotVersionPolicy.normalize(
            requireNotNull(controlObject.dateLastChange)
        )

        metaSnapshotLockService.lock(
            namespace = "meta_control_object_state",
            objectKey = guid.toString()
        )

        val existingState = metaControlObjectStateRepository
            .findById(guid)
            .orElse(null)

        if (existingState != null && !MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "EDAS_CONTROL_OBJECT",
                objectId = guid,
                incomingVersion = dateLastChange,
                storedVersion = existingState.dateLastChange,
                sameContent = existingState.rawPayload == payload
            )
        ) {
            return
        }

        val state = metaPayloadMapper.toControlObjectState(
            dto = controlObject,
            payload = payload,
            dateLastChange = dateLastChange,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaControlObjectStateRepository.saveAndFlush(state)

        log.info(
            "EDAS control object state saved: guid={}, serviceDeskId={}, version={}, operation={}",
            guid,
            state.serviceDeskId,
            dateLastChange,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Проверяет обязательные атрибуты объекта управления EDAS.
     *
     * Отсутствие serviceDeskId не является ошибкой:
     * объект управления должен сохраняться даже без КЭ.
     */
    private fun validate(controlObject: EdasControlObjectDto) {
        val missingField = when {
            controlObject.guid == null -> "guid"
            controlObject.dateLastChange == null -> "date_last_change"
            else -> return
        }

        val operationDetails = "Валидация сообщения объекта управления EDAS"

        val errorMessage = MessageFormat.format(
            messageProvider[META_REQUIRED_FIELD],
            "EDAS",
            missingField
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails
        )
    }
}

/**
 * Обрабатывает значения справочников META НСИ.
 *
 * Сохраняет только справочники, необходимые для отображения
 * детальной карточки ИИ-агента или LLM-решения.
 *
 * Обеспечивает контроль версий и идемпотентность обработки.
 */
@Service
class MetaNsiService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaNsiValueRepository: MetaNsiValueRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    companion object {

        private val SUPPORTED_DIRECTORIES = setOf(
            "ai_agent_status",
            "as_criticality_type",
            "as_status_type"
        )
    }

    /**
     * Сохраняет актуальное значение справочника META НСИ.
     *
     * Сообщения неиспользуемых справочников игнорируются.
     * Идентификатор элемента определяется по directory и ckId.
     * Удалённые элементы сохраняются как неактивные.
     *
     * @param payload исходный JSON элемента справочника
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val directory = getDirectory(payload)

        if (directory !in SUPPORTED_DIRECTORIES) {
            log.debug(
                "Unsupported META NSI directory ignored: directory={}",
                directory
            )

            return
        }

        val nsiItem = metaPayloadMapper.mapNsiItem(payload)

        validate(nsiItem)

        val ckId = requireNotNull(nsiItem.ckId)

        val id = MetaNsiValueId(
            directory = directory,
            value = ckId.toString()
        )

        val sourceChangedAt = nsiItem.ctModify?.let {
            MetaSnapshotVersionPolicy.normalize(it)
        }

        metaSnapshotLockService.lock(
            namespace = "meta_nsi_value",
            objectKey = "$directory:$ckId"
        )

        val existingState = metaNsiValueRepository
            .findById(id)
            .orElse(null)

        val state = metaPayloadMapper.toNsiValue(
            dto = nsiItem,
            id = id,
            sourceChangedAt = sourceChangedAt,
            updatedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        if (existingState != null && !MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "NSI",
                objectId = id,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = existingState.name == state.name &&
                        existingState.isActive == state.isActive
            )
        ) {
            return
        }

        metaNsiValueRepository.saveAndFlush(state)

        log.info(
            "META NSI value saved: directory={}, ckId={}, version={}, isActive={}, operation={}",
            directory,
            ckId,
            sourceChangedAt,
            state.isActive,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Получает техническое имя справочника из исходного JSON.
     *
     * Фильтрация справочников выполняется до полной десериализации,
     * поскольку неиспользуемые справочники могут содержать
     * отличающийся набор атрибутов.
     */
    private fun getDirectory(payload: ObjectNode): String {
        return payload.get("directory")
            ?.takeIf { it.isTextual }
            ?.textValue()
            ?.takeIf { it.isNotBlank() }
            ?: throwRequiredFieldException("directory")
    }

    /**
     * Проверяет обязательные атрибуты значения справочника.
     *
     * Дата изменения может отсутствовать согласно контракту.
     */
    private fun validate(nsiItem: MetaNsiItemDto) {
        if (nsiItem.ckId == null) {
            throwRequiredFieldException("ck_id")
        }
    }

    /**
     * Формирует и логирует ошибку отсутствия обязательного
     * атрибута сообщения META НСИ.
     */
    private fun throwRequiredFieldException(field: String): Nothing {
        val operationDetails = "Валидация сообщения META НСИ"

        val errorMessage = MessageFormat.format(
            messageProvider[META_REQUIRED_FIELD],
            "META НСИ",
            field
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails
        )
    }
}

```
