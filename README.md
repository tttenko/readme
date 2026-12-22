```java

@Transactional(rollbackFor = [Exception::class])
fun patchDataInJira(id: Long, request: Map<String, Any?>) {
    checkPatchPermissions(request.keys)

    val hasCiSolutions = request.containsKey("ciSolutions")
    val otherFields = request - "ciSolutions"
    val currentUserId = userInfoProvider.currentUser().id

    // Сохраняем тот же порядок блокировок, что при синхронизации META.
    metaSnapshotLockService.lockSynchronization()

    val agent = aiAgentRepository.findByIdForUpdate(id) ?: throw AiNotFoundException(
        errorCode = AGENT_NOT_FOUND,
        message = messageProvider[AGENT_NOT_FOUND]
    )

    if (hasCiSolutions && (agent.disabled == true || agent.archivedAt != null)) {
        throw AccessDeniedException("Редактирование КЭ недоступно для этой инициативы")
    }

    if (agent.disabled == true && agent.archivedAt != null) {
        throw AiConflictException(
            errorCode = AGENT_ARCHIVED,
            message = messageProvider[AGENT_ARCHIVED]
        )
    }

    if (otherFields.isNotEmpty()) {
        val operationDetails = "Patch agent with id: $id and userId: $currentUserId"

        updateOptionalFields(agent, otherFields, currentUserId, operationDetails)

        if ("enablers" in otherFields) {
            enablerUpdater.updateEnablers(agent, otherFields["enablers"])
        }
    }

    val ciChanged = hasCiSolutions && ciSolutionsUpdater.updateCiSolutions(
        agent, request["ciSolutions"], currentUserId
    )

    if (otherFields.isEmpty() && !ciChanged) return

    val changedStatusSla = if ("statusSla" in otherFields) {
        statusSlaUpdater.update(agent, otherFields["statusSla"])
    } else {
        emptyList()
    }

    agent.importStatus = "blocked"

    if (otherFields.isNotEmpty()) {
        jiraChangeCreator.createChanges(agent, otherFields, changedStatusSla, currentUserId)
    }

    aiAgentRepository.saveAndFlush(agent)
}

/** Проверяет каждое переданное поле, включая поля с явным null. */
private fun checkPatchPermissions(fields: Set<String>) {
    val authorities = SecurityContextHolder.getContext().authentication?.authorities.orEmpty()
        .map { it.authority }

    val canEditCi = "TRANSFORMATION_OFFICE" in authorities
    val canEditOther = "PROJECT_OFFICE" in authorities || "CMS_ADMIN" in authorities

    val allowed = fields.all { field ->
        if (field == "ciSolutions") canEditCi else canEditOther
    }

    if (!allowed || (!canEditCi && !canEditOther)) {
        throw AccessDeniedException("Недостаточно прав для изменения полей инициативы")
    }
}

package ru.sber.prm.service.aiagent

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import java.time.LocalDateTime

/** Заменяет только редактируемый набор локальных КЭ (UC-4, BE 15, 18, 26). */
@Service
class CiSolutionsUpdater(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val visibleStateService: MetaAiObjectVisibleStateService,
    private val messageProvider: MessageProvider
) {

    /** Вызывается после блокировки META и строки инициативы в PATCH. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun updateCiSolutions(agent: AIAgentEntity, rawValue: Any?, userId: Long): Boolean {
        if (rawValue == null) return false

        val requested = parseCiSolutions(rawValue)
        val active = initiativeMetaAiObjectRepository.findActiveByInitiativeId(agent.id)

        // Как в GET, КЭ агента определяется по связанному модулю ЕДАС.
        val linked = active.filter { it.metaAgentGuid != null }
        val protectedCis = visibleStateService.resolveRelations(linked).mapNotNull { it.ci }.toSet()

        val editable = active.filter {
            it.metaAgentGuid == null && it.source != InitiativeMetaAiObjectSource.META_SYNC &&
                !it.ciSolution.isNullOrBlank() && it.ciSolution !in protectedCis
        }

        val current = editable.mapNotNull { it.ciSolution }.toSet()
        val desired = requested - protectedCis

        if (current == desired) return false

        val added = desired - current
        val removed = editable.filter { it.ciSolution !in desired }
        val editor = userId.toString()

        if (added.isNotEmpty()) {
            val rows = initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(agent.id)
            restoreOrCreate(agent, rows, added, editor)
        }

        removed.forEach {
            it.isActive = false
            it.updatedBy = editor
            it.updatedAt = LocalDateTime.now()
        }

        initiativeMetaAiObjectRepository.flush()

        synchronizeAfterPatch(agent.id)

        return true
    }

    /** Проверяет значения КЭ и исключает повторы. */
    private fun parseCiSolutions(rawValue: Any): Set<String> {
        val values = rawValue as? List<*> ?: invalidValue()

        return values.mapTo(linkedSetOf()) { value ->
            (value as? String)?.trim()?.takeIf { it.isNotEmpty() } ?: invalidValue()
        }
    }

    /** Восстанавливает ранее удалённую локальную строку или создаёт новую. */
    private fun restoreOrCreate(
        agent: AIAgentEntity,
        rows: List<InitiativeMetaAiObjectEntity>,
        added: Set<String>,
        userId: String
    ) {
        val localStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC

        val inactiveByCi = rows.asSequence()
            .filter { !it.isActive && it.metaAgentGuid == null && it.source != InitiativeMetaAiObjectSource.META_SYNC }
            .filter { it.ciSolution in added }
            .groupBy { it.ciSolution }

        for (ci in added) {
            val inactive = inactiveByCi[ci]?.minByOrNull { it.id }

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
        message = messageProvider[IncorrectInputValue]
    )
}



```
