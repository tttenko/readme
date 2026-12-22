```java

const val GetIiAgentDetail = "get_ii_agent_detail"


/** Возвращает карточку действующей связи выбранной инициативы. */
@GetMapping("/{initiativeId}/meta-ai-objects/{objectId}")
@PlatformAudit(dataType = GetIiAgentDetail, actionType = GetMetaAiObject, value = "Детальная информация по агенту")
@PreAuthorize("hasAnyAuthority('TRANSFORMATION_OFFICE', 'CMS_ADMIN', 'PROJECT_OFFICE')")
@Operation(summary = "Детальная информация о связанном ИИ-агенте или LLM-решении")
fun getMetaAiObject(
    @PathVariable("initiativeId") initiativeId: Long,
    @PathVariable("objectId") objectId: Long
): MetaAiObjectDetailResponse {
    return metaAiObjectsService.getMetaAiObject(initiativeId, objectId)
}

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import java.time.Instant
import java.util.UUID

@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Детальная карточка связанного объекта инициативы")
data class MetaAiObjectDetailResponse(

    @field:Schema(description = "ID действующей связи")
    val id: Long,

    @field:Schema(description = "ID инициативы")
    val initiativeId: Long,

    @field:Schema(description = "GUID агента META", nullable = true)
    val metaAgentGuid: UUID?,

    @field:Schema(description = "Состояние синхронизации")
    val syncStatus: InitiativeMetaAiObjectSyncStatus,

    @field:Schema(description = "Время последней синхронизации", nullable = true)
    val lastSyncAt: Instant?,

    @field:Schema(description = "Защита КЭ от ручного изменения")
    val readOnly: Boolean,

    @field:Schema(description = "Сведения об агенте и КЭ")
    val description: MetaAiObjectDescription,

    @field:Schema(description = "Однозначно определённый объект управления ЕДАС", nullable = true)
    val controlObject: MetaControlObjectResponse?,

    @field:Schema(description = "Сведения о процессах агента", nullable = true)
    val process: MetaAiObjectProcessResponse?
)

5. MetaAiObjectDescription.kt — заменить полностью
package ru.sber.prm.dto.metaaiobjects

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import java.util.UUID

@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Сведения об агенте и КЭ")
data class MetaAiObjectDescription(

    @field:Schema(description = "Название агента в META", nullable = true)
    val name: String?,

    @field:Schema(description = "Описание агента", nullable = true)
    val description: String?,

    @field:Schema(description = "Тип объекта в META", nullable = true)
    val type: MetaAiObjectType?,

    @field:Schema(description = "Номер агента в META", nullable = true)
    val agentCi: String?,

    @field:Schema(description = "КЭ модуля ЕДАС или самостоятельный локальный КЭ", nullable = true)
    val ci: String?,

    @field:Schema(description = "Идентификатор GigaUsage", nullable = true)
    val gigaUsageId: String?,

    @field:Schema(description = "Уровень зрелости", nullable = true)
    val maturity: Int?,

    @field:Schema(description = "Статус жизненного цикла агента", nullable = true)
    val status: MetaDirectoryValue?,

    @field:Schema(description = "Класс критичности", nullable = true)
    val criticality: MetaDirectoryValue?,

    @field:Schema(description = "Ключ инициативы из META", nullable = true)
    val crossgoal: String?,

    @field:Schema(description = "Ссылка на агента в META", nullable = true)
    val metaLink: String?,

    @field:Schema(description = "Идентификатор КА ФО", nullable = true)
    val cafoLinkId: UUID?
)

Обрати внимание, cafoLinkId отсутствует в примере JSON, но присутствует в таблице маппинга документации. Поэтому я его добавил.
6. MetaControlObjectResponse.kt — заменить полностью
Теперь возвращаем отдельные поля обоих релизов, а также краткое и полное наименования ОУ.
package ru.sber.prm.dto.metaaiobjects

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema
import java.time.Instant
import java.util.UUID

@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Объект управления ЕДАС")
data class MetaControlObjectResponse(

    @field:Schema(description = "GUID объекта управления")
    val guid: UUID,

    @field:Schema(description = "КЭ модуля ЕДАС", nullable = true)
    val ci: String?,

    @field:Schema(description = "Краткое наименование", nullable = true)
    val shortName: String?,

    @field:Schema(description = "Полное наименование", nullable = true)
    val fullName: String?,

    @field:Schema(description = "Статус объекта управления", nullable = true)
    val status: MetaDirectoryValue?,

    @field:Schema(description = "Дата начала тестовой эксплуатации", nullable = true)
    val releasedInPilotOperationDate: Instant?,

    @field:Schema(description = "Дата начала промышленной эксплуатации", nullable = true)
    val releasedInProductionOperationDate: Instant?,

    @field:Schema(description = "Название релиза опытной эксплуатации", nullable = true)
    val releaseNameTrial: String?,

    @field:Schema(description = "Ссылка на релиз опытной эксплуатации", nullable = true)
    val releaseUrlTrial: String?,

    @field:Schema(description = "Название промышленного релиза", nullable = true)
    val releaseNameProduction: String?,

    @field:Schema(description = "Ссылка на промышленный релиз", nullable = true)
    val releaseUrlProduction: String?
)

7. MetaAiObjectProcessResponse.kt — новый класс
package ru.sber.prm.dto.metaaiobjects

import com.fasterxml.jackson.annotation.JsonInclude
import io.swagger.v3.oas.annotations.media.Schema
import java.util.UUID

@JsonInclude(JsonInclude.Include.ALWAYS)
@Schema(description = "Процессы агента META")
data class MetaAiObjectProcessResponse(

    @field:Schema(description = "Признак отсутствия процесса", nullable = true)
    val absent: Boolean?,

    @field:Schema(description = "Идентификаторы процессов в порядке источника", nullable = true)
    val ids: List<UUID>?
)

8. InitiativeMetaAiObjectRepository.kt
Добавь только один метод в существующий репозиторий.

Он необходим для корректного вычисления readOnly локальной записи, поскольку при открытии детальной карточки мы загружаем одну связь и должны проверить, используется ли её КЭ другими агентами инициативы.
/** Проверяет КЭ по тому же модулю ЕДАС, который используется в списке. */
@Query(
    value = """
        SELECT EXISTS (
            SELECT 1
            FROM initiative_meta_ai_object r
            JOIN meta_ai_agent_state a ON a.meta_agent_guid = r.meta_agent_guid
            JOIN meta_control_object_state c ON c.guid = a.module_control_object_id
            WHERE r.initiative_id = :initiativeId
              AND r.is_active = TRUE
              AND c.service_desk_id = :ci
        )
    """,
    nativeQuery = true
)
fun existsActiveAgentUsingCi(
    @Param("initiativeId") initiativeId: Long,
    @Param("ci") ci: String
): Boolean


9. MetaAiObjectsService.kt
Если ты уже вставил предыдущую реализацию GET списка, достаточно заменить только метод getMetaAiObject().
/** Неполные данные источников не мешают открыть действующую связь. */
fun getMetaAiObject(initiativeId: Long, objectId: Long): MetaAiObjectDetailResponse {
    if (objectId <= 0) invalidId()

    validateInitiative(initiativeId)

    val relation = metaAiObjectRepository.findActiveObject(initiativeId, objectId) ?: notFound()

    val row = visibleStateService.resolveRelations(listOf(relation)).single()

    val names = nsiLookup.loadNsiNames(listOfNotNull(row.agent), listOfNotNull(row.controlObject))

    val ci = row.ci

    val readOnly = relation.metaAgentGuid != null ||
            (!ci.isNullOrBlank() && metaAiObjectRepository.existsActiveAgentUsingCi(initiativeId, ci))

    return responseMapper.toDetail(initiativeId, row, readOnly, names)
}


10. MetaAiObjectResponseMapper.kt — заменить полностью
Существующую реализацию формирования списка сохранил. Переработал формирование детальной карточки под новый контракт.
package ru.sber.prm.mapper.metaaiobject

import org.springframework.beans.factory.annotation.Value
import org.springframework.stereotype.Component
import ru.sber.prm.dto.metaaiobjects.*
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.service.meta.MetaNsiLookupService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectDeviationCalculator
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService.ResolvedRelation
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import java.util.*

/** Формирует список и детальную карточку связанных объектов. */
@Component
class MetaAiObjectResponseMapper(
    private val deviationCalculator: MetaAiObjectDeviationCalculator,
    @param:Value("\${meta.links.agent:}") private val agentTemplate: String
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

    /** Собирает карточку без изменения состояния связи и истории. */
    fun toDetail(
        initiativeId: Long,
        row: ResolvedRelation,
        readOnly: Boolean,
        names: Map<MetaNsiValueId, String?>
    ): MetaAiObjectDetailResponse {
        val relation = row.relation
        val agent = row.agent

        val syncStatus = when {
            relation.metaAgentGuid == null -> relation.syncStatus
            agent == null || row.controlObject == null || row.ci.isNullOrBlank() -> InitiativeMetaAiObjectSyncStatus.PARTIAL
            else -> InitiativeMetaAiObjectSyncStatus.SYNCED
        }

        return MetaAiObjectDetailResponse(
            id = relation.id,
            initiativeId = initiativeId,
            metaAgentGuid = relation.metaAgentGuid,
            syncStatus = syncStatus,
            lastSyncAt = relation.lastSyncAt?.toInstant(),
            readOnly = readOnly,

            description = MetaAiObjectDescription(
                name = agent?.name,
                description = agent?.description,
                type = objectType(agent?.isAgent),
                agentCi = agent?.ci,
                ci = row.ci,
                gigaUsageId = agent?.gigausage,
                maturity = agent?.maturity,
                status = directoryValue(MetaNsiLookupService.AI_AGENT_STATUS_DIRECTORY, agent?.status, names),
                criticality = directoryValue(MetaNsiLookupService.CRITICALITY_DIRECTORY, agent?.criticality, names),
                crossgoal = agent?.crossgoal,
                metaLink = relation.metaLink,
                cafoLinkId = agent?.cafoLinkId
            ),

            controlObject = row.controlObject?.let { control ->
                MetaControlObjectResponse(
                    guid = control.guid,
                    ci = control.serviceDeskId?.takeIf { it.isNotBlank() },
                    shortName = control.shortName,
                    fullName = control.fullName,
                    status = directoryValue(MetaNsiLookupService.CONTROL_OBJECT_STATUS_DIRECTORY, control.status, names),
                    releasedInPilotOperationDate = control.releasedInPilotOperationDate?.toInstant(),
                    releasedInProductionOperationDate = control.releasedInProductionOperationDate?.toInstant(),
                    releaseNameTrial = control.releaseNameTrial,
                    releaseUrlTrial = control.releaseUrlTrial,
                    releaseNameProduction = control.releaseNameProduction,
                    releaseUrlProduction = control.releaseUrlProduction
                )
            },

            process = agent?.let {
                MetaAiObjectProcessResponse(
                    absent = it.processAbsent,
                    ids = it.process?.takeIf { node -> node.isArray }?.mapNotNull { item ->
                        item.stringValue()?.let { value -> runCatching { UUID.fromString(value) }.getOrNull() }
                    }
                )
            }
        )
    }

    private fun objectType(isAgent: Boolean?): MetaAiObjectType? = when (isAgent) {
        true -> MetaAiObjectType.AGENT
        false -> MetaAiObjectType.LLM_SOLUTION
        null -> null
    }

    private fun directoryValue(
        directory: String,
        code: String?,
        names: Map<MetaNsiValueId, String?>
    ): MetaDirectoryValue? {
        if (code.isNullOrBlank()) return null

        return MetaDirectoryValue(code, names[MetaNsiValueId(directory, code)])
    }

    private fun buildLink(template: String, id: UUID?): String? {
        if (id == null || "{id}" !in template) return null

        return template.replace("{id}", id.toString())
    }
}

```
