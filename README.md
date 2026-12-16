```java

// src/main/kotlin/ru/sber/prm/service/meta/MetaAiObjectSynchronizationService.kt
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
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val agents = metaAiAgentStateRepository.findAllByModuleControlObjectId(controlObjectGuid)
        val guids = agents.map { it.metaAgentGuid }.distinct().sorted()
        return synchronizeAgents(guids, allowDetach = false)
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
        return synchronizeAgents(guids, allowDetach = false, initiativeId = initiativeId)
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
    private fun synchronizeAgents(guids: List<UUID>, allowDetach: Boolean, initiativeId: Long? = null): Set<Long> {
        val affected = linkedSetOf<Long>()
        if (initiativeId != null) affected.add(initiativeId)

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
        check(activeRelations.size <= 1) { "More than one active relation for META GUID" }
        return activeRelations.singleOrNull()
    }
}


// src/main/kotlin/ru/sber/prm/service/meta/MetaNsiLookupService.kt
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


// src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaAffectedInitiativesService.kt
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


// src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaAiObjectRelationService.kt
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
            relation.ciSolution = requireNotNull(relation.manualCiSolution) { "Missing original local CI: ${relation.id}" }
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


// src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaInitiativeLookupService.kt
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
    private val jiraIssueRepository: JiraIssueRepository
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

        val candidates = jiraIssueRepository.findAgentIdsByCrossgoalKeys(setOf(crossgoal)).map { it.agentId } +
                aiAgentRepository.findEnabledIdsByCrossgoalCandidate(crossgoal)

        return candidates.distinct().filter { resolveEffectiveCrossgoal(it) == crossgoal }
    }
}


// src/main/kotlin/ru/sber/prm/service/meta/synchronization/MetaLocalObjectReconciliationService.kt
package ru.sber.prm.service.meta.synchronization

import org.springframework.stereotype.Service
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
    private val relationService: MetaAiObjectRelationService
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


// src/main/kotlin/ru/sber/prm/service/metaaiobjects/MetaAiObjectsHistoryService.kt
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
        val process: String?,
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

    /** Регистрирует ручное изменение КЭ. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun writeManualEvent(initiativeId: Long, changedObjectsCount: Int, userId: String) {
        historyWriter.writeManualEvent(initiativeId, changedObjectsCount, userId)
    }
}


// src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectChangeCalculator.kt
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


// src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectHistoryReader.kt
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
                message = IncorrectInputValue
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


// src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectHistoryWriter.kt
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
            saveEvent(initiativeId, objectIds.size, InitiativeAiObjectEventType.META_SYNC, userId = null)
        }
        return changes.size
    }

    /** Пропускает ручное сохранение без изменений. */
    fun writeManualEvent(initiativeId: Long, changedObjectsCount: Int, userId: String) {
        if (changedObjectsCount <= 0) return
        saveEvent(initiativeId, changedObjectsCount, InitiativeAiObjectEventType.MANUAL, userId)
    }

    private fun updateLastSyncAt(changedObjectIds: Set<Long>) {
        if (changedObjectIds.isEmpty()) return

        val now = OffsetDateTime.now(ZoneOffset.UTC)
        val relations = initiativeMetaAiObjectRepository.findAllById(changedObjectIds)
        relations.filter { it.isActive && it.metaAgentGuid != null }.forEach { it.lastSyncAt = now }
    }

    private fun saveEvent(initiativeId: Long, count: Int, type: InitiativeAiObjectEventType, userId: String?) {
        val initiative = aiAgentRepository.findById(initiativeId).orElseThrow()
        val event = InitiativeAiObjectHistoryEntity(
            initiative = initiative,
            fileUploadId = null,
            changedObjectsCount = count,
            eventType = type,
            createdBy = userId,
            createdByName = null
        )
        historyRepository.save(event)
    }
}


// src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectVisibleStateMapper.kt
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
            process = metaAgent?.process?.takeUnless { it.isNull }?.toString(),
            cafo = metaAgent?.cafoLinkId,
            controlGuid = controlObject?.guid,
            controlName = controlObject?.shortName?.takeIf { it.isNotEmpty() } ?: controlObject?.fullName,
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
        if (!control.releaseNameProduction.isNullOrEmpty()) return Release(control.releaseNameProduction, control.releaseUrlProduction)
        if (!control.releaseNameTrial.isNullOrEmpty()) return Release(control.releaseNameTrial, control.releaseUrlTrial)
        return Release(null, null)
    }

    private data class Release(val name: String?, val url: String?)
}


// src/main/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectVisibleStateService.kt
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
        if (relations.isEmpty()) return emptyMap()

        val agentGuids = relations.mapNotNull { it.metaAgentGuid }.toSet()
        val agents = metaAiAgentStateRepository.findAllById(agentGuids)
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
        val localKeys = relations.filter { it.metaAgentGuid == null }.mapNotNull { it.ciSolution }.toSet()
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

```
