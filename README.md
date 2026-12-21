```java


package ru.sber.prm.sheduler

import feign.FeignException
import ru.sber.prm.entity.enums.QualityGateState
import net.javacrumbs.shedlock.core.LockConfiguration
import net.javacrumbs.shedlock.core.LockingTaskExecutor
import org.springframework.beans.factory.annotation.Value
import org.springframework.scheduling.annotation.Async
import org.springframework.scheduling.annotation.Scheduled
import org.springframework.stereotype.Component
import ru.sber.prm.dto.IssueDto
import ru.sber.prm.dto.agent.JiraSyncStatusDto
import ru.sber.prm.entity.*
import ru.sber.prm.entity.enums.*
import ru.sber.prm.exception.UnknownJiraStatusException
import ru.sber.prm.logger.logger
import ru.sber.prm.repository.*
import ru.sber.prm.service.ErrorTraceService
import ru.sber.prm.service.JiraRequestHelper
import ru.sber.prm.service.JiraService
import ru.sber.prm.service.aiagent.AIAgentService
import ru.sber.prm.service.references.QualityGateService
import ru.sber.prm.utils.DateTimeHelper.ZONE
import ru.sber.prm.utils.DateTimeHelper.formatMoscowDateTime
import java.time.Duration
import java.time.Instant
import java.time.LocalDateTime

@Component
class PultToJIraSyncScheduler(
    private val agentRepository: AIAgentRepository,
    private val agentService: AIAgentService,
    private val jiraIssueRepository: JiraIssueRepository,
    private val enablerRepository: EnablerRepository,
    private val qualityGateService: QualityGateService,
    private val statusRepository: StatusRepository,
    private val agentStrategyRepository: AgentStrategyRepository,
    private val jiraChangeRepository: JiraChangeRepository,
    private val agentStatusSlaRepository: AgentStatusSlaRepository,
    private val strategyRepository: StrategyRepository,
    private val jiraService: JiraService,
    private val errorTraceService: ErrorTraceService,
    private val lockingTaskExecutor: LockingTaskExecutor,
    @Value("\${scheduled.jira-sync.lock-at-least-for}") private val lockAtLeastFor: Duration,
    @Value("\${scheduled.jira-sync.pult-to-jira-lock-at-most-for:PT30M}") private val lockAtMostFor: Duration,
) : Scheduler {

    companion object {
        private const val JIRA_SYNC_SCHEDULER = "JiraSyncScheduler"
        private const val CROSSGOAL_PROJECT = "crossgoal"
        private const val JIRA_STATUS_PENDING = "pending"
        private const val JIRA_STATUS_PENDING_UPDATE = "pendingUpdate"
        private const val JIRA_STATUS_DONE = "done"
        private const val TOO_MANY_REQUESTS_STATUS = 429
        private const val INTERNAL_SERVER_ERROR_STATUS = 500
        private const val JIRA_STATUS_ERROR = "error"
        private const val JIRA_STATUS_ERROR_UPDATE = "errorUpdate"
        private const val PLANNED_DATE_FIELD = "customfield_16701"
        private const val MVP_STATUS_CODE = "mvp"
        private const val IN_PROGRESS_STATUS_ID = "3"
        private const val MAX_TRANSITIONS = 20
        private val DONE_STATUS_IDS = setOf("10110", "5", "14103")
        private val TODO_STATUS_IDS = setOf("10109", "4", "10501")
        private val JIRA_FIELDS = listOf(
            "summary",
            "issuetype",
            "description",
            "status",
            "customfield_16700",
            "customfield_16701",
            "labels",
            "customfield_30000",
            "customfield_30001",
            "customfield_30002",
            "customfield_31304",
            "customfield_31305",
            "customfield_31306",
            "customfield_31307",
            "issuelinks",
            "customfield_15903",
            "assignee",
            "reporter",
            "customfield_29202",
            "customfield_29203",
            "customfield_29205",
            "lastViewed",
            "resolutiondate",
            "created",
            "updated",
        )
        private const val STRATEGIES_FIELD = "strategies"
    }

    private val log by logger()

    @Value("\${scheduled.jira-sync.initiativeErrorMaxCount}")
    private var initiativeErrorMaxCount: Int = 10

    @Value("\${scheduled.jira-sync.error500MaxCount}")
    private var error500MaxCount: Int = 5

    @Async
    override fun sendAgentsToJiraAsync() {
        try {
            synchronizeWithLock("manual")
        } catch (exception: Exception) {
            log.error("Ошибка при ручном запуске синхронизации с Jira", exception)
        }
    }

    @Scheduled(cron = "\${scheduled.jira-sync.cron}", zone = ZONE)
    fun sendAgentsToJira() {
        synchronizeWithLock("cron")
    }

    /** Одна блокировка для ручного запуска и запуска по расписанию на всех экземплярах приложения. */
    private fun synchronizeWithLock(trigger: String) {
        val configuration = LockConfiguration(Instant.now(), JIRA_SYNC_SCHEDULER, lockAtMostFor, lockAtLeastFor)
        var started = false

        lockingTaskExecutor.executeWithLock(Runnable {
            started = true
            val startNanos = System.nanoTime()
            log.info("Начата синхронизация Пульт → Jira, запуск={}", trigger)
            try {
                synchronizeAgents()
            } finally {
                val elapsed = Duration.ofNanos(System.nanoTime() - startNanos)
                log.info("Завершён запуск Пульт → Jira, запуск={}, длительность={} мс", trigger, elapsed.toMillis())
                if (elapsed >= lockAtMostFor) {
                    log.warn("Время синхронизации Пульт → Jira достигло срока блокировки {}", lockAtMostFor)
                }
            }
        }, configuration)

        if (!started) {
            log.info("Синхронизация Пульт → Jira пропущена, запуск={}, блокировка {} занята", trigger, JIRA_SYNC_SCHEDULER)
        }
    }

    private fun synchronizeAgents() {
        var jiraError500 = 0
        // Часть 1-4 Откат "зависших" инициатив
        agentService.refreshJiraStatuses()
        // Часть 2-1 Отобрать инициативы, заведённые в Пульт
        val pultAgents = agentRepository.findAllWithPultIdAndPending()
        val enablers = enablerRepository.findAll()

        pultAgents.forEach { agent ->
            try {
                val initiative = jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent)

                if (agent.enablers.isNotEmpty()) {
                    jiraService.updateJiraIssue(
                        initiative.jiraKey
                            ?: throw IllegalStateException(
                                "Initiative ${initiative.id} does not have Jira key"
                            ),
                        mapOf("customfield_15903" to JiraRequestHelper.createEnablers(agent, enablers)),
                    )
                }

                agent.agentStrategies.forEach { strategy ->
                    if (strategy.jiraLink != JIRA_STATUS_DONE) {
                        val strategyKey = strategy.strategy?.jiraIssue
                            ?: throw IllegalStateException(
                                "Strategy ${strategy.id} does not have Jira key"
                            )
                        jiraService.createJiraIssueLink(strategyKey, initiative)
                        strategy.jiraLink = JIRA_STATUS_DONE
                        agentStrategyRepository.saveAndFlush(strategy)
                    }
                }

                var epic = jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent)

                if (epic.jiraLink != JIRA_STATUS_DONE) {
                    jiraService.createJiraIssueLink(initiative.jiraKey.toString(), epic)
                    epic.jiraLink = JIRA_STATUS_DONE
                    epic = jiraIssueRepository.saveAndFlush(epic)
                }

                val tasks = checkAndCreateQualityGateTasks(agent, epic)
                val agentStatus = agent.agentStatus ?: run {
                    log.error("Agent ${agent.id} don`t have status")
                    return@forEach
                }

                if (agentStatus.code != "analysis") {
                    qualityGateService.getAllLessThanStatus(agentStatus).forEach { qualityGate ->
                        tasks.forEach { task ->
                            log.debug("Compare: qualityGate.code=${qualityGate.status?.code} vs task.qualityGateCode=${task.qualityGate?.status?.code}")
                            if (qualityGate.status?.code == task.qualityGate?.status?.code) {
                                log.debug("Founded task ${task.jiraKey} (id=${task.id}) for qualityGate ${qualityGate.code}")
                                log.debug("Current transition: ${task.jiraTransition}")

                                task.jiraKey
                                    ?.let { jiraService.getIssue(it, listOf("status")) }
                                    ?.fields?.status?.id
                                    ?.let { statusId ->
                                        log.debug("Got current task status ${task.jiraKey} from jira $statusId")
                                        if (
                                            statusId !in DONE_STATUS_IDS &&
                                            jiraService.getJiraStatuses().any { it.id == statusId }
                                        ) jiraService.moveJiraIssue(task, statusId, JiraTransitionDirection.forward)
                                    }
                            }
                        }
                    }
                }

                errorTraceService.deleteByAgentId(agent.id)

                agentRepository.updateJiraSyncStatus(
                    if (jiraChangeRepository.existsByAgentId(agent.id)) {
                        JiraSyncStatusDto(
                            agent.id,
                            jiraStatus = JIRA_STATUS_PENDING_UPDATE
                        )
                    } else {
                        JiraSyncStatusDto(
                            agent.id,
                            jiraErrorCount = 0,
                            jiraStatus = JIRA_STATUS_DONE,
                            jiraUpdated = LocalDateTime.now()
                        )
                    }
                )

            } catch (exception: Exception) {
                if (exception is FeignException && exception.status() == TOO_MANY_REQUESTS_STATUS) {
                    agent.jiraStatus = JIRA_STATUS_PENDING
                    agentRepository.updateJiraSyncStatus(
                        JiraSyncStatusDto(
                            agent.id,
                            jiraStatus = JIRA_STATUS_PENDING
                        )
                    )
                } else {
                    agentRepository.updateJiraSyncStatus(
                        JiraSyncStatusDto(
                            agent.id,
                            jiraErrorCount = agent.jiraErrorCount?.plus(1) ?: 1,
                            jiraStatus = if (agent.jiraErrorCount!! >= initiativeErrorMaxCount)
                                JIRA_STATUS_ERROR
                            else JIRA_STATUS_PENDING,
                            jiraUpdated = LocalDateTime.now()
                        )
                    )
                    errorTraceService.saveErrorFromFeignException(exception, agent.id)

                    if (exception is FeignException && exception.status() == INTERNAL_SERVER_ERROR_STATUS) {
                        jiraError500++

                        if (jiraError500 >= error500MaxCount) {
                            log.error("Sheduler stopped due to condition jiraError500 >= jira-error500-max-count")
                            return
                        }
                    }
                }
                log.error("Ошибка при отправке агента ${agent.id} в Jira: ${exception.message}")
            }
        }
        sendUpdatedAgentsToJira(jiraError500, enablers)
    }

    private fun updateAgentInJira(
        agent: AIAgentEntity, editSchedulerStartTime: LocalDateTime,
        enablers: List<EnablerEntity>
    ) {
        log.info("Start send updated from jira_change for agent ${agent.id} with scheduler start time $editSchedulerStartTime")
        val initiative = jiraIssueRepository
            .findByAgentIdAndTypeAndProject(
                agent.id,
                JiraIssueType.initiative.name,
                CROSSGOAL_PROJECT,
            )
            .firstOrNull()

        val initiativeKey = initiative?.jiraKey
        if (initiativeKey == null) {
            jiraChangeRepository.deleteAllByAgentId(agent.id)
            agent.jiraStatus = null
            agentRepository.saveAndFlush(agent)
            return
        }
        val jiraIssue = jiraService.getIssue(initiativeKey, JIRA_FIELDS)
        val changes = jiraChangeRepository.findAllForProcessing(agent.id, editSchedulerStartTime)
            .groupBy { it.changeType }

        val hasTaskChanges = listOf(
            JiraChangeType.status,
            JiraChangeType.plannedDate,
            JiraChangeType.quality_gate,
        ).any {
            changes[JiraChangeType.valueOf(it.name)]
                .orEmpty()
                .isNotEmpty()
        }

        val tasks = if (hasTaskChanges) {
            jiraIssueRepository.findAllByAgentIdAndType(agent.id, JiraIssueType.task.name)
        } else {
            emptyList()
        }

        updateInitiative(
            agent,
            initiative,
            jiraIssue,
            changes[JiraChangeType.initiative].orEmpty(),
            editSchedulerStartTime,
            enablers,
        )

        updateStatusTasks(
            agent,
            tasks,
            changes[JiraChangeType.status].orEmpty(),
            editSchedulerStartTime,
        )
        val taskUpdateErrors = mutableListOf<Exception>()

        runTaskUpdateStep(taskUpdateErrors) {
            updatePlannedDates(
                agent,
                tasks,
                changes[JiraChangeType.plannedDate].orEmpty(),
                editSchedulerStartTime,
            )
        }

        runTaskUpdateStep(taskUpdateErrors) {
            updateQualityGates(
                agent,
                tasks,
                changes[JiraChangeType.quality_gate].orEmpty(),
                editSchedulerStartTime,
            )
        }

        runTaskUpdateStep(taskUpdateErrors) {
            updateInitiativeStatus(
                agent,
                initiative,
                changes[JiraChangeType.initiativeStatus].orEmpty(),
                editSchedulerStartTime,
            )
        }

        if (taskUpdateErrors.isNotEmpty()) {
            throw taskUpdateErrors.first()
        }

        if (jiraChangeRepository.existsByAgentId(agent.id)) {
            agent.jiraStatus = JIRA_STATUS_PENDING_UPDATE
        } else {
            agent.jiraStatus = JIRA_STATUS_DONE
            agent.jiraErrorCount = 0
            agent.jiraUpdated = LocalDateTime.now()
        }
        agentRepository.saveAndFlush(agent)
        log.info("Finish send updated from jira_change for agent ${agent.id} with scheduler start time $editSchedulerStartTime")
    }

    private fun runTaskUpdateStep(
        errors: MutableList<Exception>,
        action: () -> Unit,
    ) {
        try {
            action()
        } catch (exception: UnknownJiraStatusException) {
            throw exception
        } catch (exception: Exception) {
            errors.add(exception)
        }
    }

    private fun updateInitiative(
        agent: AIAgentEntity, initiative: JiraIssueEntity, jiraIssue: IssueDto,
        changes: List<JiraChangeEntity>, editSchedulerStartTime: LocalDateTime, enablers: List<EnablerEntity>
    ) {
        if (changes.isEmpty()) return
        val changedFields = changes.flatMapTo(linkedSetOf()) { change ->
            change.payload
                ?.takeIf { it.isObject }
                ?.properties()
                ?.map { it.key }
                .orEmpty()
        }

        val updateFields = JiraRequestHelper.createInitiativeUpdateFields(agent, jiraIssue, changedFields, enablers)

        jiraService.updateJiraIssue(
            initiative.jiraKey
                ?: throw IllegalStateException("Initiative ${initiative.id} does not have Jira key"),
            updateFields,
        )
        if (STRATEGIES_FIELD in changedFields) {
            updateStrategyLinks(agent, initiative, jiraIssue)
        }
        jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiative, editSchedulerStartTime)
    }

    private fun updateStrategyLinks(
        agent: AIAgentEntity,
        initiative: JiraIssueEntity,
        jiraIssue: IssueDto,
    ) {
        val strategyKeys = strategyRepository
            .findAll()
            .mapNotNull { it.jiraIssue }
            .toSet()

        val jiraStrategyLinks = jiraIssue.fields
            ?.issuelinks
            .orEmpty()
            .mapNotNull { link ->
                val strategyKey = listOfNotNull(
                    link.inwardIssue?.key,
                    link.outwardIssue?.key,
                ).firstOrNull { it in strategyKeys }

                strategyKey?.let { it to link.id }
            }
            .toMap()

        val agentStrategyKeys = agent.agentStrategies
            .mapNotNull { it.strategy?.jiraIssue }
            .toSet()

        jiraStrategyLinks.filterKeys { it !in agentStrategyKeys }
            .forEach { (strategyKey, linkId) ->
                jiraService.deleteJiraIssueLink(
                    linkId ?: throw IllegalStateException("Jira link for strategy $strategyKey does not have id")
                )
            }

        agentStrategyKeys.filterNot { it in jiraStrategyLinks }
            .forEach { strategyKey ->
                jiraService.createJiraIssueLink(strategyKey, initiative)
            }
    }

    private fun updateStatusTasks(
        agent: AIAgentEntity,
        tasks: List<JiraIssueEntity>,
        changes: List<JiraChangeEntity>,
        editSchedulerStartTime: LocalDateTime,
    ) {
        if (changes.isEmpty()) {
            return
        }

        val statusTasks = tasks.filter {
            it.qualityGate?.type == QualityGateType.status
        }

        if (statusTasks.isEmpty()) {
            jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.status, editSchedulerStartTime)
            return
        }

        val currentStatus = agent.agentStatus
            ?: throw IllegalStateException("Agent ${agent.id} does not have current status")

        val completedStatusIds = agentStatusSlaRepository.findAllByAiAgentId(agent.id)
            .filter { it.completedDate != null }
            .mapNotNull { it.agentStatus?.id }
            .toSet()

        statusRepository.findAllByDisabledIsFalse().forEach { status ->
            val targetStatus = calculateTargetStatus(status, currentStatus, completedStatusIds)
            statusTasks
                .filter { it.qualityGate?.status?.code == status.code }
                .forEach { task ->
                    moveIssueToTarget(task, targetStatus)
                }
        }
        jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.status, editSchedulerStartTime)
    }

    private fun calculateTargetStatus(
        status: StatusEntity,
        currentStatus: StatusEntity,
        completedStatusIds: Set<Long>,
    ): JiraTaskTarget {
        val statusOrdering = status.ordering
            ?: throw IllegalStateException("Status ${status.code} has no ordering")

        val currentStatusOrdering = currentStatus.ordering
            ?: throw IllegalStateException("Status ${currentStatus.code} has no ordering")

        return when {
            statusOrdering < currentStatusOrdering -> JiraTaskTarget.done
            statusOrdering > currentStatusOrdering -> JiraTaskTarget.todo
            currentStatus.code == MVP_STATUS_CODE && currentStatus.id in completedStatusIds -> JiraTaskTarget.done
            else -> JiraTaskTarget.inProgress
        }
    }

    private fun sendUpdatedAgentsToJira(initialJiraError500: Int, enablers: List<EnablerEntity>) {
        var jiraError500 = initialJiraError500
        val editSchedulerStartTime = LocalDateTime.now()
        val agents = agentRepository.findAllPendingJiraUpdate()

        agents.forEach { agent ->
            try {
                updateAgentInJira(agent, editSchedulerStartTime, enablers)
            } catch (exception: UnknownJiraStatusException) {
                agent.jiraStatus = JIRA_STATUS_ERROR_UPDATE
                agentRepository.saveAndFlush(agent)

                log.error(
                    "Unknown status.id from JIRA for agent ${agent.id}: ${exception.message}"
                )
            } catch (exception: Exception) {
                agent.jiraStatus =
                    if ((agent.jiraErrorCount ?: 0) >= initiativeErrorMaxCount)
                        JIRA_STATUS_ERROR_UPDATE
                    else
                        JIRA_STATUS_PENDING_UPDATE

                if (exception is FeignException &&
                    exception.status() == TOO_MANY_REQUESTS_STATUS
                ) {
                    agentRepository.saveAndFlush(agent)
                } else {
                    agent.jiraErrorCount = agent.jiraErrorCount?.plus(1) ?: 1
                    agentRepository.saveAndFlush(agent)
                    errorTraceService.saveErrorFromFeignException(exception, agent.id)
                }

                log.error("Error during initiative update ${agent.id} in Jira: ${exception.message}")

                if (exception is FeignException &&
                    exception.status() == INTERNAL_SERVER_ERROR_STATUS
                ) {
                    jiraError500++

                    if (jiraError500 >= error500MaxCount) {
                        log.error("Sheduler stopped due to condition jiraError500 >= jira-error500-max-count")
                        return
                    }
                }
            }
        }
    }

    private fun updatePlannedDates(
        agent: AIAgentEntity,
        tasks: List<JiraIssueEntity>,
        changes: List<JiraChangeEntity>,
        editSchedulerStartTime: LocalDateTime,
    ) {
        if (changes.isEmpty()) {
            return
        }

        val statusCodes = changes.flatMapTo(linkedSetOf()) { change ->
            change.payload
                ?.path("statusSla")
                ?.takeIf { it.isArray }
                ?.mapNotNull { statusSla ->
                    statusSla.path("status")
                        .takeIf { it.isTextual }
                        ?.asText()
                }
                .orEmpty()
        }

        if (statusCodes.isEmpty()) {
            throw IllegalStateException(
                "plannedDate jira_change payload does not contain status"
            )
        }

        val statusTasks = tasks.filter {
            it.qualityGate?.type == QualityGateType.status &&
                    it.qualityGate?.status?.code in statusCodes
        }

        if (statusTasks.isEmpty()) {
            jiraChangeRepository.deleteProcessed(
                agent.id,
                JiraChangeType.plannedDate,
                editSchedulerStartTime,
            )
            return
        }

        val plannedDates = agentStatusSlaRepository
            .findAllByAiAgentId(agent.id)
            .associateBy { it.agentStatus?.code }

        statusTasks.forEach { task ->
            val statusCode = task.qualityGate?.status?.code

            val plannedDate = plannedDates[statusCode]?.plannedDate
                ?: throw IllegalStateException(
                    "Planned date for status $statusCode is empty"
                )

            jiraService.updateJiraIssue(
                task.jiraKey
                    ?: throw IllegalStateException(
                        "Jira issue ${task.id} does not have Jira key"
                    ),
                mapOf(
                    PLANNED_DATE_FIELD to plannedDate.formatMoscowDateTime()
                ),
            )
        }

        jiraChangeRepository.deleteProcessed(
            agent.id,
            JiraChangeType.plannedDate,
            editSchedulerStartTime,
        )
    }

    private fun updateQualityGates(
        agent: AIAgentEntity,
        tasks: List<JiraIssueEntity>,
        changes: List<JiraChangeEntity>,
        editSchedulerStartTime: LocalDateTime,
    ) {
        if (changes.isEmpty()) return
        val qualityGateChanges = linkedMapOf<String, QualityGateState>()
        changes.forEach { change ->
            val payload = change.payload
                ?: throw IllegalStateException("qualityGate jira_change payload is empty")

            val jiraKey = payload.path("jiraKey")
                .takeIf { it.isTextual }
                ?.asText()
                ?: throw IllegalStateException("qualityGate jira_change payload does not contain jiraKey")

            val state = payload.path("status")
                .takeIf { it.isTextual }
                ?.asText()
                ?.let { value ->
                    QualityGateState.entries.firstOrNull { it.name == value }
                }
                ?: throw IllegalStateException("qualityGate jira_change payload does not contain valid status")
            qualityGateChanges[jiraKey] = state
        }

        val tasksByJiraKey = tasks
            .mapNotNull { task -> task.jiraKey?.let { it to task } }
            .toMap()
        qualityGateChanges.forEach { (jiraKey, state) ->
            val issue = tasksByJiraKey[jiraKey]
                ?: JiraIssueEntity(
                    agent = agent,
                    type = JiraIssueType.task.name,
                    jiraKey = jiraKey,
                )
            moveQualityGateToTarget(issue, state)
        }
        jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.quality_gate, editSchedulerStartTime)
    }

    private fun updateInitiativeStatus(
        agent: AIAgentEntity,
        initiative: JiraIssueEntity,
        changes: List<JiraChangeEntity>,
        editSchedulerStartTime: LocalDateTime,
    ) {
        if (changes.isEmpty()) return
        changes.sortedBy { it.created }
            .forEach { change ->
                val transitionId = change.payload
                    ?.takeIf { it.isTextual }
                    ?.asText()
                    ?: throw IllegalStateException("initiativeStatus jira_change payload должен содержать transitionId")
                val jiraResponse = initiative.jiraKey?.let { jiraService.getIssue(it, listOf("status")) }
                val status = jiraResponse?.fields?.status?.id
                if ((status == "10865" && transitionId == "61") || (status != "10865" && transitionId == "21"))
                    jiraService.moveJiraIssueByTransition(initiative, transitionId)
                else log.info(
                        "Jira initiative not changed by jira_change {} because it already in target status {}",
                        change.id, status
                    )
            }
        jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiativeStatus, editSchedulerStartTime)
    }

    private fun moveIssueToTarget(
        issue: JiraIssueEntity,
        targetStatus: JiraTaskTarget,
    ) {
        repeat(MAX_TRANSITIONS) {
            val statusId = getIssueStatusId(issue)
            val currentStatus = statusId.toTaskTarget()
            if (currentStatus == targetStatus) return

            val direction = when {
                currentStatus == JiraTaskTarget.todo -> JiraTransitionDirection.forward
                currentStatus == JiraTaskTarget.done -> JiraTransitionDirection.backward
                targetStatus == JiraTaskTarget.done -> JiraTransitionDirection.forward
                else -> JiraTransitionDirection.backward
            }

            jiraService.moveJiraIssue(issue, statusId, direction)
        }
        throw IllegalStateException(
            "Jira issue ${issue.jiraKey} did not reach target status $targetStatus"
        )
    }

    private fun getIssueStatusId(issue: JiraIssueEntity): String =
        jiraService.getIssue(
            issue.jiraKey
                ?: throw IllegalStateException(
                    "Jira issue ${issue.id} does not have Jira key"
                ),
            listOf("status", PLANNED_DATE_FIELD),
        ).fields?.status?.id
            ?: throw UnknownJiraStatusException("status.id is empty")

    private fun String.toTaskTarget(): JiraTaskTarget =
        when (this) {
            in DONE_STATUS_IDS -> JiraTaskTarget.done
            in TODO_STATUS_IDS -> JiraTaskTarget.todo
            IN_PROGRESS_STATUS_ID -> JiraTaskTarget.inProgress
            else -> throw UnknownJiraStatusException(this)
        }

    private fun moveQualityGateToTarget(
        issue: JiraIssueEntity,
        state: QualityGateState,
    ) {
        repeat(MAX_TRANSITIONS) {
            val statusId = getIssueStatusId(issue)
            val completed = statusId.toTaskTarget() == JiraTaskTarget.done

            if (state == QualityGateState.checked && completed) {
                return
            }

            if (state == QualityGateState.unchecked && !completed) {
                return
            }

            val direction =
                if (state == QualityGateState.checked) {
                    JiraTransitionDirection.forward
                } else {
                    JiraTransitionDirection.backward
                }
            jiraService.moveJiraIssue(issue, statusId, direction)
        }
        throw IllegalStateException(
            "Jira issue ${issue.jiraKey} did not reach quality gate state $state"
        )
    }

    private fun checkAndCreateQualityGateTasks(agent: AIAgentEntity, epic: JiraIssueEntity): List<JiraIssueEntity> {
        println("\n--- Проверка вех (Quality Gates) для эпика ${epic.jiraKey} ---")

        val existingTasks = jiraIssueRepository.findAllByParentIdAndType(epic.id, "task")
        println("Созданные задачи: ${existingTasks.size}")

        val allQualityGates = qualityGateService.findAll()
        println("Всего вех в справочнике: ${allQualityGates.size}")

        if (allQualityGates.isEmpty()) {
            println("Нет вех в справочнике quality_gate")
            return existingTasks
        }

        val missingQualityGates = findMissingQualityGates(existingTasks, allQualityGates)

        if (missingQualityGates.isEmpty()) {
            println("✅ Все вехи уже созданы")
            return existingTasks
        }

        println("Найдено недостающих вех: ${missingQualityGates.size}")

        //Создать недостающие вехи в порядке ordering
        val newlyCreatedTasks = mutableListOf<JiraIssueEntity>()
        missingQualityGates.sortedBy { it.ordering }.forEach { qualityGate ->
            val task = jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qualityGate)
            newlyCreatedTasks.add(task)
        }

        return existingTasks + newlyCreatedTasks
    }

    private fun findMissingQualityGates(
        existingTasks: List<JiraIssueEntity>,
        allQualityGates: List<QualityGateEntity>
    ): List<QualityGateEntity> {
        val existingQualityGateCodes = existingTasks.mapNotNull { it.qualityGate?.code }.toSet()
        return allQualityGates.filter { it.code !in existingQualityGateCodes }
    }
}


```
