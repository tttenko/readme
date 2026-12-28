```java

/**
 * Синхронизирует GigaUsage-связи инициативы.
 *
 * Для инициатив, созданных в Пульте, добавляет только отсутствующие связи.
 * Для инициатив из Jira выполняет полную синхронизацию.
 */
private fun updateGigaUsageIssues(agent: AIAgentEntity, issue: SearchIssueDto, addOnly: Boolean) {
    if (issue.fields?.issuelinks == null) {
        log.warn(
            "Skipping GigaUsage synchronization because issuelinks is missing: agentId={}, jiraKey={}",
            agent.id, issue.key
        )
        return
    }

    val gigaUsageIssues = gigaUsageIssueResolver.resolveGigaUsageIssues(issue)

    val existingIssues = jiraIssueRepository.findByAgentIdAndTypeAndProject(
        agent.id, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
    )

    val existingByKey = existingIssues.associateBy { it.jiraKey?.uppercase() }
    val currentDateTime = LocalDateTime.now()

    val updatedIssues = gigaUsageIssues
        .filterNot { addOnly && it.jiraKey.uppercase() in existingByKey }
        .map { gigaUsageIssue ->
            val jiraKey = gigaUsageIssue.jiraKey

            val jiraIssue = existingByKey[jiraKey.uppercase()] ?: JiraIssueEntity(
                agent = agent,
                type = JiraIssueType.initiative.name,
                project = GIGAUSAGE_PROJECT,
                jiraKey = jiraKey
            ).apply {
                created = currentDateTime
            }

            jiraIssue.apply {
                jiraId = gigaUsageIssue.jiraId
                jiraUrl = jiraService.getJiraSigmaUrl() + jiraKey
            }
        }

    if (!addOnly) {
        val actualKeys = gigaUsageIssues.map { it.jiraKey.uppercase() }.toSet()
        val obsoleteIssues = existingIssues.filter { it.jiraKey?.uppercase() !in actualKeys }

        if (obsoleteIssues.isNotEmpty()) jiraIssueRepository.deleteAll(obsoleteIssues)
    }

    if (updatedIssues.isNotEmpty()) jiraIssueRepository.saveAll(updatedIssues)

    log.info(
        "GigaUsage synchronization: agentId={}, jiraKey={}, addOnly={}, receivedKeys={}, existingCount={}, savedCount={}",
        agent.id, issue.key, addOnly, gigaUsageIssues.map { it.jiraKey }, existingIssues.size, updatedIssues.size
    )
}

```
