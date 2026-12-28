```java

@Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = [Exception::class])
fun updateRelations(agentId: Long, issue: SearchIssueDto, referenceData: JiraImportReferenceData): Boolean {
    val agent = agentRepository.findByIdForUpdate(agentId)
        ?: throw AiBadRequestException(
            errorCode = INITIATIVE_NOT_FOUND,
            message = "Initiative not found: agentId=$agentId"
        )

    val jiraKey = requireNotNull(issue.key) { "Jira initiative key is missing: agentId=$agentId" }

    updateStrategies(agent, issue, referenceData)
    updateInvolvedResources(agent, issue, jiraKey)

    val createdInPult = agent.agentId?.contains("PULT", ignoreCase = true) == true

    if (!createdInPult) {
        updateEnablers(agent, issue, referenceData)
    }

    updateGigaUsageIssues(agent, issue, addOnly = createdInPult)

    return createdInPult
}

```
