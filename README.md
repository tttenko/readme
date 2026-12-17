```java

1. MetaAiObjectResponse.kt
Заменяем существующий DTO. Первоначальные восемь полей сохраняем.
package ru.sber.prm.dto.metaaiobjects

import io.swagger.v3.oas.annotations.media.Schema
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import java.time.Instant
import java.util.UUID

/**
 * Данные связанного AI-объекта инициативы для отображения в списке.
 */
@Schema(description = "Данные связанного AI-агента или LLM-решения")
data class MetaAiObjectResponse(

    @field:Schema(description = "ID записи связанного AI-объекта", example = "512")
    val id: Long,

    @field:Schema(description = "КЭ связанного объекта", example = "CI12345678", nullable = true)
    val ci: String?,

    @field:Schema(description = "Наименование AI-объекта", example = "Ассистент кассовых операций", nullable = true)
    val name: String?,

    @field:Schema(description = "Тип объекта: AGENT — ИИ-агент, LLM_SOLUTION — LLM-решение, null — тип не определён", example = "AGENT", nullable = true)
    val type: MetaAiObjectType?,

    @field:Schema(description = "Идентификатор объекта в GigaUsage", example = "GIGAUSAGE-123456", nullable = true)
    val gigaUsageId: String?,

    @field:Schema(description = "Прямая ссылка на объект в META", example = "https://meta.sber.ru/objects/512", nullable = true)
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

    @field:Schema(description = "Сведения о связанном объекте управления EDAS", nullable = true)
    val controlObject: MetaControlObjectResponse?
)

2. MetaAiObjectDetailResponse.kt
Новый DTO для детальной карточки связанного объекта.
package ru.sber.prm.dto.metaaiobjects

import io.swagger.v3.oas.annotations.media.Schema
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import java.time.Instant

/**
 * Детальная информация о связанном AI-объекте инициативы.
 */
@Schema(description = "Детальная карточка связанного AI-агента или LLM-решения")
data class MetaAiObjectDetailResponse(

    @field:Schema(description = "ID записи связанного AI-объекта", example = "512")
    val id: Long,

    @field:Schema(description = "КЭ связанного объекта", example = "CI12345678", nullable = true)
    val ci: String?,

    @field:Schema(description = "Наименование AI-объекта", example = "Ассистент кассовых операций", nullable = true)
    val name: String?,

    @field:Schema(description = "Тип объекта: AGENT — ИИ-агент, LLM_SOLUTION — LLM-решение, null — тип не определён", example = "AGENT", nullable = true)
    val type: MetaAiObjectType?,

    @field:Schema(description = "Идентификатор объекта в GigaUsage", example = "GIGAUSAGE-123456", nullable = true)
    val gigaUsageId: String?,

    @field:Schema(description = "Прямая ссылка на объект в META", example = "https://meta.sber.ru/objects/512", nullable = true)
    val metaLink: String?,

    @field:Schema(description = "Статус жизненного цикла ИИ-агента из справочника META НСИ", nullable = true)
    val agentStatus: MetaDirectoryValue?,

    @field:Schema(description = "Статус синхронизации связанного объекта с META", example = "SYNCED")
    val syncStatus: InitiativeMetaAiObjectSyncStatus,

    @field:Schema(description = "Дата и время последней синхронизации с META", example = "2026-12-17T07:30:00Z", nullable = true)
    val lastSyncAt: Instant?,

    @field:Schema(description = "Дополнительные сведения об ИИ-агенте или LLM-решении")
    val description: MetaAiObjectDescription,

    @field:Schema(description = "Сведения о связанном объекте управления EDAS", nullable = true)
    val controlObject: MetaControlObjectResponse?,

    @field:Schema(description = "Список активных отклонений объекта, отсортированный по приоритету")
    val deviations: List<MetaAiObjectDeviationResponse>,

    @field:Schema(description = "Количество активных отклонений связанного объекта", example = "2")
    val deviationCount: Int
)

3. MetaAiObjectDescription.kt
Новый DTO для дополнительных сведений об ИИ-агенте из META.
package ru.sber.prm.dto.metaaiobjects

import io.swagger.v3.oas.annotations.media.Schema
import tools.jackson.databind.JsonNode
import java.util.UUID

/**
 * Дополнительные сведения об ИИ-агенте или LLM-решении из META.
 */
@Schema(description = "Дополнительные сведения об ИИ-агенте или LLM-решении")
data class MetaAiObjectDescription(

    @field:Schema(description = "Уникальный идентификатор ИИ-агента в META", example = "d2cc8cdc-87c4-4f3c-a638-6352ce4a3761", nullable = true)
    val agentGuid: UUID?,

    @field:Schema(description = "Уникальный номер ИИ-агента в META", example = "AI12345678", nullable = true)
    val agentCi: String?,

    @field:Schema(description = "Описание ИИ-агента или LLM-решения", example = "Автоматизация обработки кассовых операций", nullable = true)
    val description: String?,

    @field:Schema(description = "Признак ИИ-агента: true — ИИ-агент, false — LLM-решение", example = "true", nullable = true)
    val isAgent: Boolean?,

    @field:Schema(description = "Уровень зрелости ИИ-агента", example = "3", nullable = true)
    val maturity: Int?,

    @field:Schema(description = "Класс критичности из справочника META НСИ", nullable = true)
    val criticality: MetaDirectoryValue?,

    @field:Schema(description = "Ключ задачи CROSSGOAL, полученный из META", example = "CROSSGOAL-12345", nullable = true)
    val crossgoal: String?,

    @field:Schema(description = "Признак отсутствия связанного процесса", example = "false", nullable = true)
    val processAbsent: Boolean?,

    @field:Schema(
        description = "Массив идентификаторов связанных процессов",
        example = """["d2cc8cdc-87c4-4f3c-a638-6352ce4a3761"]""",
        nullable = true
    )
    val process: JsonNode?,

    @field:Schema(description = "Ссылка на КА ФО", example = "https://meta.sber.ru/cafo/d2cc8cdc-87c4-4f3c-a638-6352ce4a3761", nullable = true)
    val cafoLink: String?
)

Здесь важно сохранить различие между двумя полями.
Поле	Источник	Назначение
ci	EDAS.service_desk_id или локальный ci_solution	КЭ решения
agentCi	AI.ci	Номер ИИ-агента в META
Это прямо предусмотрено документацией.
4. MetaControlObjectResponse.kt
Новый DTO для блока «Связь с объектом управления».
package ru.sber.prm.dto.metaaiobjects

import io.swagger.v3.oas.annotations.media.Schema
import java.time.Instant
import java.util.UUID

/**
 * Сведения об объекте управления EDAS, связанном с AI-объектом инициативы.
 */
@Schema(description = "Сведения о связанном объекте управления EDAS")
data class MetaControlObjectResponse(

    @field:Schema(description = "Уникальный идентификатор объекта управления в EDAS", example = "f81d4fae-7dec-4e15-80d0-001122334455")
    val guid: UUID,

    @field:Schema(description = "Краткое наименование объекта управления, при отсутствии — полное", example = "Модуль кассовых операций", nullable = true)
    val name: String?,

    @field:Schema(description = "Статус жизненного цикла объекта управления из справочника META НСИ", nullable = true)
    val status: MetaDirectoryValue?,

    @field:Schema(description = "Дата начала тестовой эксплуатации объекта управления", example = "2026-05-15T00:00:00Z", nullable = true)
    val pilotDate: Instant?,

    @field:Schema(description = "Дата начала промышленной эксплуатации объекта управления", example = "2026-07-20T00:00:00Z", nullable = true)
    val productionDate: Instant?,

    @field:Schema(description = "Наименование релизного объекта с приоритетом промышленного релиза", example = "Релиз 2.1.0", nullable = true)
    val releaseName: String?,

    @field:Schema(description = "Ссылка на релизный объект", example = "https://meta.sber.ru/releases/12345", nullable = true)
    val releaseUrl: String?
)

Поле guid оставляем обязательным, поскольку при отсутствии самого объекта управления возвращаем controlObject = null.
5. MetaDirectoryValue.kt
Общий DTO для расшифровки значений справочников НСИ.
package ru.sber.prm.dto.metaaiobjects

import io.swagger.v3.oas.annotations.media.Schema

/**
 * Значение справочника META НСИ.
 */
@Schema(description = "Значение справочника META НСИ")
data class MetaDirectoryValue(

    @field:Schema(description = "Технический код значения справочника", example = "CANCELLED")
    val code: String,

    @field:Schema(description = "Отображаемое наименование значения справочника", example = "Отменён", nullable = true)
    val name: String?
)


package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.synchronization.MetaAiObjectRelationService
import ru.sber.prm.service.meta.synchronization.MetaInitiativeLookupService
import ru.sber.prm.service.meta.synchronization.MetaLocalObjectReconciliationService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import java.util.UUID

/** Управляет синхронизацией связанных ИИ-объектов инициатив. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectSynchronizationService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val initiativeLookup: MetaInitiativeLookupService,
    private val affectedInitiatives: MetaAffectedInitiativesService,
    private val relationService: MetaAiObjectRelationService,
    private val reconciliationService: MetaLocalObjectReconciliationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService
) {

    /** Пересчитывает связь после принятия новой версии ИИ-агента META. */
    fun synchronizeByMetaAgentId(metaAgentGuid: UUID): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        return synchronizeAgents(listOf(metaAgentGuid), allowDetach = true)
    }

    /** Пересчитывает агентов объекта управления EDAS с сохранением действующих связей. */
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID): Set<Long> =
        synchronizeByControlObjectGuid(controlObjectGuid, emptySet())

    /** Учитывает инициативы с локальными КЭ, даже если у модуля пока нет агента. */
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID, affectedInitiativeIds: Set<Long>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        val agents = metaAiAgentStateRepository.findAllByModuleControlObjectId(controlObjectGuid)
        val guids = agents.map { it.metaAgentGuid }.distinct().sorted()

        return synchronizeAgents(guids, allowDetach = false, initialIds = affectedInitiativeIds)
    }

    /** Повторяет поиск соответствий по указанным ключам CROSSGOAL. */
    fun synchronizeByCrossgoals(crossgoals: Set<String>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        val guids = initiativeLookup.findAgentsByKeys(crossgoals)

        return synchronizeAgents(guids, allowDetach = false)
    }

    /** Пересчитывает связи инициативы после изменения локальных КЭ или данных Jira. */
    fun synchronizeByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        return synchronizeInitiative(initiativeId, crossgoals)
    }

    /**
     * Выполняет изменение источников CROSSGOAL и пересчитывает связи
     * по предыдущему и актуальному ключам инициативы.
     *
     * Используется при изменении jira_issue или agent_jira_url.
     * Изменение данных и запись истории выполняются в одной транзакции.
     */
    fun <T> updateCrossgoalSources(initiativeId: Long, change: () -> T): T {
        metaSnapshotLockService.lockSynchronization()

        val previousCrossgoal = initiativeLookup.resolveEffectiveCrossgoal(initiativeId)

        val result = change()

        initiativeMetaAiObjectRepository.flush()

        val currentCrossgoal = initiativeLookup.resolveEffectiveCrossgoal(initiativeId)
        val crossgoals = setOfNotNull(previousCrossgoal, currentCrossgoal)

        val affectedInitiativeIds = affectedInitiatives.findByInitiative(initiativeId, crossgoals)
        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        synchronizeInitiative(initiativeId, crossgoals)

        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)

        return result
    }

    /** Возвращает инициативы, затронутые изменением агента META. */
    fun affectedByAi(guid: UUID, crossgoal: String?): Set<Long> =
        affectedInitiatives.findByAgent(guid, crossgoal)

    /** Возвращает инициативы, затронутые изменением объекта управления EDAS. */
    fun affectedByEdas(guid: UUID, ciSolutions: Set<String>): Set<Long> =
        affectedInitiatives.findByControlObject(guid, ciSolutions)

    /** Учитывает действующие и потенциальные связи инициативы. */
    fun affectedByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> =
        affectedInitiatives.findByInitiative(initiativeId, crossgoals)

    /** Определяет актуальный CROSSGOAL инициативы. */
    @Transactional(readOnly = true)
    fun resolveEffectiveCrossgoal(initiativeId: Long): String? =
        initiativeLookup.resolveEffectiveCrossgoal(initiativeId)

    /** Находит связанных и потенциальных агентов инициативы и пересчитывает их связи. */
    private fun synchronizeInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> {
        val activeGuids = initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(initiativeId)
        val currentCrossgoal = initiativeLookup.resolveEffectiveCrossgoal(initiativeId)
        val candidateGuids = initiativeLookup.findAgentsByKeys(crossgoals + listOfNotNull(currentCrossgoal))

        val guids = (activeGuids + candidateGuids).distinct().sorted()

        return synchronizeAgents(guids, allowDetach = false, initialIds = setOf(initiativeId))
    }

    /** Пересчитывает локальные строки после обработки всей группы агентов. */
    private fun synchronizeAgents(
        guids: List<UUID>,
        allowDetach: Boolean,
        initialIds: Set<Long> = emptySet()
    ): Set<Long> {
        val affectedInitiativeIds = initialIds.toMutableSet()

        for (guid in guids) {
            synchronizeAgent(guid, allowDetach, affectedInitiativeIds)
        }

        reconciliationService.reconcileInitiatives(affectedInitiativeIds)

        return affectedInitiativeIds
    }

    /**
     * Обновляет действующую связь или создаёт новую при однозначном совпадении.
     * Снятие действующей связи разрешено только при получении новой версии агента META.
     */
    private fun synchronizeAgent(guid: UUID, allowDetach: Boolean, affected: MutableSet<Long>) {
        val agent = metaAiAgentStateRepository.findById(guid).orElse(null) ?: return

        val crossgoal = MetaAiObjectCrossgoalResolver.normalize(agent.crossgoal)
        val relation = findActiveRelation(guid)

        if (relation != null) {
            val initiative = requireNotNull(relation.initiative)

            aiAgentRepository.findByIdForUpdate(initiative.id)
            affected.add(initiative.id)

            val existingCrossgoal = MetaAiObjectCrossgoalResolver.normalize(relation.crossgoal)

            if (!allowDetach || (crossgoal != null && crossgoal == existingCrossgoal)) {
                relationService.updateRelation(relation, initiative, agent, requireNotNull(relation.crossgoal))

                return
            }

            relationService.releaseRelation(relation)

            initiativeMetaAiObjectRepository.flush()
        }

        val initiativeId = initiativeLookup.findInitiativeId(crossgoal) ?: return

        val initiative = aiAgentRepository.findByIdForUpdate(initiativeId)
            ?.takeIf { it.disabled != true }
            ?: return

        affected.add(initiativeId)

        relationService.createAutomaticRelation(initiative, agent, requireNotNull(crossgoal))
    }

    /** Возвращает единственную действующую связь агента META. */
    private fun findActiveRelation(guid: UUID): InitiativeMetaAiObjectEntity? {
        val activeRelations = initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(guid)
            .filter { it.isActive }

        check(activeRelations.size <= 1) {
            "Для GUID $guid найдено несколько активных связей"
        }

        return activeRelations.singleOrNull()
    }
}


ФАЙЛ 02   src/main/kotlin/ru/sber/prm/entity/InitiativeMetaAiObjectEntity.kt
================================================================================================

package ru.sber.prm.entity

import jakarta.persistence.*
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Связанный AI-объект инициативы.
 * Хранит КЭ и дополнительные сведения об агенте или LLM-решении.
 */
@Entity
@Table(name = "initiative_meta_ai_object")
open class InitiativeMetaAiObjectEntity(

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "initiative_id", referencedColumnName = "id", nullable = false)
    var initiative: AIAgentEntity? = null,

    /** Ключ AI, по которому установлена действующая связь; у локальной строки может отсутствовать. */
    @Column(name = "crossgoal", length = 255)
    var crossgoal: String? = null,

    @Column(name = "name", length = 255)
    var name: String? = null,

    @Column(name = "is_agent")
    var isAgent: Boolean? = null,

    @Column(name = "gigausage", length = 255)
    var gigausage: String? = null,

    @Column(name = "meta_link", length = 255)
    var metaLink: String? = null,

    @Column(name = "ci_solution", columnDefinition = "VARCHAR")
    var ciSolution: String? = null,

    /** Исходный локальный КЭ, сохранённый до получения данных META/EDAS. */
    @Column(name = "manual_ci_solution")
    var manualCiSolution: String? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "source", nullable = false, length = 32)
    var source: InitiativeMetaAiObjectSource,

    @Column(name = "is_active", nullable = false)
    var isActive: Boolean = true,

    @Column(name = "created_by", columnDefinition = "VARCHAR")
    var createdBy: String? = null,

    @Column(name = "created_at", nullable = false, updatable = false)
    var createdAt: LocalDateTime? = null,

    @Column(name = "updated_by", columnDefinition = "VARCHAR")
    var updatedBy: String? = null,

    @Column(name = "updated_at")
    var updatedAt: LocalDateTime? = null,

    @Column(name = "meta_agent_guid")
    var metaAgentGuid: UUID? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "sync_status", nullable = false, length = 32)
    var syncStatus: InitiativeMetaAiObjectSyncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,

    @Column(name = "last_sync_at", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var lastSyncAt: OffsetDateTime? = null

) : BasicLongEntity() {

    @PrePersist
    fun onCreate() {
        createdAt = LocalDateTime.now()
    }

    @PreUpdate
    fun onUpdate() {
        updatedAt = LocalDateTime.now()
    }
}

================================================================================================
ФАЙЛ 03   src/main/kotlin/ru/sber/prm/entity/enums/InitiativeAiObjectEventType.kt
================================================================================================

package ru.sber.prm.entity.enums

enum class InitiativeAiObjectEventType {
    FILE_IMPORT,
    META_SYNC,
    MANUAL
}

================================================================================================
ФАЙЛ 04   src/main/kotlin/ru/sber/prm/entity/enums/InitiativeMetaAiObjectSource.kt
================================================================================================

package ru.sber.prm.entity.enums

enum class InitiativeMetaAiObjectSource {
    MANUAL,
    FILE_IMPORT,
    META_SYNC
}

================================================================================================
ФАЙЛ 05   src/main/kotlin/ru/sber/prm/entity/enums/InitiativeMetaAiObjectSyncStatus.kt
================================================================================================

package ru.sber.prm.entity.enums

enum class InitiativeMetaAiObjectSyncStatus {
    PENDING_SYNC,
    NOT_FOUND_IN_META,
    PARTIAL,
    SYNCED
}

================================================================================================
ФАЙЛ 06   src/main/kotlin/ru/sber/prm/entity/meta/MetaAiAgentStateEntity.kt
================================================================================================

package ru.sber.prm.entity.meta

import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.Id
import jakarta.persistence.Table
import org.hibernate.annotations.JdbcTypeCode
import org.hibernate.type.SqlTypes
import tools.jackson.databind.JsonNode
import java.time.OffsetDateTime
import java.util.*

/** Хранит последнее принятое состояние без полей К2. */
@Entity
@Table(name = "meta_ai_agent_state")
open class MetaAiAgentStateEntity(

    @Id
    @Column(name = "meta_agent_guid", nullable = false)
    var metaAgentGuid: UUID,

    @Column(name = "source_changed_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var sourceChangedAt: OffsetDateTime,

    @Column(name = "received_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var receivedAt: OffsetDateTime,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "raw_payload", nullable = false, columnDefinition = "JSONB")
    var rawPayload: JsonNode,

    @Column(name = "ci", length = 255)
    var ci: String? = null,

    @Column(name = "name", length = 255)
    var name: String? = null,

    @Column(name = "description", columnDefinition = "TEXT")
    var description: String? = null,

    @Column(name = "status", length = 255)
    var status: String? = null,

    @Column(name = "department_owner", length = 255)
    var departmentOwner: String? = null,

    @Column(name = "owner", length = 255)
    var owner: String? = null,

    @Column(name = "department_dit", length = 255)
    var departmentDit: String? = null,

    @Column(name = "owner_dit", length = 255)
    var ownerDit: String? = null,

    @Column(name = "is_agent")
    var isAgent: Boolean? = null,

    @Column(name = "maturity")
    var maturity: Int? = null,

    @Column(name = "criticality", length = 255)
    var criticality: String? = null,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "designer", columnDefinition = "JSONB")
    var designer: JsonNode? = null,

    @Column(name = "process_absent")
    var processAbsent: Boolean? = null,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "process", columnDefinition = "JSONB")
    var process: JsonNode? = null,

    @Column(name = "crossgoal", length = 255)
    var crossgoal: String? = null,

    @Column(name = "gigausage", length = 255)
    var gigausage: String? = null,

    @Column(name = "certificate_giga_number", length = 255)
    var certificateGigaNumber: String? = null,

    @Column(name = "module_control_object_id")
    var moduleControlObjectId: UUID? = null,

    @Column(name = "fp_control_object_id")
    var fpControlObjectId: UUID? = null,

    @Column(name = "cafo_link_id")
    var cafoLinkId: UUID? = null,

    @Column(name = "g1_llm_usage")
    var g1LlmUsage: Boolean? = null,

    @Column(name = "g2_external_sources")
    var g2ExternalSources: Boolean? = null,

    @Column(name = "g3_tools_select")
    var g3ToolsSelect: Boolean? = null,

    @Column(name = "g4_agent_cycle")
    var g4AgentCycle: Boolean? = null,

    @Column(name = "g5_reproducibility")
    var g5Reproducibility: Boolean? = null,

    @Column(name = "is_use_assistant")
    var isUseAssistant: Boolean? = null,

    @Column(name = "validation")
    var validation: Boolean? = null,

    @Column(name = "risk_assessment")
    var riskAssessment: Boolean? = null,

    @Column(name = "link_test_baskets", columnDefinition = "TEXT")
    var linkTestBaskets: String? = null,

    @Column(name = "link_training_baskets", columnDefinition = "TEXT")
    var linkTrainingBaskets: String? = null,

    @Column(name = "link_validation_baskets", columnDefinition = "TEXT")
    var linkValidationBaskets: String? = null,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "ekou", columnDefinition = "JSONB")
    var ekou: JsonNode? = null,

    @Column(name = "certificate_giga_period", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var certificateGigaPeriod: OffsetDateTime? = null,

    @Column(name = "degree_significance", length = 255)
    var degreeSignificance: String? = null

)

================================================================================================
ФАЙЛ 07   src/main/kotlin/ru/sber/prm/entity/meta/MetaControlObjectStateEntity.kt
================================================================================================

package ru.sber.prm.entity.meta

import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.Id
import jakarta.persistence.Table
import org.hibernate.annotations.JdbcTypeCode
import org.hibernate.type.SqlTypes
import tools.jackson.databind.JsonNode
import java.time.OffsetDateTime
import java.util.*

/** Хранит последнее принятое состояние без полей К2. */
@Entity
@Table(name = "meta_control_object_state")
open class MetaControlObjectStateEntity(

    @Id
    @Column(name = "guid", nullable = false)
    var guid: UUID,

    @Column(name = "date_last_change", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateLastChange: OffsetDateTime,

    @Column(name = "received_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var receivedAt: OffsetDateTime,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "raw_payload", nullable = false, columnDefinition = "JSONB")
    var rawPayload: JsonNode,

    @Column(name = "kafka_id")
    var kafkaId: Long? = null,

    @Column(name = "timestamp_column")
    var timestampColumn: Long? = null,

    @Column(name = "code", columnDefinition = "TEXT")
    var code: String? = null,

    @Column(name = "short_name", columnDefinition = "TEXT")
    var shortName: String? = null,

    @Column(name = "full_name", columnDefinition = "TEXT")
    var fullName: String? = null,

    @Column(name = "nickname", columnDefinition = "TEXT")
    var nickname: String? = null,

    @Column(name = "short_description", columnDefinition = "TEXT")
    var shortDescription: String? = null,

    @Column(name = "cloud_ready", columnDefinition = "TEXT")
    var cloudReady: String? = null,

    @Column(name = "platform_ready", columnDefinition = "TEXT")
    var platformReady: String? = null,

    @Column(name = "released_in_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInOperationDate: OffsetDateTime? = null,

    @Column(name = "service_desk_id", columnDefinition = "TEXT")
    var serviceDeskId: String? = null,

    @Column(name = "status", columnDefinition = "TEXT")
    var status: String? = null,

    @Column(name = "system_criticality", columnDefinition = "TEXT")
    var systemCriticality: String? = null,

    @Column(name = "criticality_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var criticalityDate: OffsetDateTime? = null,

    @Column(name = "criticality_link", columnDefinition = "TEXT")
    var criticalityLink: String? = null,

    @Column(name = "criticality_removal_basis", columnDefinition = "TEXT")
    var criticalityRemovalBasis: String? = null,

    @Column(name = "target_status", columnDefinition = "TEXT")
    var targetStatus: String? = null,

    @Column(name = "parent_id")
    var parentId: UUID? = null,

    @Column(name = "system_type", columnDefinition = "TEXT")
    var systemType: String? = null,

    @Column(name = "received_data_confidential_level", columnDefinition = "TEXT")
    var receivedDataConfidentialLevel: String? = null,

    @Column(name = "received_data_integrity_level", columnDefinition = "TEXT")
    var receivedDataIntegrityLevel: String? = null,

    @Column(name = "date_decommissioning", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateDecommissioning: OffsetDateTime? = null,

    @Column(name = "author_last_change", columnDefinition = "TEXT")
    var authorLastChange: String? = null,

    @Column(name = "location", columnDefinition = "TEXT")
    var location: String? = null,

    @Column(name = "department_owner", columnDefinition = "TEXT")
    var departmentOwner: String? = null,

    @Column(name = "department_owner_name", columnDefinition = "TEXT")
    var departmentOwnerName: String? = null,

    @Column(name = "department_owner_code", columnDefinition = "TEXT")
    var departmentOwnerCode: String? = null,

    @Column(name = "tribe_owner", columnDefinition = "TEXT")
    var tribeOwner: String? = null,

    @Column(name = "tribe_owner_name", columnDefinition = "TEXT")
    var tribeOwnerName: String? = null,

    @Column(name = "id_app", columnDefinition = "TEXT")
    var idApp: String? = null,

    @Column(name = "date_create", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateCreate: OffsetDateTime? = null,

    @Column(name = "author_create", columnDefinition = "TEXT")
    var authorCreate: String? = null,

    @Column(name = "date_planned_decommissioning", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var datePlannedDecommissioning: OffsetDateTime? = null,

    @Column(name = "released_in_pilot_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInPilotOperationDate: OffsetDateTime? = null,

    @Column(name = "released_in_production_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInProductionOperationDate: OffsetDateTime? = null,

    @Column(name = "released_in_archive_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInArchiveOperationDate: OffsetDateTime? = null,

    @Column(name = "it_service")
    var itService: Boolean? = null,

    @Column(name = "is_out")
    var isOut: Boolean? = null,

    @Column(name = "transformation_strategy", columnDefinition = "TEXT")
    var transformationStrategy: String? = null,

    @Column(name = "target_status_new", columnDefinition = "TEXT")
    var targetStatusNew: String? = null,

    @Column(name = "special_purposes", columnDefinition = "TEXT")
    var specialPurposes: String? = null,

    @Column(name = "number_arch_meeting", columnDefinition = "TEXT")
    var numberArchMeeting: String? = null,

    @Column(name = "date_arch_meeting", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateArchMeeting: OffsetDateTime? = null,

    @Column(name = "planned_category_kii", columnDefinition = "TEXT")
    var plannedCategoryKii: String? = null,

    @Column(name = "date_planned_category_kii", columnDefinition = "TEXT")
    var datePlannedCategoryKii: String? = null,

    @Column(name = "fact_category_kii", columnDefinition = "TEXT")
    var factCategoryKii: String? = null,

    @Column(name = "date_fact_category_kii", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateFactCategoryKii: OffsetDateTime? = null,

    @Column(name = "forbidden_arch_status")
    var forbiddenArchStatus: Boolean? = null,

    @Column(name = "forbidden_update")
    var forbiddenUpdate: Boolean? = null,

    @Column(name = "forbidden_update_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var forbiddenUpdateDate: OffsetDateTime? = null,

    @Column(name = "capability_guid", columnDefinition = "TEXT")
    var capabilityGuid: String? = null,

    @Column(name = "tag", columnDefinition = "TEXT")
    var tag: String? = null,

    @Column(name = "dictionary_platform_guid", columnDefinition = "TEXT")
    var dictionaryPlatformGuid: String? = null,

    @Column(name = "ecosystem_guid", columnDefinition = "TEXT")
    var ecosystemGuid: String? = null,

    @Column(name = "planning_date_complete_migration_l2p", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var planningDateCompleteMigrationL2p: OffsetDateTime? = null,

    @Column(name = "date_complete_migration_l2p", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateCompleteMigrationL2p: OffsetDateTime? = null,

    @Column(name = "functional_transformation", columnDefinition = "TEXT")
    var functionalTransformation: String? = null,

    @Column(name = "target_readiness_solution_guid", columnDefinition = "TEXT")
    var targetReadinessSolutionGuid: String? = null,

    @Column(name = "development_restrictions", columnDefinition = "TEXT")
    var developmentRestrictions: String? = null,

    @Column(name = "integration_component")
    var integrationComponent: Boolean? = null,

    @Column(name = "ck_classification_ids", columnDefinition = "TEXT")
    var ckClassificationIds: String? = null,

    @Column(name = "ck_optional_classification_ids", columnDefinition = "TEXT")
    var ckOptionalClassificationIds: String? = null,

    @Column(name = "responsible", columnDefinition = "TEXT")
    var responsible: String? = null,

    @Column(name = "contains_critical_data")
    var containsCriticalData: Boolean? = null,

    @Column(name = "need_approval_security_expert")
    var needApprovalSecurityExpert: Boolean? = null,

    @Column(name = "not_need_approval_security_expert_reason", columnDefinition = "TEXT")
    var notNeedApprovalSecurityExpertReason: String? = null,

    @Column(name = "ai_technologies")
    var aiTechnologies: Boolean? = null,

    @Column(name = "is_reusable")
    var isReusable: Boolean? = null,

    @Column(name = "release_name_trial", columnDefinition = "TEXT")
    var releaseNameTrial: String? = null,

    @Column(name = "release_url_trial", columnDefinition = "TEXT")
    var releaseUrlTrial: String? = null,

    @Column(name = "release_name_production", columnDefinition = "TEXT")
    var releaseNameProduction: String? = null,

    @Column(name = "release_url_production", columnDefinition = "TEXT")
    var releaseUrlProduction: String? = null,

    @Column(name = "creation_way", columnDefinition = "TEXT")
    var creationWay: String? = null,

    @Column(name = "update_method", columnDefinition = "TEXT")
    var updateMethod: String? = null,

    @Column(name = "creation_initiator", columnDefinition = "TEXT")
    var creationInitiator: String? = null,

    @Column(name = "author_creator", columnDefinition = "TEXT")
    var authorCreator: String? = null

)

================================================================================================
ФАЙЛ 08   src/main/kotlin/ru/sber/prm/entity/meta/MetaNsiValueEntity.kt
================================================================================================

package ru.sber.prm.entity.meta

import jakarta.persistence.Column
import jakarta.persistence.EmbeddedId
import jakarta.persistence.Entity
import jakarta.persistence.Table
import java.time.OffsetDateTime

/**
 * Актуальное значение справочника META НСИ.
 */
@Entity
@Table(name = "meta_nsi_value")
class MetaNsiValueEntity(

    @EmbeddedId
    var id: MetaNsiValueId,

    @Column(name = "is_active", nullable = false)
    var isActive: Boolean,

    @Column(name = "updated_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var updatedAt: OffsetDateTime,

    @Column(name = "name", length = 1000)
    var name: String? = null,

    @Column(name = "source_changed_at", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var sourceChangedAt: OffsetDateTime? = null

)

================================================================================================
ФАЙЛ 09   src/main/kotlin/ru/sber/prm/entity/meta/MetaNsiValueId.kt
================================================================================================

package ru.sber.prm.entity.meta

import jakarta.persistence.Column
import jakarta.persistence.Embeddable
import java.io.Serializable

/** Составной идентификатор значения НСИ. */
@Embeddable
data class MetaNsiValueId(
    @Column(name = "directory", nullable = false, length = 255)
    var directory: String = "",
    @Column(name = "value", nullable = false, length = 255)
    var value: String = ""
) : Serializable

================================================================================================
ФАЙЛ 10   src/main/kotlin/ru/sber/prm/mapper/meta/MetaPayloadMapper.kt
================================================================================================

package ru.sber.prm.mapper.meta

import org.springframework.stereotype.Component
import ru.sber.prm.dto.meta.EdasControlObjectDto
import ru.sber.prm.dto.meta.MetaAiAgentDto
import ru.sber.prm.dto.meta.MetaNsiItemDto
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.service.meta.MetaSnapshotSanitizer
import ru.sber.prm.utils.Metadata.ErrorMessages.META_INVALID_PAYLOAD
import tools.jackson.core.JacksonException
import tools.jackson.databind.JsonNode
import tools.jackson.databind.ObjectMapper
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime

/** Преобразует входящие сообщения в DTO и снимки без полей К2. */
@Component
class MetaPayloadMapper(
    private val objectMapper: ObjectMapper,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /** Преобразует исходный JSON ИИ-агента в DTO. */
    fun mapAiAgent(payload: ObjectNode): MetaAiAgentDto =
        map(payload, MetaAiAgentDto::class.java)

    /** Преобразует исходный JSON объекта управления EDAS в DTO. */
    fun mapControlObject(payload: ObjectNode): EdasControlObjectDto =
        map(payload, EdasControlObjectDto::class.java)

    /** Преобразует исходный JSON элемента НСИ в DTO. */
    fun mapNsiItem(payload: ObjectNode): MetaNsiItemDto =
        map(payload, MetaNsiItemDto::class.java)

    /** Формирует полное актуальное состояние ИИ-агента META. */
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
            rawPayload = MetaSnapshotSanitizer.sanitizeAgent(payload),
            ci = dto.ci,
            name = dto.name,
            description = dto.description,
            status = dto.status,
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
            ekou = dto.ekou.asNullableJson(),
            certificateGigaPeriod = dto.certificateGigaPeriod,
            degreeSignificance = dto.degreeSignificance
        )

    /** Формирует полное актуальное состояние объекта управления EDAS. */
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
            rawPayload = MetaSnapshotSanitizer.sanitizeControlObject(payload),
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
            releaseNameTrial = dto.releaseNameTrial,
            releaseUrlTrial = dto.releaseUrlTrial,
            releaseNameProduction = dto.releaseNameProduction,
            releaseUrlProduction = dto.releaseUrlProduction,
            creationWay = dto.creationWay,
            updateMethod = dto.updateMethod,
            creationInitiator = dto.creationInitiator,
            authorCreator = dto.authorCreator
        )

    /** Формирует актуальное значение справочника META НСИ. */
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

    /** Преобразует maturity в целочисленное значение. */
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

    /** Преобразует JSON null в Kotlin null. */
    private fun JsonNode?.asNullableJson(): JsonNode? =
        this?.takeUnless { it.isNull }

    /** Преобразует исходный JSON сообщения в соответствующий DTO. */
    private fun <T> map(payload: ObjectNode, type: Class<T>): T {
        return try {
            objectMapper.treeToValue<T>(payload, type)
        } catch (_: JacksonException) {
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
            )
        }
    }
}

================================================================================================
ФАЙЛ 11   src/main/kotlin/ru/sber/prm/repository/InitiativeMetaAiObjectRepository.kt
================================================================================================

package ru.sber.prm.repository

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import java.util.*

/**
 * Доступ к связанным AI-объектам инициативы и их КЭ.
 */
@Repository
interface InitiativeMetaAiObjectRepository : JpaRepository<InitiativeMetaAiObjectEntity, Long> {

    @Query("""
        SELECT obj FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId AND obj.id = :objectId AND obj.isActive = true
    """)
    fun findActiveObject(@Param("initiativeId") initiativeId: Long, @Param("objectId") objectId: Long): InitiativeMetaAiObjectEntity?

    @Query("""
        SELECT DISTINCT obj.initiative.id FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.isActive = true AND obj.metaAgentGuid IS NULL AND obj.syncStatus = :status
        ORDER BY obj.initiative.id
    """)
    fun findLocalInitiativeIdsByStatus(
        @Param("status") status: ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
    ): List<Long>

    /**
     * Возвращает активные значения КЭ инициативы для отображения в карточке.
     */
    @Query("""
        SELECT DISTINCT obj.ciSolution
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
          AND obj.isActive = true
          AND obj.ciSolution IS NOT NULL
          AND TRIM(obj.ciSolution) <> ''
        ORDER BY obj.ciSolution
    """)
    fun findActiveCiSolutionValuesByInitiativeId(@Param("initiativeId") initiativeId: Long): List<String>

    /**
     * Возвращает все связанные объекты инициативы с заполненным КЭ, включая деактивированные.
     */
    @Query("""
    SELECT obj
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id = :initiativeId
      AND obj.ciSolution IS NOT NULL
""")
    fun findAllWithCiSolutionByInitiativeId(@Param("initiativeId") initiativeId: Long): List<InitiativeMetaAiObjectEntity>

    /**
     * Пакетно загружает существующие объекты для предварительного сравнения
     * с данными Excel.
     *
     * Включает неактивные записи, поскольку они могут требовать восстановления.
     */
    @Query("""
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id IN :initiativeIds
          AND obj.ciSolution IN :ciSolutions
    """)
    fun findExistingForImport(
        @Param("initiativeIds") initiativeIds: Collection<Long>,
        @Param("ciSolutions") ciSolutions: Collection<String>
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает активные AI-объекты указанной инициативы по её CROSSGOAL.
     *
     * В выборку входят объекты с незаполненными дополнительными сведениями.
     */
    @Query("""
    SELECT obj
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id = :initiativeId
      AND obj.crossgoal = :crossgoal
      AND obj.isActive = true
    ORDER BY obj.id ASC
""")
    fun findActiveByInitiativeIdAndCrossgoal(
        @Param("initiativeId") initiativeId: Long,
        @Param("crossgoal") crossgoal: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает ID CROSSGOAL-инициатив на применимых стадиях,
     * у которых отсутствует хотя бы один активный AI-объект.
     *
     * Проверка выполняется одним запросом для набора инициатив.
     */
    @Query(
        value = """
            SELECT agent.id
            FROM ai_agent agent
            INNER JOIN status current_status
                ON current_status.id = agent.agent_status_id
            WHERE agent.id IN (:initiativeIds)
              AND current_status.code IN (:applicableStatusCodes)
              AND EXISTS (
                  SELECT 1
                  FROM jira_issue jira
                  WHERE jira.agent_id = agent.id
                    AND LOWER(jira.project) = LOWER(:crossgoalProject)
                    AND LOWER(jira.type) = 'initiative'
                    AND NULLIF(BTRIM(jira.jira_key), '') IS NOT NULL
              )
              AND NOT EXISTS (
                  SELECT 1
                  FROM initiative_meta_ai_object ai_object
                  WHERE ai_object.initiative_id = agent.id
                    AND ai_object.is_active IS TRUE
              )
        """,
        nativeQuery = true
    )
    fun findInitiativeIdsWithoutActiveAiObjects(
        @Param("initiativeIds") initiativeIds: Collection<Long>,
        @Param("applicableStatusCodes") applicableStatusCodes: Collection<String>,
        @Param("crossgoalProject") crossgoalProject: String
    ): List<Long>

    /**
     * Получает активные КЭ инициатив для выгрузки портфеля.
     */
    @Query("""
    SELECT DISTINCT
        obj.initiative.id AS initiativeId,
        obj.ciSolution AS ciSolution
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id IN :initiativeIds
      AND obj.isActive = true
      AND obj.ciSolution IS NOT NULL
      AND TRIM(obj.ciSolution) <> ''
    ORDER BY obj.initiative.id, obj.ciSolution
    """)
    fun findActiveCiSolutionsForExport(
        @Param("initiativeIds") initiativeIds: Collection<Long>
    ): List<InitiativeCiSolutionExportProjection>

    interface InitiativeCiSolutionExportProjection {
        val initiativeId: Long
        val ciSolution: String
    }

    /**
     * Возвращает все связи с указанным ИИ-агентом META,
     * включая ранее деактивированные.
     *
     * Используется при обновлении агента и изменении CROSSGOAL.
     */
    fun findAllByMetaAgentGuid(
        metaAgentGuid: UUID
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает идентификаторы инициатив, с которыми связан ИИ-агент META.
     *
     * Используется для блокировки инициатив перед изменением связей.
     */
    @Query(
        """
        SELECT DISTINCT obj.initiative.id
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.metaAgentGuid = :metaAgentGuid
        """
    )
    fun findInitiativeIdsByMetaAgentGuid(
        @Param("metaAgentGuid") metaAgentGuid: UUID
    ): List<Long>

    /**
     * Возвращает локальные записи инициативы с указанным КЭ,
     * которые ещё не связаны с ИИ-агентом META.
     *
     * Включает активные и деактивированные записи.
     */
    @Query(
        """
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.ciSolution = :ciSolution
        AND obj.metaAgentGuid IS NULL
        """
    )
    fun findLocalObjectsByCiSolution(
        @Param("initiativeId") initiativeId: Long,
        @Param("ciSolution") ciSolution: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает действующие связи инициативы с указанным КЭ,
     * независимо от наличия связи с ИИ-агентом META.
     *
     * Используется для пересчёта неоднозначного сопоставления,
     * когда одному КЭ соответствуют несколько ИИ-агентов.
     */
    @Query(
        """
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.ciSolution = :ciSolution
        AND obj.isActive = true
        ORDER BY obj.id ASC
        """
    )
    fun findActiveByInitiativeIdAndCiSolution(
        @Param("initiativeId") initiativeId: Long,
        @Param("ciSolution") ciSolution: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает связи инициативы с указанным КЭ, включая деактивированные.
     *
     * Активные записи возвращаются первыми.
     */
    @Query(
        """
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.ciSolution = :ciSolution
        ORDER BY obj.isActive DESC, obj.id ASC
        """
    )
    fun findByInitiativeIdAndCiSolution(
        @Param("initiativeId") initiativeId: Long,
        @Param("ciSolution") ciSolution: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает ИИ-агентов META, связанных с инициативой действующими связями.
     */
    @Query(
        """
        SELECT DISTINCT obj.metaAgentGuid
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.isActive = true
        AND obj.metaAgentGuid IS NOT NULL
        """
    )
    fun findActiveMetaAgentGuidsByInitiativeId(
        @Param("initiativeId") initiativeId: Long
    ): List<UUID>

    /**
     * Все действующие строки инициативы независимо от сохранённого CROSSGOAL.
     */
    @Query(
        """
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.isActive = true
        ORDER BY obj.id
        """
    )
    fun findActiveByInitiativeId(@Param("initiativeId") initiativeId: Long): List<InitiativeMetaAiObjectEntity>

    /**
     * Ручные строки, для которых изменение EDAS может изменить отображаемые данные.
     */
    @Query(
        """
        SELECT DISTINCT obj.initiative.id
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.isActive = true
        AND obj.metaAgentGuid IS NULL
        AND obj.ciSolution IN :ciSolutions
        """
    )
    fun findActiveLocalInitiativeIdsByCiSolutions(
        @Param("ciSolutions") ciSolutions: Set<String>
    ): List<Long>

    /**
     * Возвращает действующие связи для указанного набора инициатив.
     *
     * Используется при формировании снимка пользовательских данных
     * до и после автоматической синхронизации.
     */
    @Query(
        """
    SELECT relation
    FROM InitiativeMetaAiObjectEntity relation
    WHERE relation.initiative.id IN :initiativeIds
      AND relation.isActive = true
    """
    )
    fun findActiveByInitiativeIds(
        @Param("initiativeIds") initiativeIds: Collection<Long>
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает идентификаторы инициатив, в которых используется
     * указанное значение справочника META НСИ.
     *
     * Для связанного агента объект управления определяется по GUID.
     * Для самостоятельного локального КЭ объект управления
     * учитывается только при единственном совпадении по КЭ.
     */
    @Query(
        """
    SELECT DISTINCT relation.initiative.id
    FROM InitiativeMetaAiObjectEntity relation
    WHERE relation.isActive = true
      AND (
          EXISTS (
              SELECT agent.metaAgentGuid
              FROM MetaAiAgentStateEntity agent
              WHERE agent.metaAgentGuid = relation.metaAgentGuid
                AND (
                    (:directory = 'ai_agent_status'
                        AND agent.status = :value)
                    OR
                    (:directory = 'as_criticality_type'
                        AND agent.criticality = :value)
                )
          )
          OR (
              :directory = 'as_status_type'
              AND EXISTS (
                  SELECT controlObject.guid
                  FROM MetaControlObjectStateEntity controlObject
                  WHERE controlObject.status = :value
                    AND (
                        (
                            relation.metaAgentGuid IS NOT NULL
                            AND EXISTS (
                                SELECT agent.metaAgentGuid
                                FROM MetaAiAgentStateEntity agent
                                WHERE agent.metaAgentGuid = relation.metaAgentGuid
                                  AND agent.moduleControlObjectId = controlObject.guid
                            )
                        )
                        OR (
                            relation.metaAgentGuid IS NULL
                            AND controlObject.serviceDeskId = relation.ciSolution
                            AND (
                                SELECT COUNT(otherControlObject.guid)
                                FROM MetaControlObjectStateEntity otherControlObject
                                WHERE otherControlObject.serviceDeskId = relation.ciSolution
                            ) = 1
                        )
                    )
              )
          )
      )
    """
    )
    fun findActiveInitiativeIdsByNsiValue(
        @Param("directory") directory: String,
        @Param("value") value: String
    ): List<Long>
}

================================================================================================
ФАЙЛ 12   src/main/kotlin/ru/sber/prm/repository/meta/MetaAiAgentStateRepository.kt
================================================================================================

package ru.sber.prm.repository.meta

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import java.util.UUID

interface MetaAiAgentStateRepository : JpaRepository<MetaAiAgentStateEntity, UUID> {
    fun findAllByModuleControlObjectId(moduleControlObjectId: UUID): List<MetaAiAgentStateEntity>

    @Query("SELECT a FROM MetaAiAgentStateEntity a WHERE UPPER(TRIM(a.crossgoal)) = :key")
    fun findAllByCrossgoal(@Param("key") key: String): List<MetaAiAgentStateEntity>
}

================================================================================================
ФАЙЛ 13   src/main/kotlin/ru/sber/prm/repository/meta/MetaCandidateRepository.kt
================================================================================================

package ru.sber.prm.repository.meta

import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.Repository
import org.springframework.data.repository.query.Param
import ru.sber.prm.entity.AIAgentEntity

/** Предварительный отбор. Полный ключ проверяется в MetaInitiativeLookupService. */
interface MetaCandidateRepository : Repository<AIAgentEntity, Long> {

    @Query("""
        SELECT DISTINCT a.id FROM AIAgentEntity a
        WHERE a.disabled = false AND (
            UPPER(a.agentJiraUrl) LIKE CONCAT('%', :key, '%')
            OR EXISTS (
                SELECT j.id FROM JiraIssueEntity j
                WHERE j.agent.id = a.id AND LOWER(j.project) = 'crossgoal'
                  AND LOWER(j.type) = 'initiative' AND UPPER(TRIM(j.jiraKey)) = :key
            )
        )
    """)
    fun findEnabledIds(@Param("key") key: String): List<Long>
}

================================================================================================
ФАЙЛ 14   src/main/kotlin/ru/sber/prm/repository/meta/MetaControlObjectStateRepository.kt
================================================================================================

package ru.sber.prm.repository.meta

import org.springframework.data.jpa.repository.JpaRepository
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import java.util.UUID

interface MetaControlObjectStateRepository : JpaRepository<MetaControlObjectStateEntity, UUID> {
    fun findAllByServiceDeskIdIn(ids: Collection<String>): List<MetaControlObjectStateEntity>
}

================================================================================================
ФАЙЛ 15   src/main/kotlin/ru/sber/prm/repository/meta/MetaNsiValueRepository.kt
================================================================================================

package ru.sber.prm.repository.meta

import org.springframework.data.jpa.repository.JpaRepository
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId

interface MetaNsiValueRepository : JpaRepository<MetaNsiValueEntity, MetaNsiValueId>

================================================================================================
ФАЙЛ 16   src/main/kotlin/ru/sber/prm/service/aiagent/CiSolutionsUpdater.kt
================================================================================================

package ru.sber.prm.service.aiagent

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.auth.UserInfoProvider
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.meta.MetaSnapshotLockService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import java.time.LocalDateTime

/** Заменяет только редактируемый набор локальных КЭ (UC-4, BE 15, 18, 26). */
@Service
class CiSolutionsUpdater(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val userInfoProvider: UserInfoProvider
) {

    /** Синхронизирует редактируемый набор локальных КЭ инициативы. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun updateCiSolutions(agent: AIAgentEntity, rawValue: Any?) {
        if (rawValue == null) return

        val requested = parseCiSolutions(rawValue)
        metaSnapshotLockService.lockSynchronization()

        // При явном повторном добавлении восстанавливаем прежнюю локальную строку.
        val rows = initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(agent.id)

        val activeRows = initiativeMetaAiObjectRepository.findActiveByInitiativeId(agent.id)

        val protectedValues = activeRows
            .filter { it.metaAgentGuid != null || it.source == InitiativeMetaAiObjectSource.META_SYNC }
            .flatMap { listOfNotNull(it.ciSolution, it.manualCiSolution) }
            .toSet()

        val editable = activeRows.filter {
            it.metaAgentGuid == null && it.source != InitiativeMetaAiObjectSource.META_SYNC
        }

        val current = editable.mapNotNull { it.ciSolution }.toSet()

        // Если свободная строка существует при нескольких агентах с тем же КЭ,
        // её можно оставить или удалить. Новую локальную строку для уже
        // защищённого КЭ не создаём.
        val desired = requested.filter { it in current || it !in protectedValues }.toSet()

        if (current == desired) return

        val userId = userInfoProvider.currentUser().id.toString()

        deactivateRemoved(editable, desired, userId)
        restoreOrCreate(agent, rows, desired - current, userId)
        synchronizeAfterPatch(agent.id)
    }

    private fun parseCiSolutions(rawValue: Any): Set<String> {
        val values = rawValue as? Collection<*> ?: invalidValue()

        return values.mapNotNull { value ->
            val text = when (value) {
                is String -> value
                is Number -> value.toString()
                else -> invalidValue()
            }.trim()

            text.takeIf { it.isNotEmpty() }
        }.toSet()
    }

    private fun deactivateRemoved(editable: List<InitiativeMetaAiObjectEntity>, desired: Set<String>, userId: String) {
        val removed = editable.filter { it.ciSolution !in desired }

        removed.forEach {
            it.isActive = false
            it.updatedBy = userId
            it.updatedAt = LocalDateTime.now()
        }

        initiativeMetaAiObjectRepository.flush()
    }

    private fun restoreOrCreate(agent: AIAgentEntity, rows: List<InitiativeMetaAiObjectEntity>, added: Set<String>, userId: String) {
        val localStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC

        for (ci in added) {
            val inactive = rows
                .filter {
                    !it.isActive &&
                            it.metaAgentGuid == null &&
                            it.source != InitiativeMetaAiObjectSource.META_SYNC &&
                            it.ciSolution == ci
                }
                .minByOrNull { it.id }

            if (inactive != null) {
                inactive.isActive = true
                inactive.manualCiSolution = ci
                inactive.crossgoal = null
                inactive.syncStatus = localStatus
                inactive.updatedBy = userId
                inactive.updatedAt = LocalDateTime.now()
            } else {
                initiativeMetaAiObjectRepository.save(
                    InitiativeMetaAiObjectEntity(
                        initiative = agent,
                        crossgoal = null,
                        ciSolution = ci,
                        manualCiSolution = ci,
                        source = InitiativeMetaAiObjectSource.MANUAL,
                        isActive = true,
                        syncStatus = localStatus,
                        createdBy = userId,
                        updatedBy = userId,
                        updatedAt = LocalDateTime.now()
                    )
                )
            }
        }

        initiativeMetaAiObjectRepository.flush()
    }

    /** Сравнивает только автоматические изменения после применения ручного набора. */
    private fun synchronizeAfterPatch(initiativeId: Long) {
        val keys = setOfNotNull(metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(initiativeId))
        val scope = metaAiObjectSynchronizationService.affectedByInitiative(initiativeId, keys)
        val before = metaAiObjectsHistoryService.captureVisibleState(scope)
        metaAiObjectSynchronizationService.synchronizeByInitiative(initiativeId, keys)
        metaAiObjectsHistoryService.writeMetaSyncEvents(before, scope)
    }

    /** Не допускает частичного изменения при некорректном типе входного значения. */
    private fun invalidValue(): Nothing = throw AiBadRequestException(
        errorCode = IncorrectInputValue,
        message = IncorrectInputValue
    )
}

================================================================================================
ФАЙЛ 17   src/main/kotlin/ru/sber/prm/service/meta/MetaAiAgentService.kt
================================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.meta.MetaAiAgentDto
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/** Сохраняет состояние агента и пересчитывает его связь. */
@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /** Принимает только новую версию и записывает итоговые изменения в той же транзакции. */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val sanitizedPayload = MetaSnapshotSanitizer.sanitizeAgent(payload)
        val aiAgent = metaPayloadMapper.mapAiAgent(sanitizedPayload)

        validate(aiAgent)

        val metaAgentGuid = requireNotNull(aiAgent.id)

        val sourceChangedAt = MetaSnapshotVersionPolicy.normalize(requireNotNull(aiAgent.dateLastChange))

        metaSnapshotLockService.lockSynchronization()
        metaSnapshotLockService.lock(namespace = "meta_ai_agent_state", objectKey = metaAgentGuid.toString())

        val existingState = metaAiAgentStateRepository.findById(metaAgentGuid).orElse(null)

        if (existingState != null) {
            val sameContent = existingState.rawPayload == sanitizedPayload

            val shouldUpdate = MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "AI_AGENT",
                objectId = metaAgentGuid,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = sameContent
            )

            if (!shouldUpdate) return
        }

        val affectedInitiativeIds = metaAiObjectSynchronizationService.affectedByAi(metaAgentGuid, aiAgent.crossgoal)

        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        val state = metaPayloadMapper.toAiAgentState(
            dto = aiAgent,
            payload = sanitizedPayload,
            sourceChangedAt = sourceChangedAt,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaAiAgentStateRepository.saveAndFlush(state)

        metaAiObjectSynchronizationService.synchronizeByMetaAgentId(metaAgentGuid)

        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)

        log.info(
            "META AI agent state processed: id={}, crossgoal={}, version={}, operation={}",
            metaAgentGuid,
            state.crossgoal,
            sourceChangedAt,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    private fun validate(aiAgent: MetaAiAgentDto) {
        val missingField = when {
            aiAgent.id == null -> "id"
            aiAgent.dateLastChange == null -> "date_last_change"
            else -> return
        }

        val operationDetails = "Валидация сообщения ИИ-агента META"

        val errorMessage = MessageFormat.format(messageProvider[META_REQUIRED_FIELD], "META AI Agent", missingField)

        log.logError(operationDetails = operationDetails, errorMessage = errorMessage)

        throw AiBadRequestException(errorCode = META_REQUIRED_FIELD, message = errorMessage, operationDetails = operationDetails)
    }
}

================================================================================================
ФАЙЛ 18   src/main/kotlin/ru/sber/prm/service/meta/MetaAiObjectCrossgoalResolver.kt
================================================================================================

package ru.sber.prm.service.meta

import java.net.URI
import java.util.Locale

/** Определяет ключ инициативы по Jira или ссылке. */
object MetaAiObjectCrossgoalResolver {

    private val keyPattern = Regex("""^(CROSSGOAL|CROSSGOALD)-\d+$""")

    private val browsePattern = Regex("""/browse/([^/?#]+)(?:[/?#]|$)""", RegexOption.IGNORE_CASE)

    /** Возвращает эффективный ключ инициативы. */
    fun resolve(jiraKeys: Set<String>, agentJiraUrl: String?): String? {
        val validKeys = jiraKeys.mapNotNull(::normalize).toSet()

        if (validKeys.size > 1) return null

        return validKeys.singleOrNull() ?: extractKeyFromUrl(agentJiraUrl)
    }

    /** Принимает целый ключ либо сегмент задачи стандартного Jira URL. */
    fun extractKeyFromUrl(agentJiraUrl: String?): String? {
        val value = agentJiraUrl?.trim() ?: return null

        normalize(value)?.let { return it }

        val uri = runCatching { URI(value) }.getOrNull() ?: return null

        if (uri.scheme?.lowercase() !in setOf("http", "https") || uri.host == null) return null

        return normalize(browsePattern.find(uri.path.orEmpty())?.groupValues?.get(1))
    }

    /** Приводит ключ задачи к единому написанию. */
    fun normalize(key: String?): String? = key?.trim()?.uppercase(Locale.ROOT)
        ?.takeIf { keyPattern.matches(it) }
}

================================================================================================
ФАЙЛ 19   src/main/kotlin/ru/sber/prm/service/meta/MetaAiObjectSynchronizationService.kt
================================================================================================

package ru.sber.prm.service.meta

import java.util.UUID
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.synchronization.MetaAiObjectRelationService
import ru.sber.prm.service.meta.synchronization.MetaInitiativeLookupService
import ru.sber.prm.service.meta.synchronization.MetaLocalObjectReconciliationService

/** Управляет синхронизацией связей внутри транзакции вызывающего сервиса. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectSynchronizationService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val initiativeLookup: MetaInitiativeLookupService,
    private val affectedInitiatives: MetaAffectedInitiativesService,
    private val relationService: MetaAiObjectRelationService,
    private val reconciliationService: MetaLocalObjectReconciliationService
) {

    /** Разрешает отвязку только после принятия новой версии агента. */
    fun synchronizeByMetaAgentId(metaAgentGuid: UUID): Set<Long> {
        metaSnapshotLockService.lockSynchronization()

        return synchronizeAgents(listOf(metaAgentGuid), allowDetach = true)
    }

    /** Обновляет агентов объекта EDAS с сохранением их инициатив. */
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID): Set<Long> =
        synchronizeByControlObjectGuid(controlObjectGuid, emptySet())

    /** Учитывает инициативы с локальным КЭ, даже если у модуля пока нет агента. */
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID, affectedInitiativeIds: Set<Long>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val agents = metaAiAgentStateRepository.findAllByModuleControlObjectId(controlObjectGuid)
        val guids = agents.map { it.metaAgentGuid }.distinct().sorted()
        return synchronizeAgents(guids, allowDetach = false, initialIds = affectedInitiativeIds)
    }

    /** Повторяет поиск по ключам после изменений в ПУЛЬТе. */
    fun synchronizeByCrossgoals(crossgoals: Set<String>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val guids = initiativeLookup.findAgentsByKeys(crossgoals)
        return synchronizeAgents(guids, allowDetach = false)
    }

    /** Пересчитывает связи инициативы после PATCH или изменения Jira. */
    fun synchronizeByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val activeGuids = initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(initiativeId)
        val currentKey = initiativeLookup.resolveEffectiveCrossgoal(initiativeId)
        val candidateGuids = initiativeLookup.findAgentsByKeys(crossgoals + listOfNotNull(currentKey))
        val guids = (activeGuids + candidateGuids).distinct().sorted()
        return synchronizeAgents(guids, allowDetach = false, initialIds = setOf(initiativeId))
    }

    /** Возвращает инициативы для сравнения до сохранения агента. */
    fun affectedByAi(guid: UUID, crossgoal: String?): Set<Long> = affectedInitiatives.findByAgent(guid, crossgoal)

    /** Возвращает инициативы для сравнения до сохранения EDAS. */
    fun affectedByEdas(guid: UUID, ciSolutions: Set<String>): Set<Long> = affectedInitiatives.findByControlObject(guid, ciSolutions)

    /** Учитывает действующие и потенциальные связи инициативы. */
    fun affectedByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> =
        affectedInitiatives.findByInitiative(initiativeId, crossgoals)

    /** Определяет ключ инициативы, в том числе вне транзакции синхронизации. */
    @Transactional(readOnly = true)
    fun resolveEffectiveCrossgoal(initiativeId: Long): String? = initiativeLookup.resolveEffectiveCrossgoal(initiativeId)

    /** Пересчитывает локальные строки после обработки всей группы агентов. */
    private fun synchronizeAgents(guids: List<UUID>, allowDetach: Boolean, initialIds: Set<Long> = emptySet()): Set<Long> {
        val affected = initialIds.toMutableSet()

        for (guid in guids) {
            synchronizeAgent(guid, allowDetach, affected)
        }
        reconciliationService.reconcileInitiatives(affected)
        return affected
    }

    private fun synchronizeAgent(guid: UUID, allowDetach: Boolean, affected: MutableSet<Long>) {
        val agent = metaAiAgentStateRepository.findById(guid).orElse(null) ?: return
        val key = MetaAiObjectCrossgoalResolver.normalize(agent.crossgoal)
        val relation = findActiveRelation(guid)

        if (relation != null) {
            val initiative = requireNotNull(relation.initiative)
            aiAgentRepository.findByIdForUpdate(initiative.id)
            affected.add(initiative.id)

            if (!allowDetach || (key != null && key == MetaAiObjectCrossgoalResolver.normalize(relation.crossgoal))) {
                relationService.updateRelation(relation, initiative, agent, requireNotNull(relation.crossgoal))
                return
            }

            relationService.releaseRelation(relation)
            initiativeMetaAiObjectRepository.flush()
        }

        val initiativeId = initiativeLookup.findInitiativeId(key) ?: return
        val initiative = aiAgentRepository.findByIdForUpdate(initiativeId)?.takeIf { it.disabled != true } ?: return
        affected.add(initiativeId)
        relationService.createAutomaticRelation(initiative, agent, requireNotNull(key))
    }

    private fun findActiveRelation(guid: UUID): InitiativeMetaAiObjectEntity? {
        val activeRelations = initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(guid).filter { it.isActive }
        check(activeRelations.size <= 1) { "Для GUID $guid найдено несколько активных связей" }
        return activeRelations.singleOrNull()
    }
}

================================================================================================
ФАЙЛ 20   src/main/kotlin/ru/sber/prm/service/meta/MetaControlObjectService.kt
================================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.meta.EdasControlObjectDto
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/** Обновляет объект EDAS и пересчитывает связи по старому и новому КЭ. */
@Service
class MetaControlObjectService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /** Принимает только новую версию и записывает итоговые изменения в той же транзакции. */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val sanitizedPayload = MetaSnapshotSanitizer.sanitizeControlObject(payload)
        val controlObject = metaPayloadMapper.mapControlObject(sanitizedPayload)

        validate(controlObject)

        val guid = requireNotNull(controlObject.guid)

        val version = MetaSnapshotVersionPolicy.normalize(requireNotNull(controlObject.dateLastChange))

        metaSnapshotLockService.lockSynchronization()
        metaSnapshotLockService.lock(namespace = "meta_control_object_state", objectKey = guid.toString())

        val existingState = metaControlObjectStateRepository.findById(guid).orElse(null)

        if (existingState != null && !MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "EDAS_CONTROL_OBJECT",
                objectId = guid,
                incomingVersion = version,
                storedVersion = existingState.dateLastChange,
                sameContent = existingState.rawPayload == sanitizedPayload
            )
        ) {
            return
        }

        val ciSolutions = listOfNotNull(existingState?.serviceDeskId, controlObject.serviceDeskId)
            .filter { it.isNotBlank() }
            .toSet()

        val affectedInitiativeIds = metaAiObjectSynchronizationService.affectedByEdas(guid, ciSolutions)

        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        val state = metaPayloadMapper.toControlObjectState(
            dto = controlObject,
            payload = sanitizedPayload,
            dateLastChange = version,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaControlObjectStateRepository.saveAndFlush(state)

        metaAiObjectSynchronizationService.synchronizeByControlObjectGuid(guid, affectedInitiativeIds)

        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)

        log.info(
            "EDAS control object state processed: guid={}, serviceDeskId={}, version={}, operation={}",
            guid,
            state.serviceDeskId,
            version,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    private fun validate(controlObject: EdasControlObjectDto) {
        val missingField = when {
            controlObject.guid == null -> "guid"
            controlObject.dateLastChange == null -> "date_last_change"
            else -> return
        }

        val operationDetails = "Валидация сообщения объекта управления EDAS"

        val errorMessage = MessageFormat.format(messageProvider[META_REQUIRED_FIELD], "EDAS", missingField)

        log.logError(operationDetails = operationDetails, errorMessage = errorMessage)

        throw AiBadRequestException(errorCode = META_REQUIRED_FIELD, message = errorMessage, operationDetails = operationDetails)
    }
}

================================================================================================
ФАЙЛ 21   src/main/kotlin/ru/sber/prm/service/meta/MetaNsiLookupService.kt
================================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.repository.meta.MetaNsiValueRepository

/** Загружает названия активных элементов НСИ для карточек объектов. */
@Service
class MetaNsiLookupService(
    private val metaNsiValueRepository: MetaNsiValueRepository
) {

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

================================================================================================
ФАЙЛ 22   src/main/kotlin/ru/sber/prm/service/meta/MetaNsiService.kt
================================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/** Сохраняет актуальные элементы трёх справочников НСИ. */
@Service
class MetaNsiService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaNsiValueRepository: MetaNsiValueRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /** Обновляет используемый справочник и историю затронутых инициатив. */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val directory = getDirectory(payload)

        if (directory !in MetaNsiLookupService.SUPPORTED_DIRECTORIES) {
            log.debug("Unsupported META NSI directory ignored: directory={}", directory)

            return
        }

        val item = metaPayloadMapper.mapNsiItem(payload)

        val ckId = item.ckId ?: missingField("ck_id")

        val id = MetaNsiValueId(directory = directory, value = ckId.toString())

        val incomingVersion = item.ctModify?.let { MetaSnapshotVersionPolicy.normalize(it) }

        val isActive = item.clDeleted != true && item.clActive == true

        metaSnapshotLockService.lockSynchronization()

        metaSnapshotLockService.lock(namespace = "meta_nsi_value", objectKey = "$directory:$ckId")

        val stored = metaNsiValueRepository.findById(id).orElse(null)

        if (stored != null) {
            val storedVersion = stored.sourceChangedAt

            // Если версии нет, нельзя доказать, что событие новее.
            // Первую запись без версии принимаем.
            if (incomingVersion == null || (storedVersion != null && !incomingVersion.isAfter(storedVersion))) {
                val sameVersion = incomingVersion == null && storedVersion == null ||
                        incomingVersion != null && storedVersion != null && incomingVersion.isEqual(storedVersion)

                if (sameVersion && (stored.name != item.cvName || stored.isActive != isActive)) {
                    log.warn("Conflicting NSI version: directory={}, ckId={}", directory, ckId)
                }

                return
            }
        }

        val affectedInitiativeIds = metaAiObjectsHistoryService.affectedByNsi(directory, id.value)

        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        val state = metaPayloadMapper.toNsiValue(item, id, incomingVersion, OffsetDateTime.now(ZoneOffset.UTC))
        metaNsiValueRepository.saveAndFlush(state)

        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)
    }

    /** Получает техническое имя справочника из исходного JSON. */
    private fun getDirectory(payload: ObjectNode): String {
        return payload.path("directory")
            .takeIf { it.isTextual }
            ?.asText()
            ?.takeIf { it.isNotBlank() }
            ?: missingField("directory")
    }

    /** Формирует бизнес-ошибку для обязательных технических полей. */
    private fun missingField(field: String): Nothing {
        val operationDetails = "Валидация сообщения справочника META НСИ"

        val errorMessage = MessageFormat.format(messageProvider[META_REQUIRED_FIELD], "META NSI", field)

        log.logError(operationDetails = operationDetails, errorMessage = errorMessage)

        throw AiBadRequestException(errorCode = META_REQUIRED_FIELD, message = errorMessage, operationDetails = operationDetails)
    }
}

================================================================================================
ФАЙЛ 23   src/main/kotlin/ru/sber/prm/service/meta/MetaSnapshotLockService.kt
================================================================================================

package ru.sber.prm.service.meta

import jakarta.persistence.EntityManager
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional

/** Удерживает блокировки PostgreSQL до завершения транзакции. */
@Service
class MetaSnapshotLockService(
    private val entityManager: EntityManager
) {

    /** Блокирует обработку конкретного объекта до завершения транзакции. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun lock(namespace: String, objectKey: String) {
        entityManager.createNativeQuery(
            "SELECT 1 FROM pg_advisory_xact_lock(:namespace, :objectKey)")
            .setParameter("namespace", namespace.hashCode())
            .setParameter("objectKey", objectKey.hashCode())
            .singleResult
    }

    /** Сериализует пересчёт связей во всех экземплярах приложения. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun lockSynchronization() {
        lock(namespace = "meta_ai_object_synchronization", objectKey = "synchronization")
    }
}

================================================================================================
ФАЙЛ 24   src/main/kotlin/ru/sber/prm/service/meta/MetaSnapshotSanitizer.kt
================================================================================================

package ru.sber.prm.service.meta

import tools.jackson.databind.node.ObjectNode

/** Удаляет поля К2 из копии сообщения до преобразования в DTO. */
object MetaSnapshotSanitizer {

    private val agentFields = setOf("block_owner", "execution_aef")
    private val controlFields = setOf("centralization_level", "block_owner", "block_owner_name", "technological_status", "outside_sbergile")

    /** Сохраняет все остальные атрибуты агента, включая неизвестные. */
    fun sanitizeAgent(payload: ObjectNode): ObjectNode = excludeFields(payload, agentFields)

    /** Сохраняет все остальные атрибуты объекта управления. */
    fun sanitizeControlObject(payload: ObjectNode): ObjectNode = excludeFields(payload, controlFields)

    private fun excludeFields(payload: ObjectNode, fields: Set<String>): ObjectNode {
        val result: ObjectNode = payload.deepCopy()
        for (field in fields) {
            result.remove(field)
        }
        return result
    }
}

================================================================================================
ФАЙЛ 25   src/main/kotlin/ru/sber/prm/service/meta/MetaSnapshotVersionPolicy.kt
================================================================================================

package ru.sber.prm.service.meta

import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.time.temporal.ChronoUnit
import ru.sber.prm.logger.logger

/** Сравнивает версии с точностью PostgreSQL. */
object MetaSnapshotVersionPolicy {

    private val log by logger()

    /** Приводит версию объекта к UTC и точности PostgreSQL. */
    fun normalize(version: OffsetDateTime): OffsetDateTime =
        version.withOffsetSameInstant(ZoneOffset.UTC).truncatedTo(ChronoUnit.MICROS)

    /** Определяет необходимость обновления существующего состояния. */
    fun shouldUpdate(
        objectType: String,
        objectId: Any,
        incomingVersion: OffsetDateTime?,
        storedVersion: OffsetDateTime?,
        sameContent: Boolean
    ): Boolean {

        if (incomingVersion == null) {
            if (storedVersion != null || !sameContent) {
                log.warn("META message without version ignored: type={}, id={}, storedVersion={}", objectType, objectId, storedVersion)
            }

            return false
        }

        if (storedVersion == null || incomingVersion.isAfter(storedVersion)) {
            return true
        }

        if (incomingVersion.isBefore(storedVersion)) {
            log.debug(
                "Outdated META message ignored: type={}, id={}, incomingVersion={}, storedVersion={}",
                objectType, objectId, incomingVersion, storedVersion)

            return false
        }

        if (sameContent) {
            log.debug(
                "Duplicate META message ignored: type={}, id={}, version={}",
                objectType, objectId, incomingVersion)
        } else {
            log.warn(
                "META version conflict: same version with different payload, type={}, id={}, version={}",
                objectType, objectId, incomingVersion)
        }

        return false
    }
}

================================================================================================
ФАЙЛ 26   src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaAffectedInitiativesService.kt
================================================================================================

package ru.sber.prm.service.meta.synchronization

import java.util.UUID
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.MetaNsiLookupService

/** Определяет, для каких инициатив нужно сравнить состояние до и после изменения. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAffectedInitiativesService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val initiativeLookup: MetaInitiativeLookupService
) {

    /** Учитывает предыдущую привязку и кандидатов по новому ключу. */
    fun findByAgent(guid: UUID, crossgoal: String?): Set<Long> {
        val linkedIds = initiativeMetaAiObjectRepository.findInitiativeIdsByMetaAgentGuid(guid)
        val candidateIds = initiativeLookup.findInitiativeCandidates(crossgoal)
        return (linkedIds + candidateIds).toSet()
    }

    /** Включает локальные строки по старому и новому КЭ объекта EDAS. */
    fun findByControlObject(guid: UUID, ciSolutions: Set<String>): Set<Long> {
        val agents = metaAiAgentStateRepository.findAllByModuleControlObjectId(guid)
        val initiatives = agents.flatMap { findByAgent(it.metaAgentGuid, it.crossgoal) }.toMutableSet()
        if (ciSolutions.isNotEmpty()) {
            initiatives.addAll(initiativeMetaAiObjectRepository.findActiveLocalInitiativeIdsByCiSolutions(ciSolutions))
        }
        return initiatives
    }

    /** Учитывает действующие связи и агентов по прежним и текущему ключам. */
    fun findByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> {
        val relatedGuids = initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(initiativeId)
        val currentKey = initiativeLookup.resolveEffectiveCrossgoal(initiativeId)
        val candidateGuids = initiativeLookup.findAgentsByKeys(crossgoals + listOfNotNull(currentKey))
        val initiatives = linkedSetOf(initiativeId)

        for (guid in (relatedGuids + candidateGuids).distinct()) {
            val agent = metaAiAgentStateRepository.findById(guid).orElse(null) ?: continue
            initiatives.addAll(findByAgent(guid, agent.crossgoal))
        }
        return initiatives
    }

    /** Находит инициативы, использующие элемент НСИ. */
    fun findByNsiValue(directory: String, value: String): Set<Long> {
        if (directory !in MetaNsiLookupService.SUPPORTED_DIRECTORIES) return emptySet()

        initiativeMetaAiObjectRepository.flush()
        return initiativeMetaAiObjectRepository.findActiveInitiativeIdsByNsiValue(directory, value).toSet()
    }
}

================================================================================================
ФАЙЛ 27   src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaAiObjectRelationService.kt
================================================================================================

package ru.sber.prm.service.meta.synchronization

import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository

/** Создаёт, обновляет и освобождает связи инициатив с агентами META. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectRelationService(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository
) {

    /** Восстанавливает исходный КЭ локальной строки или отключает автоматическую. */
    fun releaseRelation(relation: InitiativeMetaAiObjectEntity) {
        if (relation.source == InitiativeMetaAiObjectSource.META_SYNC) {
            relation.isActive = false
            relation.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        } else {
            relation.ciSolution = requireNotNull(relation.manualCiSolution) { "Не указан исходный КЭ локального объекта ${relation.id}" }
            relation.metaAgentGuid = null
            relation.crossgoal = null
            relation.name = null
            relation.isAgent = null
            relation.gigausage = null
            relation.metaLink = null
            relation.syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        }

        relation.lastSyncAt = null
        relation.updatedBy = null
        relation.updatedAt = LocalDateTime.now()
    }

    /** Восстанавливает автоматическую строку в целевой инициативе или создаёт новую. */
    fun createAutomaticRelation(initiative: AIAgentEntity, agent: MetaAiAgentStateEntity, key: String) {
        val existing = initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(agent.metaAgentGuid)
            .firstOrNull {
                !it.isActive &&
                        it.initiative?.id == initiative.id &&
                        it.source == InitiativeMetaAiObjectSource.META_SYNC
            }

        val relation = existing ?: InitiativeMetaAiObjectEntity(
            initiative = initiative,
            crossgoal = key,
            ciSolution = null,
            source = InitiativeMetaAiObjectSource.META_SYNC,
            isActive = true,
            metaAgentGuid = agent.metaAgentGuid,
            syncStatus = InitiativeMetaAiObjectSyncStatus.PARTIAL,
            updatedAt = LocalDateTime.now()
        )

        updateRelation(relation, initiative, agent, key)

        if (existing == null) {
            relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)
            initiativeMetaAiObjectRepository.save(relation)
        }
    }

    /** Освобождает GUID и КЭ перед объединением с локальной записью. */
    fun deactivateMergedRelation(automatic: InitiativeMetaAiObjectEntity) {
        automatic.isActive = false
        automatic.metaAgentGuid = null
        automatic.ciSolution = null
        automatic.lastSyncAt = null
        automatic.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        automatic.updatedAt = LocalDateTime.now()
    }

    /** Обновляет проекцию и время синхронизации только при изменении данных. */
    fun updateRelation(
        relation: InitiativeMetaAiObjectEntity,
        initiative: AIAgentEntity,
        agent: MetaAiAgentStateEntity,
        key: String
    ) {
        val ci = resolveCiSolution(agent)
        val status = if (ci == null) InitiativeMetaAiObjectSyncStatus.PARTIAL else InitiativeMetaAiObjectSyncStatus.SYNCED
        if (matchesProjection(relation, initiative, agent, key, ci, status)) return

        relation.initiative = initiative
        relation.crossgoal = key
        relation.metaAgentGuid = agent.metaAgentGuid
        relation.ciSolution = ci
        relation.name = agent.name
        relation.isAgent = agent.isAgent
        relation.gigausage = agent.gigausage
        // Ссылка МЕТА формируется в GET по GUID и конфигурации, не из старого локального значения.
        relation.metaLink = null
        relation.syncStatus = status
        relation.isActive = true
        relation.updatedBy = null
        relation.updatedAt = LocalDateTime.now()
        relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)
    }

    private fun resolveCiSolution(agent: MetaAiAgentStateEntity): String? {
        val guid = agent.moduleControlObjectId ?: return null
        return metaControlObjectStateRepository.findById(guid).orElse(null)?.serviceDeskId?.takeIf { it.isNotBlank() }
    }

    private fun matchesProjection(
        relation: InitiativeMetaAiObjectEntity,
        initiative: AIAgentEntity,
        agent: MetaAiAgentStateEntity,
        key: String,
        ci: String?,
        status: InitiativeMetaAiObjectSyncStatus
    ): Boolean {
        return relation.initiative?.id == initiative.id &&
            relation.crossgoal == key &&
            relation.metaAgentGuid == agent.metaAgentGuid &&
            relation.ciSolution == ci &&
            relation.name == agent.name &&
            relation.isAgent == agent.isAgent &&
            relation.gigausage == agent.gigausage &&
            relation.metaLink == null &&
            relation.syncStatus == status &&
            relation.isActive
    }
}

================================================================================================
ФАЙЛ 28   src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaInitiativeChangeService.kt
================================================================================================

package ru.sber.prm.service.meta.synchronization

import org.springframework.beans.factory.annotation.Value
import org.springframework.boot.context.event.ApplicationReadyEvent
import org.springframework.context.event.EventListener
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.meta.MetaSnapshotLockService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService

/** Пересчёт по сохранённым снимкам без получения новой версии из Kafka. */
@Service
class MetaInitiativeChangeService(
    private val lockService: MetaSnapshotLockService,
    private val synchronization: MetaAiObjectSynchronizationService,
    private val history: MetaAiObjectsHistoryService,
    private val relations: InitiativeMetaAiObjectRepository,
    @Value("\${meta.bootstrap-complete:false}") private val bootstrapComplete: Boolean = false
) {
    /** Вызывать до захвата блокировки инициативы в транзакции изменения Jira или agent_jira_url. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun <T> updateCrossgoalSources(initiativeId: Long, change: () -> T): T {
        lockService.lockSynchronization()
        val previous = synchronization.resolveEffectiveCrossgoal(initiativeId)
        val result = change()
        relations.flush()
        val current = synchronization.resolveEffectiveCrossgoal(initiativeId)
        val keys = setOfNotNull(previous, current)
        val scope = synchronization.affectedByInitiative(initiativeId, keys)
        val before = history.captureVisibleState(scope)
        synchronization.synchronizeByInitiative(initiativeId, keys)
        history.writeMetaSyncEvents(before, scope)
        return result
    }

    /** Запускать только с внешним подтверждением достижения начальных границ Kafka. */
    @EventListener(ApplicationReadyEvent::class)
    @Transactional
    fun reconcilePendingObjects() {
        if (!bootstrapComplete) return
        lockService.lockSynchronization()
        val ids = relations.findLocalInitiativeIdsByStatus(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC)
        for (id in ids) {
            val keys = setOfNotNull(synchronization.resolveEffectiveCrossgoal(id))
            val scope = synchronization.affectedByInitiative(id, keys)
            val before = history.captureVisibleState(scope)
            synchronization.synchronizeByInitiative(id, keys)
            history.writeMetaSyncEvents(before, scope)
        }
    }
}

================================================================================================
ФАЙЛ 29   src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaInitiativeLookupService.kt
================================================================================================

package ru.sber.prm.service.meta.synchronization

import java.util.UUID
import org.springframework.stereotype.Service
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.MetaAiObjectCrossgoalResolver

/** Находит инициативы и агентов по полному ключу CROSSGOAL. */
@Service
class MetaInitiativeLookupService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val jiraIssueRepository: JiraIssueRepository,
    private val candidates: ru.sber.prm.repository.meta.MetaCandidateRepository
) {

    /** Определяет ключ по Jira с резервным поиском по ссылке. */
    fun resolveEffectiveCrossgoal(initiativeId: Long): String? {
        val keys = jiraIssueRepository.findCrossgoalKeysByInitiativeIds(listOf(initiativeId))
            .map { it.jiraKey }
            .toSet()

        val url = aiAgentRepository.findCrossgoalSourcesByIds(listOf(initiativeId))
            .firstOrNull()
            ?.agentJiraUrl

        return MetaAiObjectCrossgoalResolver.resolve(keys, url)
    }

    /** Возвращает уникальные GUID в порядке блокировки. */
    fun findAgentsByKeys(keys: Set<String>): List<UUID> = keys
        .mapNotNull(MetaAiObjectCrossgoalResolver::normalize)
        .distinct()
        .flatMap { metaAiAgentStateRepository.findAllByCrossgoal(it) }
        .map { it.metaAgentGuid }
        .distinct()
        .sorted()

    /** Возвращает инициативу только при однозначном совпадении. */
    fun findInitiativeId(key: String?): Long? = findInitiativeCandidates(key).singleOrNull()

    /** Проверяет вычисленный ключ каждого кандидата. */
    fun findInitiativeCandidates(key: String?): List<Long> {
        val crossgoal = MetaAiObjectCrossgoalResolver.normalize(key) ?: return emptyList()

        val candidateIds = candidates.findEnabledIds(crossgoal)

        return candidateIds.distinct().filter { resolveEffectiveCrossgoal(it) == crossgoal }
    }
}

================================================================================================
ФАЙЛ 30   src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaLocalObjectReconciliationService.kt
================================================================================================

package ru.sber.prm.service.meta.synchronization

import org.springframework.stereotype.Service
import org.springframework.beans.factory.annotation.Value
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository

/** Сопоставляет локальные строки с агентами внутри одной инициативы. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaLocalObjectReconciliationService(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val relationService: MetaAiObjectRelationService,
    @Value("\${meta.bootstrap-complete:false}") private val bootstrapComplete: Boolean = false
) {

    /** Блокирует инициативы в порядке идентификаторов и пересчитывает связи. */
    fun reconcileInitiatives(initiativeIds: Set<Long>) {
        initiativeMetaAiObjectRepository.flush()

        initiativeIds.sorted().forEach { initiativeId ->
            aiAgentRepository.findByIdForUpdate(initiativeId) ?: return@forEach

            reconcileLocalObjects(initiativeId)
        }
    }

    private fun reconcileLocalObjects(initiativeId: Long) {
        val rows = initiativeMetaAiObjectRepository.findActiveByInitiativeId(initiativeId)
        releaseInvalidBindings(rows)
        initiativeMetaAiObjectRepository.flush()

        val refreshedRows = initiativeMetaAiObjectRepository.findActiveByInitiativeId(initiativeId)
        bindUniqueMatches(refreshedRows)

        if (bootstrapComplete) {
            refreshedRows.filter {
                it.isActive && it.metaAgentGuid == null && it.source != InitiativeMetaAiObjectSource.META_SYNC &&
                    it.syncStatus == InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
            }.forEach { it.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META }
        }
    }

    /** Считает агентов до изменения строк, чтобы порядок обхода не влиял на результат. */
    private fun releaseInvalidBindings(rows: List<InitiativeMetaAiObjectEntity>) {
        val boundLocal = rows.filter { it.source != InitiativeMetaAiObjectSource.META_SYNC && it.metaAgentGuid != null }
        val agentCountByCi = rows.filter { it.metaAgentGuid != null }.groupingBy { it.ciSolution }.eachCount()

        for (local in boundLocal) {
            val originalCi = requireNotNull(local.manualCiSolution)
            val count = agentCountByCi[originalCi] ?: 0

            if (local.ciSolution == originalCi && count == 1) continue

            val guid = requireNotNull(local.metaAgentGuid)
            val agent = metaAiAgentStateRepository.findById(guid).orElseThrow()
            val initiative = requireNotNull(local.initiative)
            val key = requireNotNull(local.crossgoal)

            relationService.releaseRelation(local)
            initiativeMetaAiObjectRepository.flush()

            relationService.createAutomaticRelation(initiative, agent, key)
        }
    }

    private fun bindUniqueMatches(rows: List<InitiativeMetaAiObjectEntity>) {
        val freeLocals = rows.filter { it.source != InitiativeMetaAiObjectSource.META_SYNC && it.metaAgentGuid == null }

        for (local in freeLocals) {
            val ci = local.ciSolution?.takeIf { it.isNotBlank() } ?: continue
            val candidates = rows.filter { it.metaAgentGuid != null && it.ciSolution == ci }
            val automatic = candidates.singleOrNull()?.takeIf { it.source == InitiativeMetaAiObjectSource.META_SYNC } ?: continue
            mergeIntoLocalObject(local, automatic, ci)
        }
    }

    /** Освобождает уникальные ключи до записи GUID в локальную строку. */
    private fun mergeIntoLocalObject(local: InitiativeMetaAiObjectEntity, automatic: InitiativeMetaAiObjectEntity, ci: String) {
        val guid = requireNotNull(automatic.metaAgentGuid)
        val agent = metaAiAgentStateRepository.findById(guid).orElseThrow()
        val key = requireNotNull(automatic.crossgoal)

        relationService.deactivateMergedRelation(automatic)
        initiativeMetaAiObjectRepository.flush()

        local.manualCiSolution = ci
        relationService.updateRelation(local, requireNotNull(local.initiative), agent, key)
        initiativeMetaAiObjectRepository.flush()
    }
}

================================================================================================
ФАЙЛ 31   src/main/kotlin/ru/sber/prm/service/metaaiobjects/MetaAiObjectDeviationCalculator.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects

import org.springframework.stereotype.Service
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectDeviationResponse
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectDeviationCode
import ru.sber.prm.config.MetaAiObjectsDeviationProperties

/** Применяет действующие правила отклонений первого этапа. */
@Service
class MetaAiObjectDeviationCalculator(
    private val properties: MetaAiObjectsDeviationProperties
) {
    fun calculate(obj: InitiativeMetaAiObjectEntity): List<MetaAiObjectDeviationResponse> {
        if (!properties.enabled) return emptyList()

        return properties.rules.filter { (code, rule) -> rule.enabled && hasDeviation(code, obj) }
            .toList()
            .sortedWith(compareBy({ it.second.priority }, { it.first.name }))
            .map { (code, rule) ->
                MetaAiObjectDeviationResponse(
                    code = code.name,
                    title = rule.title,
                    description = rule.description,
                    priority = rule.priority
                )
            }
    }

    private fun hasDeviation(code: MetaAiObjectDeviationCode, obj: InitiativeMetaAiObjectEntity): Boolean =
        when (code) {
            MetaAiObjectDeviationCode.AI_OBJECT_NAME_NOT_FILLED -> obj.name.isNullOrBlank()
            MetaAiObjectDeviationCode.AI_OBJECT_TYPE_NOT_FILLED -> obj.isAgent == null
        }
}

================================================================================================
ФАЙЛ 32   src/main/kotlin/ru/sber/prm/service/metaaiobjects/MetaAiObjectResponseMapper.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects

import org.springframework.beans.factory.annotation.Value
import org.springframework.stereotype.Component
import ru.sber.prm.dto.metaaiobjects.*
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleData
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import java.util.UUID

/** Собирает таблицу и карточку из одной проекции. */
@Component
class MetaAiObjectResponseMapper(
    private val deviationCalculator: MetaAiObjectDeviationCalculator,
    @Value("\${meta.links.agent:}") private val agentTemplate: String,
    @Value("\${meta.links.cafo:}") private val cafoTemplate: String
) {
    fun toRow(relation: InitiativeMetaAiObjectEntity, data: VisibleData): MetaAiObjectResponse {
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

        return MetaAiObjectResponse(
            id = relation.id,
            ci = data.ci,
            name = if (data.guid == null) data.controlName ?: data.name else data.name,
            type = when (data.isAgent) {
                true -> MetaAiObjectType.AGENT
                false -> MetaAiObjectType.LLM_SOLUTION
                null -> null
            },
            gigaUsageId = data.gigausage,
            metaLink = if (data.guid == null) data.metaLink else buildLink(agentTemplate, data.guid),
            deviationCount = deviations.size,
            deviations = deviations,
            agentStatus = directoryValue(data.agentStatus, data.agentStatusName),
            syncStatus = relation.syncStatus,
            lastSyncAt = relation.lastSyncAt?.toInstant(),
            metaAgentGuid = data.guid,
            controlObject = control
        )
    }

    fun toDetail(relation: InitiativeMetaAiObjectEntity, data: VisibleData): MetaAiObjectDetailResponse {
        val row = toRow(relation, data)
        return MetaAiObjectDetailResponse(
            id = row.id,
            ci = row.ci,
            name = row.name,
            type = row.type,
            gigaUsageId = row.gigaUsageId,
            metaLink = row.metaLink,
            agentStatus = row.agentStatus,
            syncStatus = row.syncStatus,
            lastSyncAt = row.lastSyncAt,
            controlObject = row.controlObject,
            deviations = row.deviations,
            deviationCount = row.deviationCount,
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

    private fun directoryValue(code: String?, name: String?): MetaDirectoryValue? =
        code?.takeIf { it.isNotBlank() }?.let { MetaDirectoryValue(it, name) }

    private fun buildLink(template: String, id: UUID?): String? {
        if (id == null || "{id}" !in template) return null
        return template.replace("{id}", id.toString())
    }
}

================================================================================================
ФАЙЛ 33   src/main/kotlin/ru/sber/prm/service/metaaiobjects/MetaAiObjectsHistoryService.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects

import java.time.Instant
import java.util.UUID
import org.springframework.data.domain.Page
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectHistoryResponse
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectHistoryReader
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectHistoryWriter
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService

/** Предоставляет точку входа для чтения истории и регистрации изменений. */
@Service
class MetaAiObjectsHistoryService(
    private val historyReader: MetaAiObjectHistoryReader,
    private val historyWriter: MetaAiObjectHistoryWriter,
    private val visibleStateService: MetaAiObjectVisibleStateService,
    private val affectedInitiatives: MetaAffectedInitiativesService
) {

    /** Состояние одной строки в конкретной инициативе. */
    data class VisibleObject(
        val initiativeId: Long,
        val objectId: Long,
        val data: VisibleData
    )

    /** Поля, участвующие в сравнении карточек. */
    data class VisibleData(
        val guid: UUID?,
        val ci: String?,
        val name: String?,
        val isAgent: Boolean?,
        val gigausage: String?,
        val syncStatus: String,
        val metaLink: String?,
        val agentCi: String?,
        val description: String?,
        val crossgoal: String?,
        val agentStatus: String?,
        val agentStatusName: String?,
        val criticality: String?,
        val criticalityName: String?,
        val maturity: Int?,
        val processAbsent: Boolean?,
        val process: tools.jackson.databind.JsonNode?,
        val cafo: UUID?,
        val controlGuid: UUID?,
        val controlName: String?,
        val controlStatus: String?,
        val controlStatusName: String?,
        val pilotDate: Instant?,
        val productionDate: Instant?,
        val releaseName: String?,
        val releaseUrl: String?
    )

    /** Возвращает страницу событий от новых к старым. */
    fun getHistory(initiativeId: Long, page: Int, size: Int): Page<MetaAiObjectHistoryResponse> =
        historyReader.getHistory(initiativeId, page, size)

    /** Фиксирует состояние перед изменением данных. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun captureVisibleState(initiativeIds: Set<Long>): Map<Long, VisibleObject> = visibleStateService.captureVisibleState(initiativeIds)

    /** Определяет инициативы, использующие значение НСИ. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun affectedByNsi(directory: String, value: String): Set<Long> = affectedInitiatives.findByNsiValue(directory, value)

    /** Возвращает количество инициатив с новым событием META_SYNC. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun writeMetaSyncEvents(before: Map<Long, VisibleObject>, initiativeIds: Set<Long>): Int =
        historyWriter.writeMetaSyncEvents(before, initiativeIds)
}

================================================================================================
ФАЙЛ 34   src/main/kotlin/ru/sber/prm/service/metaaiobjects/MetaAiObjectsService.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects

import org.springframework.data.repository.findByIdOrNull
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectResponse
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectDetailResponse
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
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
    private val responseMapper: MetaAiObjectResponseMapper,
    private val messageProvider: MessageProvider
) {
    fun getMetaAiObjects(initiativeId: Long): List<MetaAiObjectResponse> {
        validateInitiative(initiativeId)
        val relations = metaAiObjectRepository.findActiveByInitiativeId(initiativeId)
        val states = visibleStateService.mapRelations(relations)
        return relations.map { responseMapper.toRow(it, states.getValue(it.id).data) }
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

================================================================================================
ФАЙЛ 35   src/main/kotlin/ru/sber/prm/service/metaaiobjects/MetaCiQueryService.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository

/** Общий набор активных КЭ для формы и выгрузки инициатив. */
@Service
@Transactional(readOnly = true)
class MetaCiQueryService(private val repository: InitiativeMetaAiObjectRepository) {

    fun getCiSolutions(initiativeId: Long): List<String> =
        repository.findActiveCiSolutionValuesByInitiativeId(initiativeId)

    fun getCiSolutionsForExport(initiativeIds: Collection<Long>): Map<Long, List<String>> {
        if (initiativeIds.isEmpty()) return emptyMap()
        val rows = repository.findActiveCiSolutionsForExport(initiativeIds.toSet())
        val values = rows.groupBy({ it.initiativeId }, { it.ciSolution })
        return initiativeIds.associateWith { values[it].orEmpty().distinct() }
    }
}

================================================================================================
ФАЙЛ 36   src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectChangeCalculator.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.history

import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject

/** Группирует изменённые строки по инициативам. */
object MetaAiObjectChangeCalculator {

    /** При переносе объекта учитывает обе инициативы. */
    fun calculateChanges(before: Map<Long, VisibleObject>, after: Map<Long, VisibleObject>): Map<Long, Set<Long>> {
        val changes = mutableMapOf<Long, MutableSet<Long>>()

        for (objectId in before.keys + after.keys) {
            val previous = before[objectId]
            val current = after[objectId]
            if (previous == current) continue

            val initiativeIds = listOfNotNull(previous?.initiativeId, current?.initiativeId).distinct()
            for (initiativeId in initiativeIds) {
                changes.getOrPut(initiativeId) { linkedSetOf() }.add(objectId)
            }
        }
        return changes
    }
}

================================================================================================
ФАЙЛ 37   src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectHistoryReader.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.history

import org.springframework.data.domain.Page
import org.springframework.data.domain.PageRequest
import org.springframework.data.domain.Sort
import org.springframework.data.repository.findByIdOrNull
import org.springframework.stereotype.Service
import ru.sber.prm.dto.auth.UserAccountDto
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectHistoryResponse
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.service.auth.UserAccountService
import ru.sber.prm.utils.Metadata.ErrorMessages.INITIATIVE_NOT_FOUND
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue

/** Загружает историю инициативы и формирует ответ для пользователя. */
@Service
class MetaAiObjectHistoryReader(
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository,
    private val userAccountService: UserAccountService,
    private val messageProvider: MessageProvider
) {

    /** Возвращает события в порядке убывания даты и идентификатора. */
    fun getHistory(initiativeId: Long, page: Int, size: Int): Page<MetaAiObjectHistoryResponse> {
        validateRequest(initiativeId, page, size)
        validateInitiative(initiativeId)

        val sort = Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id"))
        val historyPage = historyRepository.findByInitiativeId(initiativeId, PageRequest.of(page, size, sort))
        val usersById = loadUsers(historyPage.content)

        return historyPage.map { history ->
            val editor = resolveEditor(history, history.createdBy?.toLongOrNull(), usersById)
            MetaAiObjectHistoryResponse(
                id = history.id,
                eventAt = requireNotNull(history.createdAt) {
                    "Не указана дата события истории ${history.id}"
                },
                eventType = history.eventType,
                changedObjectsCount = history.changedObjectsCount,
                message = buildMessage(history),
                editor = editor
            )
        }
    }

    private fun validateRequest(initiativeId: Long, page: Int, size: Int) {
        if (initiativeId <= 0 || page < 0 || size !in 1..100) {
            throw AiBadRequestException(
                errorCode = IncorrectInputValue,
                message = messageProvider[IncorrectInputValue]
            )
        }
    }

    private fun validateInitiative(initiativeId: Long) {
        aiAgentRepository.findByIdOrNull(initiativeId)
            ?.takeIf { it.disabled != true }
            ?: throw AiNotFoundException(
                errorCode = INITIATIVE_NOT_FOUND,
                message = messageProvider[INITIATIVE_NOT_FOUND]
            )
    }

    private fun loadUsers(events: List<InitiativeAiObjectHistoryEntity>): Map<Long, UserAccountDto> {
        val userIds = events.mapNotNull { it.createdBy?.toLongOrNull() }.toSet()
        return if (userIds.isEmpty()) emptyMap() else userAccountService.getUsersByIds(userIds)
    }

    private fun resolveEditor(
        history: InitiativeAiObjectHistoryEntity,
        userId: Long?,
        usersById: Map<Long, UserAccountDto>
    ): String {
        if (history.eventType == InitiativeAiObjectEventType.META_SYNC) {
            return META_EDITOR
        }

        return userId
            ?.let { usersById[it] }
            ?.let { userAccount ->
                userAccountService.getFullName(userAccount)
            }
            ?: history.createdByName?.takeIf { it.isNotBlank() }
            ?: history.createdBy
            ?: ""
    }

    private fun buildMessage(history: InitiativeAiObjectHistoryEntity): String {
        val count = history.changedObjectsCount
        val objectWord = if (count % 10 == 1 && count % 100 != 11) "объекту" else "объектам"

        return when (history.eventType) {
            InitiativeAiObjectEventType.FILE_IMPORT,
            InitiativeAiObjectEventType.META_SYNC ->
                "Получены новые сведения по $count $objectWord инициативы"

            InitiativeAiObjectEventType.MANUAL ->
                "Изменены КЭ связанных объектов инициативы: $count"
        }
    }

    private companion object {
        const val META_EDITOR = "META"
    }
}

================================================================================================
ФАЙЛ 38   src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectHistoryWriter.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.history

import java.time.OffsetDateTime
import java.time.ZoneOffset
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject

/** Сохраняет события в транзакции изменения объектов. */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectHistoryWriter(
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val visibleStateService: MetaAiObjectVisibleStateService
) {

    /** Записывает одно событие на каждую изменившуюся инициативу. */
    fun writeMetaSyncEvents(before: Map<Long, VisibleObject>, initiativeIds: Set<Long>): Int {
        val after = visibleStateService.captureVisibleState(initiativeIds)
        val changes = MetaAiObjectChangeCalculator.calculateChanges(before, after)
        if (changes.isEmpty()) return 0

        val changedObjectIds = changes.values.flatten().toSet().intersect(after.keys)
        updateLastSyncAt(changedObjectIds)

        for ((initiativeId, objectIds) in changes) {
            saveMetaSyncEvent(initiativeId, objectIds.size)
        }
        return changes.size
    }

    private fun updateLastSyncAt(changedObjectIds: Set<Long>) {
        if (changedObjectIds.isEmpty()) return

        val now = OffsetDateTime.now(ZoneOffset.UTC)
        val relations = initiativeMetaAiObjectRepository.findAllById(changedObjectIds)
        relations.filter { it.isActive && it.metaAgentGuid != null }.forEach { it.lastSyncAt = now }
    }

    private fun saveMetaSyncEvent(initiativeId: Long, count: Int) {
        val initiative = aiAgentRepository.findById(initiativeId).orElseThrow()
        val event = InitiativeAiObjectHistoryEntity(
            initiative = initiative,
            fileUploadId = null,
            changedObjectsCount = count,
            eventType = InitiativeAiObjectEventType.META_SYNC,
            createdBy = null,
            createdByName = null
        )
        historyRepository.save(event)
    }
}

================================================================================================
ФАЙЛ 39   src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectVisibleStateMapper.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.history

import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.service.meta.MetaNsiLookupService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleData
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject

/** Преобразует загруженные данные в неизменяемое состояние карточки. */
object MetaAiObjectVisibleStateMapper {

    /** Сохраняет идентификаторы строки и инициативы вместе с данными карточки. */
    fun toVisibleObject(
        relation: InitiativeMetaAiObjectEntity,
        metaAgent: MetaAiAgentStateEntity?,
        controlObject: MetaControlObjectStateEntity?,
        nsiNames: Map<MetaNsiValueId, String?>
    ): VisibleObject {
        val initiativeId = requireNotNull(relation.initiative).id
        val data = buildVisibleData(relation, metaAgent, controlObject, nsiNames)
        return VisibleObject(initiativeId = initiativeId, objectId = relation.id, data = data)
    }

    private fun buildVisibleData(
        relation: InitiativeMetaAiObjectEntity,
        metaAgent: MetaAiAgentStateEntity?,
        controlObject: MetaControlObjectStateEntity?,
        nsiNames: Map<MetaNsiValueId, String?>
    ): VisibleData {
        val release = resolveRelease(controlObject)
        return VisibleData(
            guid = relation.metaAgentGuid,
            ci = relation.ciSolution,
            name = relation.name,
            isAgent = relation.isAgent,
            gigausage = relation.gigausage,
            syncStatus = relation.syncStatus.name,
            metaLink = relation.metaLink,
            agentCi = metaAgent?.ci,
            description = metaAgent?.description,
            crossgoal = metaAgent?.crossgoal,
            agentStatus = metaAgent?.status,
            agentStatusName = resolveNsiName(MetaNsiLookupService.AI_AGENT_STATUS_DIRECTORY, metaAgent?.status, nsiNames),
            criticality = metaAgent?.criticality,
            criticalityName = resolveNsiName(MetaNsiLookupService.CRITICALITY_DIRECTORY, metaAgent?.criticality, nsiNames),
            maturity = metaAgent?.maturity,
            processAbsent = metaAgent?.processAbsent,
            process = metaAgent?.process?.takeUnless { it.isNull }?.deepCopy(),
            cafo = metaAgent?.cafoLinkId,
            controlGuid = controlObject?.guid,
            controlName = controlObject?.shortName?.takeIf { it.isNotBlank() } ?: controlObject?.fullName,
            controlStatus = controlObject?.status,
            controlStatusName = resolveNsiName(MetaNsiLookupService.CONTROL_OBJECT_STATUS_DIRECTORY, controlObject?.status, nsiNames),
            pilotDate = controlObject?.releasedInPilotOperationDate?.toInstant(),
            productionDate = controlObject?.releasedInProductionOperationDate?.toInstant(),
            releaseName = release.name,
            releaseUrl = release.url
        )
    }

    private fun resolveNsiName(directory: String, value: String?, names: Map<MetaNsiValueId, String?>): String? {
        if (value == null) return null
        return names[MetaNsiValueId(directory = directory, value = value)]
    }

    /** Берёт имя и ссылку одного релиза с приоритетом промышленного. */
    private fun resolveRelease(control: MetaControlObjectStateEntity?): Release {
        if (control == null) return Release(null, null)
        if (!control.releaseNameProduction.isNullOrBlank()) return Release(control.releaseNameProduction, control.releaseUrlProduction)
        if (!control.releaseNameTrial.isNullOrBlank()) return Release(control.releaseNameTrial, control.releaseUrlTrial)
        return Release(null, null)
    }

    private data class Release(val name: String?, val url: String?)
}

================================================================================================
ФАЙЛ 40   src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectVisibleStateService.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.history

import java.util.UUID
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

    /** Для GET и истории используются одинаковые правила выбора ОУ и НСИ. */
    fun mapRelations(relations: Collection<InitiativeMetaAiObjectEntity>): Map<Long, VisibleObject> {
        if (relations.isEmpty()) return emptyMap()

        val agentGuids = relations.mapNotNull { it.metaAgentGuid }.toSet()
        val agents = if (agentGuids.isEmpty()) emptyList() else metaAiAgentStateRepository.findAllById(agentGuids)
        val agentsByGuid = agents.associateBy { it.metaAgentGuid }

        val controlGuids = agents.mapNotNull { it.moduleControlObjectId }.toSet()
        val controlsByGuid = metaControlObjectStateRepository.findAllById(controlGuids).associateBy { it.guid }
        val controlsByCi = loadLocalControlObjects(relations)
        val controls = (controlsByGuid.values + controlsByCi.values.flatten()).distinctBy { it.guid }
        val names = nsiLookup.loadNsiNames(agents, controls)

        return relations.associate { relation ->
            val agent = relation.metaAgentGuid?.let { agentsByGuid[it] }
            val control = resolveControlObject(relation, agent, controlsByGuid, controlsByCi)
            relation.id to MetaAiObjectVisibleStateMapper.toVisibleObject(relation, agent, control, names)
        }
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

================================================================================================
ФАЙЛ 41   src/main/kotlin/ru/sber/prm/service/metaaiobjects/model/MetaAiObjectDeviationCode.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.model

enum class MetaAiObjectDeviationCode {
    AI_OBJECT_NAME_NOT_FILLED,
    AI_OBJECT_TYPE_NOT_FILLED
}

================================================================================================
ФАЙЛ 42   src/main/kotlin/ru/sber/prm/service/metaaiobjects/model/MetaAiObjectType.kt
================================================================================================

package ru.sber.prm.service.metaaiobjects.model

enum class MetaAiObjectType {
    AGENT,
    LLM_SOLUTION
}

================================================================================================
ФАЙЛ 43   src/main/resources/db/changelog/remove-meta-k2-fields.xml
================================================================================================

<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="remove-meta-k2-fields" author="KoptenkoMV" dbms="postgresql">
        <comment>Очистка корневых атрибутов К2 в JSONB и удаление колонок META и EDAS</comment>
        <sql><![CDATA[
            UPDATE meta_ai_agent_state
            SET raw_payload = raw_payload - ARRAY['block_owner', 'execution_aef']::text[]
            WHERE jsonb_typeof(raw_payload) = 'object'
              AND jsonb_exists_any(raw_payload, ARRAY['block_owner', 'execution_aef']::text[]);

            UPDATE meta_control_object_state
            SET raw_payload = raw_payload - ARRAY['centralization_level', 'block_owner', 'block_owner_name', 'technological_status', 'outside_sbergile']::text[]
            WHERE jsonb_typeof(raw_payload) = 'object'
              AND jsonb_exists_any(raw_payload, ARRAY['centralization_level', 'block_owner', 'block_owner_name', 'technological_status', 'outside_sbergile']::text[]);
        ]]></sql>

        <dropColumn tableName="meta_ai_agent_state" columnName="block_owner"/>
        <dropColumn tableName="meta_ai_agent_state" columnName="execution_aef"/>
        <dropColumn tableName="meta_control_object_state" columnName="centralization_level"/>
        <dropColumn tableName="meta_control_object_state" columnName="block_owner"/>
        <dropColumn tableName="meta_control_object_state" columnName="block_owner_name"/>
        <dropColumn tableName="meta_control_object_state" columnName="technological_status"/>
        <dropColumn tableName="meta_control_object_state" columnName="outside_sbergile"/>

        <rollback>
            <addColumn tableName="meta_ai_agent_state">
                <column name="block_owner" type="VARCHAR(255)"/>
                <column name="execution_aef" type="BOOLEAN"/>
            </addColumn>
            <addColumn tableName="meta_control_object_state">
                <column name="centralization_level" type="TEXT"/>
                <column name="block_owner" type="TEXT"/>
                <column name="block_owner_name" type="TEXT"/>
                <column name="technological_status" type="TEXT"/>
                <column name="outside_sbergile" type="BOOLEAN"/>
            </addColumn>
        </rollback>
    </changeSet>
</databaseChangeLog>

```
