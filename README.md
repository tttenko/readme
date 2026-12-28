```java

private const val TARGET_SOLUTION_STATUS_CODE = "targetSolution"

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
        currentStatus.code == TARGET_SOLUTION_STATUS_CODE && currentStatus.id in completedStatusIds -> JiraTaskTarget.done
        else -> JiraTaskTarget.inProgress
    }
}

private fun updatePlannedDates(
    agent: AIAgentEntity,
    tasks: List<JiraIssueEntity>,
    changes: List<JiraChangeEntity>,
    editSchedulerStartTime: LocalDateTime,
) {
    if (changes.isEmpty()) return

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
            agent.id, JiraChangeType.plannedDate, editSchedulerStartTime
        )
        return
    }

    val plannedDates = agentStatusSlaRepository
        .findAllByAiAgentId(agent.id)
        .associateBy { it.agentStatus?.code }

    statusTasks.forEach { task ->
        val statusCode = task.qualityGate?.status?.code
        val sla = plannedDates[statusCode]
        val plannedDate = sla?.plannedDate

        if (plannedDate == null) {
            if (statusCode == TARGET_SOLUTION_STATUS_CODE && sla?.completedDate != null) {
                log.info(
                    "Skipping empty planned date for completed targetSolution: agentId={}, jiraKey={}",
                    agent.id, task.jiraKey
                )
                return@forEach
            }

            throw IllegalStateException(
                "Planned date for status $statusCode is empty"
            )
        }

        jiraService.updateJiraIssue(
            task.jiraKey
                ?: throw IllegalStateException("Jira issue ${task.id} does not have Jira key"),
            mapOf(PLANNED_DATE_FIELD to plannedDate.formatMoscowDateTime())
        )
    }

    jiraChangeRepository.deleteProcessed(
        agent.id, JiraChangeType.plannedDate, editSchedulerStartTime
    )
}

```
