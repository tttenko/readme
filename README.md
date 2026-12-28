```java
package ru.sber.prm.sheduler.jira.updateinitiative.relation

import io.mockk.*
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import ru.sber.prm.dto.jira.SearchIssueDto
import ru.sber.prm.dto.jira.SearchIssueFieldsDto
import ru.sber.prm.dto.jira.SearchIssueLinkDto
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.JiraIssueEntity
import ru.sber.prm.entity.enums.JiraIssueType
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.repository.*
import ru.sber.prm.service.JiraService
import ru.sber.prm.sheduler.jira.common.parsing.EnablerNameNormalizer
import ru.sber.prm.sheduler.jira.common.reference.JiraImportReferenceData
import ru.sber.prm.sheduler.jira.common.resolver.JiraGigaUsageIssueData
import ru.sber.prm.sheduler.jira.common.resolver.JiraGigaUsageIssueResolver
import ru.sber.prm.sheduler.jira.common.resolver.JiraInvolvedResourceResolver
import ru.sber.prm.sheduler.jira.common.resolver.JiraStrategyResolver

class JiraUpdatedInitiativeRelationsServiceTest {

    companion object {
        private const val AGENT_ID = 1L
        private const val CROSSGOAL_KEY = "CROSSGOAL-100"
        private const val PULT_KEY = "PULT-100"
        private const val GIGAUSAGE_KEY = "GIGAUSAGE-100"
        private const val GIGAUSAGE_PROJECT = "gigausage"
        private const val JIRA_URL = "https://jira.test/browse/"
    }

    private val agentRepository = mockk<AIAgentRepository>()
    private val agentStrategyRepository = mockk<AgentStrategyRepository>(relaxed = true)
    private val involvedResourceRepository = mockk<InvolvedResourceRepository>(relaxed = true)
    private val enablerRepository = mockk<EnablerRepository>(relaxed = true)
    private val jiraIssueRepository = mockk<JiraIssueRepository>(relaxed = true)
    private val jiraService = mockk<JiraService>()
    private val strategyResolver = mockk<JiraStrategyResolver>()
    private val involvedResourceResolver = mockk<JiraInvolvedResourceResolver>()
    private val gigaUsageIssueResolver = mockk<JiraGigaUsageIssueResolver>()
    private val enablerNameNormalizer = mockk<EnablerNameNormalizer>()

    private val service = JiraUpdatedInitiativeRelationsService(
        agentRepository = agentRepository,
        agentStrategyRepository = agentStrategyRepository,
        involvedResourceRepository = involvedResourceRepository,
        enablerRepository = enablerRepository,
        jiraIssueRepository = jiraIssueRepository,
        jiraService = jiraService,
        strategyResolver = strategyResolver,
        involvedResourceResolver = involvedResourceResolver,
        gigaUsageIssueResolver = gigaUsageIssueResolver,
        enablerNameNormalizer = enablerNameNormalizer
    )

    private val agent = mockk<AIAgentEntity>()
    private val issue = mockk<SearchIssueDto>()
    private val fields = mockk<SearchIssueFieldsDto>()

    private val savedIssues = mutableListOf<JiraIssueEntity>()
    private val deletedIssues = mutableListOf<JiraIssueEntity>()

    private val referenceData = JiraImportReferenceData(
        strategiesByJiraKey = emptyMap(),
        enablersByNormalizedName = emptyMap(),
        statusesByCode = emptyMap(),
        qualityGates = emptyList(),
        divisionsByLabel = emptyMap(),
        blocksByLabel = emptyMap(),
        initiativeTypesByCode = emptyMap()
    )

    @BeforeEach
    fun setUp() {
        clearAllMocks()

        savedIssues.clear()
        deletedIssues.clear()

        every { agent.id } returns AGENT_ID
        every { agent.agentId } returns CROSSGOAL_KEY

        every { issue.key } returns CROSSGOAL_KEY
        every { issue.fields } returns fields
        every { fields.issuelinks } returns listOf(mockk<SearchIssueLinkDto>(relaxed = true))
        every { fields.customfield_15903 } returns emptyList()

        every { agentRepository.findByIdForUpdate(AGENT_ID) } returns agent

        every { agentStrategyRepository.findAllByAgentId(AGENT_ID) } returns emptyList()
        every { involvedResourceRepository.findAllByAiAgentId(AGENT_ID) } returns emptyList()

        every { strategyResolver.resolveStrategies(issue, referenceData.strategiesByJiraKey) } returns emptyList()
        every { involvedResourceResolver.resolveInvolvedResources(CROSSGOAL_KEY, issue) } returns emptyList()

        every { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) } returns emptyList()

        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(
                AGENT_ID, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
            )
        } returns emptyList()

        every { jiraService.getJiraSigmaUrl() } returns JIRA_URL

        every { jiraIssueRepository.saveAll(any<Iterable<JiraIssueEntity>>()) } answers {
            firstArg<Iterable<JiraIssueEntity>>().toList().also {
                savedIssues.addAll(it)
            }
        }

        every { jiraIssueRepository.deleteAll(any<Iterable<JiraIssueEntity>>()) } answers {
            deletedIssues.addAll(firstArg<Iterable<JiraIssueEntity>>())
            Unit
        }
    }

    @Test
    fun `should add GigaUsage to PULT initiative`() {
        every { agent.agentId } returns PULT_KEY

        every { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) } returns listOf(
            JiraGigaUsageIssueData(jiraId = "1000", jiraKey = GIGAUSAGE_KEY)
        )

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertTrue(result)
        assertEquals(1, savedIssues.size)

        val savedIssue = savedIssues.single()

        assertEquals(GIGAUSAGE_KEY, savedIssue.jiraKey)
        assertEquals("1000", savedIssue.jiraId)
        assertEquals(GIGAUSAGE_PROJECT, savedIssue.project)
        assertEquals(JiraIssueType.initiative.name, savedIssue.type)
        assertEquals(JIRA_URL + GIGAUSAGE_KEY, savedIssue.jiraUrl)
        assertSame(agent, savedIssue.agent)
        assertNotNull(savedIssue.created)

        assertTrue(deletedIssues.isEmpty())

        verify(exactly = 1) { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) }
        verify(exactly = 0) { enablerRepository.deleteAllByAgentId(any()) }
    }

    @Test
    fun `should add new GigaUsage without deleting existing PULT relations`() {
        every { agent.agentId } returns PULT_KEY

        val existingIssue = createGigaUsageIssue("GIGAUSAGE-200")

        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(
                AGENT_ID, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
            )
        } returns listOf(existingIssue)

        every { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) } returns listOf(
            JiraGigaUsageIssueData(jiraId = "1000", jiraKey = GIGAUSAGE_KEY)
        )

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertTrue(result)
        assertEquals(1, savedIssues.size)
        assertEquals(GIGAUSAGE_KEY, savedIssues.single().jiraKey)
        assertTrue(deletedIssues.isEmpty())

        verify(exactly = 0) {
            jiraIssueRepository.deleteAll(any<Iterable<JiraIssueEntity>>())
        }
    }

    @Test
    fun `should not duplicate existing GigaUsage for PULT initiative`() {
        every { agent.agentId } returns PULT_KEY

        val existingIssue = createGigaUsageIssue(GIGAUSAGE_KEY.lowercase())

        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(
                AGENT_ID, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
            )
        } returns listOf(existingIssue)

        every { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) } returns listOf(
            JiraGigaUsageIssueData(jiraId = "1000", jiraKey = GIGAUSAGE_KEY)
        )

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertTrue(result)
        assertTrue(savedIssues.isEmpty())
        assertTrue(deletedIssues.isEmpty())

        verify(exactly = 0) {
            jiraIssueRepository.saveAll(any<Iterable<JiraIssueEntity>>())
        }
    }

    @Test
    fun `should keep existing PULT GigaUsage when Jira has no linked issues`() {
        every { agent.agentId } returns PULT_KEY
        every { fields.issuelinks } returns emptyList()

        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(
                AGENT_ID, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
            )
        } returns listOf(createGigaUsageIssue(GIGAUSAGE_KEY))

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertTrue(result)
        assertTrue(savedIssues.isEmpty())
        assertTrue(deletedIssues.isEmpty())
    }

    @Test
    fun `should add GigaUsage to CROSSGOAL initiative`() {
        every { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) } returns listOf(
            JiraGigaUsageIssueData(jiraId = "1000", jiraKey = GIGAUSAGE_KEY),
            JiraGigaUsageIssueData(jiraId = "2000", jiraKey = "GIGAUSAGE-200")
        )

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertFalse(result)
        assertEquals(2, savedIssues.size)

        assertEquals(
            setOf(GIGAUSAGE_KEY, "GIGAUSAGE-200"),
            savedIssues.map { it.jiraKey }.toSet()
        )

        assertTrue(deletedIssues.isEmpty())

        verify(exactly = 1) {
            enablerRepository.deleteAllByAgentId(AGENT_ID)
        }
    }

    @Test
    fun `should update existing GigaUsage and delete obsolete CROSSGOAL relations`() {
        val existingIssue = createGigaUsageIssue(GIGAUSAGE_KEY)
        val obsoleteIssue = createGigaUsageIssue("GIGAUSAGE-200")

        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(
                AGENT_ID, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
            )
        } returns listOf(existingIssue, obsoleteIssue)

        every { gigaUsageIssueResolver.resolveGigaUsageIssues(issue) } returns listOf(
            JiraGigaUsageIssueData(jiraId = "1000", jiraKey = GIGAUSAGE_KEY),
            JiraGigaUsageIssueData(jiraId = "3000", jiraKey = "GIGAUSAGE-300")
        )

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertFalse(result)
        assertEquals(2, savedIssues.size)
        assertEquals(1, deletedIssues.size)

        assertSame(existingIssue, savedIssues.first())
        assertEquals("1000", existingIssue.jiraId)
        assertEquals(JIRA_URL + GIGAUSAGE_KEY, existingIssue.jiraUrl)

        assertEquals("GIGAUSAGE-300", savedIssues.last().jiraKey)
        assertSame(obsoleteIssue, deletedIssues.single())
    }

    @Test
    fun `should delete obsolete CROSSGOAL relations when Jira returns empty links`() {
        every { fields.issuelinks } returns emptyList()

        val existingIssue = createGigaUsageIssue(GIGAUSAGE_KEY)

        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(
                AGENT_ID, JiraIssueType.initiative.name, GIGAUSAGE_PROJECT
            )
        } returns listOf(existingIssue)

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertFalse(result)
        assertTrue(savedIssues.isEmpty())
        assertEquals(1, deletedIssues.size)
        assertSame(existingIssue, deletedIssues.single())
    }

    @Test
    fun `should keep GigaUsage relations when Jira issuelinks field is missing`() {
        every { fields.issuelinks } returns null

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertFalse(result)
        assertTrue(savedIssues.isEmpty())
        assertTrue(deletedIssues.isEmpty())

        verify(exactly = 0) {
            gigaUsageIssueResolver.resolveGigaUsageIssues(any())
        }

        verify(exactly = 0) {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(any(), any(), any())
        }

        verify(exactly = 0) {
            jiraIssueRepository.deleteAll(any<Iterable<JiraIssueEntity>>())
        }
    }

    @Test
    fun `should throw exception when initiative is not found`() {
        every { agentRepository.findByIdForUpdate(AGENT_ID) } returns null

        assertThrows(AiBadRequestException::class.java) {
            service.updateRelations(AGENT_ID, issue, referenceData)
        }

        verify(exactly = 0) {
            gigaUsageIssueResolver.resolveGigaUsageIssues(any())
        }
    }

    @Test
    fun `should update strategies and resources for PULT initiative`() {
        every { agent.agentId } returns PULT_KEY

        val result = service.updateRelations(AGENT_ID, issue, referenceData)

        assertTrue(result)

        verify(exactly = 1) {
            strategyResolver.resolveStrategies(issue, referenceData.strategiesByJiraKey)
        }

        verify(exactly = 1) {
            involvedResourceResolver.resolveInvolvedResources(CROSSGOAL_KEY, issue)
        }

        verify(exactly = 0) {
            enablerRepository.deleteAllByAgentId(any())
        }
    }

    private fun createGigaUsageIssue(jiraKey: String): JiraIssueEntity {
        return JiraIssueEntity(
            agent = agent,
            project = GIGAUSAGE_PROJECT,
            type = JiraIssueType.initiative.name,
            jiraKey = jiraKey
        )
    }
}
```
