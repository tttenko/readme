```java

1. MetaAiObjectsResponse.kt — новый класс
Корневой объект ответа, содержащий список связанных объектов и доступные статусы для фильтрации.
package ru.sber.prm.dto.metaaiobjects

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema

@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Действующие связи инициативы и справочник статусов ИИ-агента")
data class MetaAiObjectsResponse(

    @field:Schema(description = "Все активные строки без фильтра по статусу", requiredMode = Schema.RequiredMode.REQUIRED)
    val objects: List<MetaAiObjectResponse>,

    @field:Schema(description = "Все активные значения ai_agent_status", requiredMode = Schema.RequiredMode.REQUIRED)
    val statusOptions: List<MetaDirectoryValue>
)

2. MetaAiObjectResponse.kt — заменить
Добавлены hasControlObject и readOnly. Убрано поле controlObject, поскольку полная информация об ОУ возвращается в детальной карточке.
package ru.sber.prm.dto.metaaiobjects

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import java.time.Instant
import java.util.UUID

/**
 * Данные связанного AI-объекта инициативы для отображения в списке.
 */
@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Данные связанного AI-агента или LLM-решения")
data class MetaAiObjectResponse(

    @field:Schema(description = "ID записи связанного AI-объекта", example = "512")
    val id: Long,

    @field:Schema(description = "КЭ связанного объекта", example = "CI12345678", nullable = true)
    val ci: String?,

    @field:Schema(description = "Имя агента из META или название ОУ для локальной строки", example = "Ассистент кассовых операций", nullable = true)
    val name: String?,

    @field:Schema(description = "Тип объекта: AGENT — ИИ-агент, LLM_SOLUTION — LLM-решение, null — тип не определён", example = "AGENT", nullable = true)
    val type: MetaAiObjectType?,

    @field:Schema(description = "Идентификатор объекта в GigaUsage", example = "GIGAUSAGE-123456", nullable = true)
    val gigaUsageId: String?,

    @field:Schema(description = "Прямая ссылка на объект в META", example = "https://meta.sber.ru/objects/d2cc8cdc-87c4-4f3c-a638-6352ce4a3761", nullable = true)
    val metaLink: String?,

    @field:Schema(description = "Количество активных отклонений связанного объекта", example = "2")
    val deviationCount: Int,

    @field:Schema(description = "Список активных отклонений объекта, отсортированный по приоритету")
    val deviations: List<MetaAiObjectDeviationResponse>,

    @field:Schema(description = "Статус жизненного цикла ИИ-агента из справочника META НСИ", nullable = true)
    val agentStatus: MetaDirectoryValue?,

    @field:Schema(description = "Статус синхронизации связанного объекта с META", example = "SYNCED")
    val syncStatus: InitiativeMetaAiObjectSyncStatus,

    @field:Schema(description = "Дата и время последней синхронизации с META", example = "2026-12-17T07:30:00Z", nullable = true)
    val lastSyncAt: Instant?,

    @field:Schema(description = "Уникальный идентификатор ИИ-агента в META", example = "d2cc8cdc-87c4-4f3c-a638-6352ce4a3761", nullable = true)
    val metaAgentGuid: UUID?,

    @field:Schema(description = "Для строки однозначно определён объект управления ЕДАС", requiredMode = Schema.RequiredMode.REQUIRED)
    val hasControlObject: Boolean,

    @field:Schema(description = "Связь или её КЭ защищены от ручного изменения независимо от прав пользователя", requiredMode = Schema.RequiredMode.REQUIRED)
    val readOnly: Boolean
)

3. MetaDirectoryValue.kt — заменить
Добавлена аннотация @JsonInclude(JsonInclude.Include.ALWAYS), чтобы при отсутствии расшифровки НСИ поле name явно возвращалось со значением null.
package ru.sber.prm.dto.metaaiobjects

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema

/**
 * Значение справочника META НСИ.
 */
@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Значение справочника META НСИ")
data class MetaDirectoryValue(

    @field:Schema(description = "Технический код значения справочника", example = "CANCELLED")
    val code: String,

    @field:Schema(description = "Отображаемое наименование значения справочника", example = "Отменён", nullable = true)
    val name: String?
)

4. MetaNsiValueRepository.kt — заменить
Добавлен запрос для получения всех активных значений определённого справочника.
package ru.sber.prm.repository.meta

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId

@Repository
interface MetaNsiValueRepository : JpaRepository<MetaNsiValueEntity, MetaNsiValueId> {

    /** Загружает все активные значения справочника в стабильном порядке. */
    @Query("""
        SELECT item FROM MetaNsiValueEntity item
        WHERE item.id.directory = :directory AND item.isActive = true
        ORDER BY item.id.value
    """)
    fun findActiveByDirectory(@Param("directory") directory: String): List<MetaNsiValueEntity>
}

5. MetaNsiLookupService.kt — заменить
Добавлен метод loadAgentStatusOptions(). Существующая логика получения расшифровок для истории и детальной карточки сохранена.
package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import ru.sber.prm.dto.metaaiobjects.MetaDirectoryValue
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.repository.meta.MetaNsiValueRepository

/** Загружает названия активных элементов НСИ для карточек объектов. */
@Service
class MetaNsiLookupService(
    private val metaNsiValueRepository: MetaNsiValueRepository
) {

    /** Выбор статусов доступен даже у инициативы без связанных объектов. */
    fun loadAgentStatusOptions(): List<MetaDirectoryValue> =
        metaNsiValueRepository.findActiveByDirectory(AI_AGENT_STATUS_DIRECTORY)
            .map { MetaDirectoryValue(code = it.id.value, name = it.name) }

    /** Собирает уникальные ключи и получает названия одним вызовом репозитория. */
    fun loadNsiNames(
        metaAgents: Collection<MetaAiAgentStateEntity>,
        controlObjects: Collection<MetaControlObjectStateEntity>
    ): Map<MetaNsiValueId, String?> {
        val ids = mutableSetOf<MetaNsiValueId>()

        for (agent in metaAgents) {
            agent.status?.let { ids.add(MetaNsiValueId(directory = AI_AGENT_STATUS_DIRECTORY, value = it)) }
            agent.criticality?.let { ids.add(MetaNsiValueId(directory = CRITICALITY_DIRECTORY, value = it)) }
        }

        for (controlObject in controlObjects) {
            controlObject.status?.let { ids.add(MetaNsiValueId(directory = CONTROL_OBJECT_STATUS_DIRECTORY, value = it)) }
        }

        if (ids.isEmpty()) return emptyMap()

        return metaNsiValueRepository.findAllById(ids).filter { it.isActive }.associate { it.id to it.name }
    }

    companion object {
        const val AI_AGENT_STATUS_DIRECTORY = "ai_agent_status"
        const val CRITICALITY_DIRECTORY = "as_criticality_type"
        const val CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"

        val SUPPORTED_DIRECTORIES = setOf(AI_AGENT_STATUS_DIRECTORY, CRITICALITY_DIRECTORY, CONTROL_OBJECT_STATUS_DIRECTORY)
    }
}

6. MetaAiObjectVisibleStateService.kt — заменить
Вынесена общая логика пакетной загрузки агентов и объектов управления в resolveRelations().

Теперь её используют список, детальная карточка и история изменений.
package ru.sber.prm.service.metaaiobjects.history

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.service.meta.MetaNsiLookupService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject
import java.util.*

/** Формирует снимок активных объектов, индексированный по идентификатору строки. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectVisibleStateService(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val nsiLookup: MetaNsiLookupService
) {

    /** Читает актуальные связи и пакетно загружает данные карточек. */
    fun captureVisibleState(initiativeIds: Set<Long>): Map<Long, VisibleObject> {
        if (initiativeIds.isEmpty()) return emptyMap()

        initiativeMetaAiObjectRepository.flush()

        val relations = initiativeMetaAiObjectRepository.findActiveByInitiativeIds(initiativeIds)

        return mapRelations(relations)
    }

    /** Карточка и история используют одинаковый набор отображаемых полей. */
    fun mapRelations(relations: Collection<InitiativeMetaAiObjectEntity>): Map<Long, VisibleObject> {
        val resolved = resolveRelations(relations)

        if (resolved.isEmpty()) return emptyMap()

        val agents = resolved.mapNotNull { it.agent }
        val controls = resolved.mapNotNull { it.controlObject }.distinctBy { it.guid }
        val names = nsiLookup.loadNsiNames(agents, controls)

        return resolved.associate { row ->
            row.relation.id to MetaAiObjectVisibleStateMapper.toVisibleObject(row.relation, row.agent, row.controlObject, names)
        }
    }

    /** Пакетно находит агента и ОУ для каждой строки, сохраняя исходный порядок. */
    fun resolveRelations(relations: Collection<InitiativeMetaAiObjectEntity>): List<ResolvedRelation> {
        if (relations.isEmpty()) return emptyList()

        val agentGuids = relations.mapNotNull { it.metaAgentGuid }.toSet()
        val agents = if (agentGuids.isEmpty()) emptyList() else metaAiAgentStateRepository.findAllById(agentGuids)
        val agentsByGuid = agents.associateBy { it.metaAgentGuid }

        val controlGuids = agents.mapNotNull { it.moduleControlObjectId }.toSet()
        val controls = if (controlGuids.isEmpty()) emptyList() else metaControlObjectStateRepository.findAllById(controlGuids)
        val controlsByGuid = controls.associateBy { it.guid }

        val controlsByCi = loadLocalControlObjects(relations)

        return relations.map { relation ->
            val agent = relation.metaAgentGuid?.let { agentsByGuid[it] }
            val control = resolveControlObject(relation, agent, controlsByGuid, controlsByCi)

            ResolvedRelation(relation, agent, control)
        }
    }

    data class ResolvedRelation(
        val relation: InitiativeMetaAiObjectEntity,
        val agent: MetaAiAgentStateEntity?,
        val controlObject: MetaControlObjectStateEntity?
    ) {
        /** При наличии привязки источником КЭ служит только связанный модуль ЕДАС. */
        val ci: String? = if (relation.metaAgentGuid == null) relation.ciSolution else controlObject?.serviceDeskId?.takeIf { it.isNotBlank() }
    }

    private fun loadLocalControlObjects(
        relations: Collection<InitiativeMetaAiObjectEntity>
    ): Map<String?, List<MetaControlObjectStateEntity>> {
        val localKeys = relations.filter { it.metaAgentGuid == null }.mapNotNull { it.ciSolution?.takeIf(String::isNotBlank) }.toSet()

        if (localKeys.isEmpty()) return emptyMap()

        return metaControlObjectStateRepository.findAllByServiceDeskIdIn(localKeys).groupBy { it.serviceDeskId }
    }

    /** Для локальной строки допускает только единственное совпадение по КЭ. */
    private fun resolveControlObject(
        relation: InitiativeMetaAiObjectEntity,
        metaAgent: MetaAiAgentStateEntity?,
        controlObjectsByGuid: Map<UUID, MetaControlObjectStateEntity>,
        controlObjectsByCi: Map<String?, List<MetaControlObjectStateEntity>>
    ): MetaControlObjectStateEntity? {
        if (relation.metaAgentGuid != null) {
            return metaAgent?.moduleControlObjectId
                ?.let { controlObjectsByGuid[it] }
        }

        return relation.ciSolution
            ?.let { controlObjectsByCi[it] }
            ?.singleOrNull()
    }
}

7. MetaAiObjectResponseMapper.kt — заменить
Здесь реализована основная логика формирования нового ответа.
- Вычисление readOnly по всем активным связям инициативы.
- Вычисление hasControlObject.
- Получение статуса агента с сохранением неизвестного кода.
- Формирование названия локального КЭ из ЕДАС.
- Формирование ссылки на META.
- Сохранение полноценного controlObject для детальной карточки.
package ru.sber.prm.mapper.metaaiobject

import org.springframework.beans.factory.annotation.Value
import org.springframework.stereotype.Component
import ru.sber.prm.dto.metaaiobjects.*
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.service.metaaiobjects.MetaAiObjectDeviationCalculator
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleData
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService.ResolvedRelation
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import java.util.*

/** Формирует список и детальную карточку связанных объектов. */
@Component
class MetaAiObjectResponseMapper(
    private val deviationCalculator: MetaAiObjectDeviationCalculator,
    @param:Value("\${meta.links.agent:}") private val agentTemplate: String,
    @param:Value("\${meta.links.cafo:}") private val cafoTemplate: String
) {

    /** Защита локального КЭ зависит от всех активных связей этой инициативы. */
    fun toListResponse(rows: List<ResolvedRelation>, statusOptions: List<MetaDirectoryValue>): MetaAiObjectsResponse {
        val statusesByCode = statusOptions.associateBy { it.code }

        val protectedCis = rows.asSequence()
            .filter { it.relation.metaAgentGuid != null }
            .mapNotNull { it.ci }
            .toSet()

        val objects = rows.map { row ->
            val readOnly = row.relation.metaAgentGuid != null || row.ci in protectedCis

            toRow(row, readOnly, statusesByCode)
        }

        return MetaAiObjectsResponse(objects = objects, statusOptions = statusOptions)
    }

    private fun toRow(
        row: ResolvedRelation,
        readOnly: Boolean,
        statusesByCode: Map<String, MetaDirectoryValue>
    ): MetaAiObjectResponse {
        val relation = row.relation
        val agent = row.agent
        val control = row.controlObject

        val deviations = deviationCalculator.calculate(relation)

        val status = agent?.status?.takeIf { it.isNotBlank() }?.let { code ->
            statusesByCode[code] ?: MetaDirectoryValue(code = code, name = null)
        }

        val name = if (relation.metaAgentGuid == null) {
            control?.shortName?.takeIf { it.isNotBlank() } ?: control?.fullName
        } else {
            agent?.name
        }

        return MetaAiObjectResponse(
            id = relation.id,
            ci = row.ci,
            name = name,
            type = objectType(agent?.isAgent),
            gigaUsageId = agent?.gigausage,
            metaLink = buildLink(agentTemplate, agent?.metaAgentGuid),
            metaAgentGuid = relation.metaAgentGuid,
            hasControlObject = control != null,
            syncStatus = relation.syncStatus,
            lastSyncAt = relation.lastSyncAt?.toInstant(),
            readOnly = readOnly,
            deviationCount = deviations.size,
            deviations = deviations,
            agentStatus = status
        )
    }

    fun toDetail(relation: InitiativeMetaAiObjectEntity, data: VisibleData): MetaAiObjectDetailResponse {
        val deviations = deviationCalculator.calculate(relation)

        val control = data.controlGuid?.let { guid ->
            MetaControlObjectResponse(
                guid = guid,
                name = data.controlName,
                status = directoryValue(data.controlStatus, data.controlStatusName),
                pilotDate = data.pilotDate,
                productionDate = data.productionDate,
                releaseName = data.releaseName,
                releaseUrl = data.releaseUrl
            )
        }

        return MetaAiObjectDetailResponse(
            id = relation.id,
            ci = data.ci,
            name = if (data.guid == null) data.controlName ?: data.name else data.name,
            type = objectType(data.isAgent),
            gigaUsageId = data.gigausage,
            metaLink = if (data.guid == null) data.metaLink else buildLink(agentTemplate, data.guid),
            agentStatus = directoryValue(data.agentStatus, data.agentStatusName),
            syncStatus = relation.syncStatus,
            lastSyncAt = relation.lastSyncAt?.toInstant(),
            controlObject = control,
            deviations = deviations,
            deviationCount = deviations.size,
            description = MetaAiObjectDescription(
                agentGuid = data.guid,
                agentCi = data.agentCi,
                description = data.description,
                isAgent = data.isAgent,
                maturity = data.maturity,
                criticality = directoryValue(data.criticality, data.criticalityName),
                crossgoal = data.crossgoal,
                processAbsent = data.processAbsent,
                process = data.process,
                cafoLink = buildLink(cafoTemplate, data.cafo)
            )
        )
    }

    private fun objectType(isAgent: Boolean?): MetaAiObjectType? = when (isAgent) {
        true -> MetaAiObjectType.AGENT
        false -> MetaAiObjectType.LLM_SOLUTION
        null -> null
    }

    private fun directoryValue(code: String?, name: String?): MetaDirectoryValue? =
        code?.takeIf { it.isNotBlank() }?.let { MetaDirectoryValue(it, name) }

    private fun buildLink(template: String, id: UUID?): String? {
        if (id == null || "{id}" !in template) return null

        return template.replace("{id}", id.toString())
    }
}

8. MetaAiObjectsService.kt — заменить
Добавлена зависимость MetaNsiLookupService и изменено формирование ответа списка. Метод получения детальной карточки сохранён.
package ru.sber.prm.service.metaaiobjects

import org.springframework.data.repository.findByIdOrNull
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectDetailResponse
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectsResponse
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.mapper.metaaiobject.MetaAiObjectResponseMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.MetaNsiLookupService
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService
import ru.sber.prm.utils.Metadata.ErrorMessages.INITIATIVE_NOT_FOUND
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue

/** Читает действующие связи после штатной проверки прав на инициативу. */
@Service
@Transactional(readOnly = true, isolation = Isolation.REPEATABLE_READ)
class MetaAiObjectsService(
    private val aiAgentRepository: AIAgentRepository,
    private val metaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val visibleStateService: MetaAiObjectVisibleStateService,
    private val nsiLookup: MetaNsiLookupService,
    private val responseMapper: MetaAiObjectResponseMapper,
    private val messageProvider: MessageProvider
) {

    fun getMetaAiObjects(initiativeId: Long): MetaAiObjectsResponse {
        validateInitiative(initiativeId)

        val relations = metaAiObjectRepository.findActiveByInitiativeId(initiativeId)
        val rows = visibleStateService.resolveRelations(relations)

        return responseMapper.toListResponse(rows, nsiLookup.loadAgentStatusOptions())
    }

    fun getMetaAiObject(initiativeId: Long, objectId: Long): MetaAiObjectDetailResponse {
        validateInitiative(initiativeId)

        if (objectId <= 0) invalidId()

        val relation = metaAiObjectRepository.findActiveObject(initiativeId, objectId) ?: notFound()
        val state = visibleStateService.mapRelations(listOf(relation)).getValue(objectId)

        return responseMapper.toDetail(relation, state.data)
    }

    private fun validateInitiative(initiativeId: Long) {
        if (initiativeId <= 0) invalidId()

        aiAgentRepository.findByIdOrNull(initiativeId)?.takeIf { it.disabled != true } ?: notFound()
    }

    private fun invalidId(): Nothing =
        throw AiBadRequestException(errorCode = IncorrectInputValue, message = messageProvider[IncorrectInputValue])

    private fun notFound(): Nothing =
        throw AiNotFoundException(errorCode = INITIATIVE_NOT_FOUND, message = messageProvider[INITIATIVE_NOT_FOUND])
}

9. MetaAiObjectsController.kt — заменить
Изменён возвращаемый тип getMetaAiObjects(). Существующие URL, аудит, роли и метод истории сохранены.
package ru.sber.prm.controller

import io.swagger.v3.oas.annotations.Operation
import org.springframework.data.domain.Page
import org.springframework.security.access.prepost.PreAuthorize
import org.springframework.web.bind.annotation.*
import ru.sber.prm.audit.PlatformAudit
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectHistoryResponse
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectsResponse
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsService
import ru.sber.prm.utils.Metadata.AuditParams.ActionType.Get
import ru.sber.prm.utils.Metadata.AuditParams.DataType.GetIiAgent
import ru.sber.prm.utils.Metadata.AuditParams.DataType.GetIiAgentHistory

@RestController
@RequestMapping("/api/v1/ai-agent")
class MetaAiObjectsController(
    private val metaAiObjectsService: MetaAiObjectsService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService
) {

    /** Возвращает действующие связи и полный набор статусов для фильтра. */
    @GetMapping("/{initiativeId}/meta-ai-objects")
    @PlatformAudit(dataType = GetIiAgent, actionType = Get, value = "Получение данных по связанным ИИ-агентам")
    @PreAuthorize("hasAnyAuthority('TRANSFORMATION_OFFICE', 'CMS_ADMIN', 'PROJECT_OFFICE')")
    @Operation(summary = "Получение данных по связанным ИИ-агентам и LLM-решениям")
    fun getMetaAiObjects(
        @PathVariable initiativeId: Long
    ): MetaAiObjectsResponse {
        return metaAiObjectsService.getMetaAiObjects(initiativeId)
    }

    /**
     * Возвращает историю изменений связанных AI-объектов инициативы.
     */
    @GetMapping("/{initiativeId}/meta-ai-objects/history")
    @PlatformAudit(dataType = GetIiAgentHistory, actionType = Get, value = "Получение истории по связанным ИИ-агентам")
    @PreAuthorize("hasAnyAuthority('TRANSFORMATION_OFFICE', 'CMS_ADMIN', 'PROJECT_OFFICE')")
    @Operation(summary = "Получение истории изменений связанных ИИ-агентов и LLM-решений")
    fun getMetaAiObjectsHistory(
        @PathVariable initiativeId: Long,
        @RequestParam(defaultValue = "0") page: Int,
        @RequestParam(defaultValue = "20") size: Int
    ): Page<MetaAiObjectHistoryResponse> {
        return metaAiObjectsHistoryService.getHistory(initiativeId, page, size)
    }
}


```
