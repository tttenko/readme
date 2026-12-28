```java

package ru.sber.prm.service

import feign.FeignException
import feign.Request
import io.mockk.*
import io.mockk.impl.annotations.MockK
import net.javacrumbs.shedlock.core.DefaultLockingTaskExecutor
import net.javacrumbs.shedlock.core.LockProvider
import net.javacrumbs.shedlock.core.SimpleLock
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import ru.sber.prm.dto.IssueDto
import ru.sber.prm.dto.JiraCheckboxOption
import ru.sber.prm.dto.agent.JiraSyncStatusDto
import ru.sber.prm.dto.jira.GetIssueFields
import ru.sber.prm.dto.jira.GetIssueLinkResponse
import ru.sber.prm.dto.jira.GetIssueSimpleResponse
import ru.sber.prm.dto.jira.GetIssueStatusResponse
import ru.sber.prm.entity.*
import ru.sber.prm.entity.enums.JiraChangeType
import ru.sber.prm.entity.enums.JiraIssueType
import ru.sber.prm.entity.enums.JiraTransitionDirection
import ru.sber.prm.entity.enums.QualityGateType
import ru.sber.prm.repository.*
import ru.sber.prm.service.aiagent.AIAgentService
import ru.sber.prm.service.references.QualityGateService
import ru.sber.prm.sheduler.PultToJIraSyncScheduler
import tools.jackson.databind.json.JsonMapper
import java.math.BigDecimal
import java.time.Duration
import java.time.LocalDateTime
import java.util.*
import java.util.concurrent.CountDownLatch
import java.util.concurrent.Executors
import java.util.concurrent.TimeUnit
import java.util.concurrent.atomic.AtomicBoolean
import kotlin.test.assertEquals
import kotlin.test.assertNotNull
import kotlin.test.assertTrue

internal class SchedulerImplTest {

    @MockK
    private lateinit var agentRepository: AIAgentRepository

    @MockK(relaxed = true)
    private lateinit var agentService: AIAgentService

    @MockK
    private lateinit var jiraIssueRepository: JiraIssueRepository

    @MockK
    private lateinit var qualityGateService: QualityGateService

    @MockK
    private lateinit var statusRepository: StatusRepository

    @MockK
    private lateinit var agentStrategyRepository: AgentStrategyRepository

    @MockK
    private lateinit var errorTraceService: ErrorTraceService

    @MockK
    private lateinit var jiraService: JiraService

    @MockK(relaxed = true)
    private lateinit var jiraChangeRepository: JiraChangeRepository

    @MockK(relaxed = true)
    private lateinit var agentStatusSlaRepository: AgentStatusSlaRepository

    @MockK(relaxed = true)
    private lateinit var strategyRepository: StrategyRepository

    @MockK(relaxed = true)
    private lateinit var enablerRepository: EnablerRepository

    @MockK
    private lateinit var lockProvider: LockProvider

    @MockK
    private lateinit var schedulerLock: SimpleLock

    private val jsonMapper = JsonMapper.builder().build()
    private lateinit var scheduler: PultToJIraSyncScheduler

    @BeforeEach
    fun setUp() {
        MockKAnnotations.init(this)
        every { lockProvider.lock(any()) } returns Optional.of(schedulerLock)
        every { schedulerLock.unlock() } just Runs

        scheduler = PultToJIraSyncScheduler(
            agentRepository = agentRepository,
            agentService = agentService,
            jiraIssueRepository = jiraIssueRepository,
            enablerRepository = enablerRepository,
            qualityGateService = qualityGateService,
            statusRepository = statusRepository,
            agentStrategyRepository = agentStrategyRepository,
            jiraChangeRepository = jiraChangeRepository,
            agentStatusSlaRepository = agentStatusSlaRepository,
            strategyRepository = strategyRepository,
            jiraService = jiraService,
            errorTraceService = errorTraceService,
            lockingTaskExecutor = DefaultLockingTaskExecutor(lockProvider),
            lockAtLeastFor = Duration.ofSeconds(10),
            lockAtMostFor = Duration.ofMinutes(30),
        )

        every { agentRepository.findAllPendingJiraUpdate() } returns emptyList()
        every { enablerRepository.findAll() } returns emptyList()
        every { errorTraceService.saveErrorFromFeignException(any(), any()) } returns ErrorTraceEntity()
        every { errorTraceService.deleteByAgentId(any()) } just Runs
        every { agentRepository.updateJiraSyncStatus(any()) } just Runs
        every { qualityGateService.getAllLessThanStatus(any()) } returns emptyList()
        every { qualityGateService.findAll() } returns emptyList()
        every { jiraIssueRepository.findAllByParentIdAndType(any(), "task") } returns emptyList()
        every { agentStrategyRepository.saveAndFlush(any<AgentStrategyEntity>()) } answers { firstArg() }
        every { jiraIssueRepository.saveAndFlush(any<JiraIssueEntity>()) } answers { firstArg() }
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, any()) } answers {
            val agent = secondArg<AIAgentEntity>()
            JiraIssueEntity(agent = agent, type = "epic", jiraKey = "EPIC-1", jiraLink = "done")
        }
        every { jiraService.createJiraIssueLink(any(), any()) } just Runs
        every { jiraService.updateJiraIssue(any(), any()) } just Runs
    }

    private fun setInternalField(instance: Any, fieldName: String, value: Any) {
        val field = instance.javaClass.getDeclaredField(fieldName)
        field.isAccessible = true
        field.set(instance, value)
    }

    @Test
    fun `should skip both manual and scheduled runs when the lock is held`() {
        every { lockProvider.lock(any()) } returns Optional.empty<SimpleLock>()

        scheduler.sendAgentsToJira()
        scheduler.sendAgentsToJiraAsync()

        verify(exactly = 2) { lockProvider.lock(match { it.name == "JiraSyncScheduler" }) }
        verify { listOf(agentService, agentRepository, jiraService) wasNot Called }
        verify(exactly = 0) { schedulerLock.unlock() }
    }

    @Test
    fun `should process a pending agent only once when manual launch overlaps cron`() {
        val agent = mockAgent(2454L)
        mockInitAndEpic(agent)
        val cronStarted = CountDownLatch(1)
        val resumeCron = CountDownLatch(1)
        val locked = AtomicBoolean(false)

        // Первый запуск удерживает блокировку, пока второй пытается её получить.
        every { lockProvider.lock(any()) } answers {
            if (locked.compareAndSet(false, true)) Optional.of(schedulerLock) else Optional.empty<SimpleLock>()
        }
        every { schedulerLock.unlock() } answers {
            locked.set(false)
        }
        every { agentRepository.findAllWithPultIdAndPending() } answers {
            cronStarted.countDown()
            check(resumeCron.await(10, TimeUnit.SECONDS)) { "Истекло время ожидания ручного запуска" }
            listOf(agent)
        }
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false

        val worker = Executors.newSingleThreadExecutor()
        try {
            val cron = worker.submit(Runnable { scheduler.sendAgentsToJira() })
            assertTrue(cronStarted.await(10, TimeUnit.SECONDS), "Запуск по расписанию не начался")
            // Без Spring-прокси вызов @Async выполняется в текущем потоке.
            scheduler.sendAgentsToJiraAsync()
            assertTrue(locked.get(), "Ручной запуск освободил блокировку активного шедулера")
            resumeCron.countDown()
            cron.get(10, TimeUnit.SECONDS)
        } finally {
            resumeCron.countDown()
            worker.shutdownNow()
        }

        verify(exactly = 2) { lockProvider.lock(match { it.name == "JiraSyncScheduler" }) }
        verify(exactly = 1) { agentService.refreshJiraStatuses() }
        verify(exactly = 1) { agentRepository.findAllWithPultIdAndPending() }
        verify(exactly = 1) { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) }
        verify(exactly = 1) { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) }
        verify(exactly = 1) { agentRepository.updateJiraSyncStatus(match { it.jiraStatus == "done" }) }
        verify(exactly = 1) { schedulerLock.unlock() }
    }

    @Test
    fun `should release lock when manual synchronization fails before loading agents`() {
        every { agentService.refreshJiraStatuses() } throws IllegalStateException("Refresh failed")

        scheduler.sendAgentsToJiraAsync()

        verifyOrder {
            lockProvider.lock(match { it.name == "JiraSyncScheduler" })
            agentService.refreshJiraStatuses()
            schedulerLock.unlock()
        }
        verify { listOf(agentRepository, jiraService) wasNot Called }
    }

    @Test
    fun `should set jiraStatus and jiraUpdated field`() {
        // Given
        val agentId = 1L
        val agent = mockAgent(agentId)
            .apply { this.agentStatus = StatusEntity().apply { id = 2L } }

        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "CROSSGOAL-1"
        )
        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "CROSSGOAL-2",
            jiraLink = "done"
        ).apply { id = 1L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraChangeRepository.existsByAgentId(agentId) } returns false
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { agentRepository.saveAndFlush(agent) } returns agent

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) }
        verify(exactly = 1) { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) }
        val update = slot<JiraSyncStatusDto>()
        verify(exactly = 1) { agentRepository.updateJiraSyncStatus(capture(update)) }
        assertEquals("done", update.captured.jiraStatus)
        assertEquals(0, update.captured.jiraErrorCount)
        assertNotNull(update.captured.jiraUpdated)
        verify(exactly = 1) { errorTraceService.deleteByAgentId(agentId) }
    }

    @Test
    fun `should refresh Jira statuses before loading pending agents`() {
        every { agentRepository.findAllWithPultIdAndPending() } returns emptyList()

        scheduler.sendAgentsToJira()

        verifyOrder {
            lockProvider.lock(match { it.name == "JiraSyncScheduler" })
            agentService.refreshJiraStatuses()
            agentRepository.findAllWithPultIdAndPending()
            agentRepository.findAllPendingJiraUpdate()
            schedulerLock.unlock()
        }
    }

    @Test
    fun `should update enablers when initiative already exists`() {
        val agent = mockAgent(1L).apply {
            agentStatus = StatusEntity().apply { id = 2L }
            enablers = mutableSetOf(EnablerEntity().apply {
                id = 1L
                name = "Enabler"
            })
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val epic = JiraIssueEntity(agent = agent, type = "epic", jiraKey = "CROSSGOAL-2", jiraLink = "done")
            .apply { id = 2L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { enablerRepository.findAll() } returns agent.enablers.toList()
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(epic.id, "task") } returns emptyList()
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraService.updateJiraIssue(any(), any()) }
    }

    @Test
    fun `should update initiative and delete processed jira changes`() {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }
        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "CROSSGOAL-1",
            project = "crossgoal",
        )
        val change = JiraChangeEntity(
            agent = agent,
            changeType = JiraChangeType.initiative,
            payload = jsonMapper.readTree("""{"agentName":"New name"}"""),
            created = LocalDateTime.now().minusMinutes(1),
        )

        every { agentRepository.findAllWithPultIdAndPending() } returns emptyList()
        every { agentRepository.findAllPendingJiraUpdate() } returns listOf(agent)
        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(agent.id, "initiative", "crossgoal")
        } returns listOf(initiative)
        every { jiraService.getIssue("CROSSGOAL-1", any()) } returns IssueDto(fields = GetIssueFields())
        every { jiraChangeRepository.findAllForProcessing(agent.id, any()) } returns listOf(change)
        every { jiraService.updateJiraIssue("CROSSGOAL-1", mapOf("summary" to agent.agentName)) } just Runs
        every { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiative, any()) } just Runs
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent

        scheduler.sendAgentsToJira()

        assertEquals("done", agent.jiraStatus)
        verify(exactly = 1) { jiraService.updateJiraIssue("CROSSGOAL-1", mapOf("summary" to agent.agentName)) }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiative, any()) }
    }

    @Test
    fun `should clear jira changes and status when initiative key is absent`() {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }

        every { agentRepository.findAllWithPultIdAndPending() } returns emptyList()
        every { agentRepository.findAllPendingJiraUpdate() } returns listOf(agent)
        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(agent.id, "initiative", "crossgoal")
        } returns emptyList()
        every { jiraChangeRepository.deleteAllByAgentId(agent.id) } just Runs
        every { agentRepository.saveAndFlush(agent) } returns agent

        scheduler.sendAgentsToJira()

        assertEquals(null, agent.jiraStatus)
        verify(exactly = 1) { jiraChangeRepository.deleteAllByAgentId(agent.id) }
    }

    @Test
    fun `should create task links for agent strategies`() {
        // Given
        val agentId = 1L
        val agent = mockAgent(agentId)
        val strategy = AgentStrategyEntity().apply {
            jiraLink = "not_done"
            this.strategy = StrategyEntity().apply { jiraIssue = "STRAT-1" }
        }.apply { id = AgentStrategyId(agentId, 1L) }
        agent.agentStrategies = mutableSetOf(strategy)

        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "INIT-1",
            jiraId = "1001"
        )

        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "EPIC-1",
            jiraLink = "not_done",
            jiraId = "1002"
        ).apply { id = 100L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { agentRepository.saveAndFlush(agent) } returns agent
        // When
        scheduler.sendAgentsToJira()
        // Then
        // Должно быть 2 вызова: для связи стратегии с инициативой и инициативы с эпиком
        verify(exactly = 2) { jiraService.createJiraIssueLink(any(), any()) }
    }

    @Test
    fun `should create missing quality gate tasks in correct order`() {
        // Given
        val agent = mockAgent(1L)
        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "EPIC-1",
            jiraId = "1001"
        ).apply { id = 1L }

        val existingTask = JiraIssueEntity(
            qualityGate = QualityGateEntity(code = "qg2"),
            parentId = 1L,
            type = "task",
            jiraKey = "TASK-1",
            jiraId = "1002"
        )

        val qg1 = QualityGateEntity(code = "qg1", name = "QG1", ordering = 1)
        val qg2 = QualityGateEntity(code = "qg2", name = "QG2", ordering = 2)
        val qg3 = QualityGateEntity(code = "qg3", name = "QG3", ordering = 3)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "INIT-1")
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(epic.id, "task") } returns listOf(existingTask)
        every { qualityGateService.findAll() } returns listOf(qg3, qg1, qg2)

        every { jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg1) } returns JiraIssueEntity(agent = agent, type = "task", jiraKey = "TASK-QG1")
        every { jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg3) } returns JiraIssueEntity(agent = agent, type = "task", jiraKey = "TASK-QG3")

        every { agentRepository.saveAndFlush(agent) } returns agent
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false

        // When
        scheduler.sendAgentsToJira()

        // Then
        verifyOrder {
            jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg1)
            jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg3)
        }
        verify(exactly = 1) { jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg1) }
        verify(exactly = 1) { jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg3) }
        verify(exactly = 0) { jiraService.createJiraIssue(JiraIssueType.task, agent, epic, qg2) }
    }

    @Test
    fun `should not move a completed quality gate task`() {
        val agent = mockAgent(1L).apply {
            agentStatus = StatusEntity().apply { code = "pilot" }
        }
        val (_, epic) = mockInitAndEpic(agent)
        val previousStatus = StatusEntity().apply { code = "analysis" }
        val task = statusTask(agent, "TASK-1", previousStatus)
        val gate = requireNotNull(task.qualityGate)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraIssueRepository.findAllByParentIdAndType(epic.id, "task") } returns listOf(task)
        every { qualityGateService.findAll() } returns listOf(gate)
        every { qualityGateService.getAllLessThanStatus(any()) } returns listOf(gate)
        every { jiraService.getIssue("TASK-1", listOf("status")) } returns
                IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "10110", name = "Done")))

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraService.getIssue("TASK-1", listOf("status")) }
        verify(exactly = 0) { jiraService.moveJiraIssue(any(), any(), any()) }
        verify(exactly = 1) { agentRepository.updateJiraSyncStatus(match { it.jiraStatus == "done" }) }
    }

    @Test
    fun `should save error trace on Feign 500 exception`() {
        // Given
        val agent = mockAgent(1L)
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.InternalServerError("Internal Server Error", request, null, null)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws exception

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(1L)) }
    }

    @Test
    fun `should not increment error count or save error trace on Feign 429 exception`() {
        // Given
        val agent = mockAgent(1L).apply { jiraErrorCount = 4 }
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.TooManyRequests("Too Many Requests", request, null, null)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws exception

        // When
        scheduler.sendAgentsToJira()

        // Then
        assertEquals(4, agent.jiraErrorCount)
        assertEquals("pending", agent.jiraStatus)
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), any()) }
    }

    @Test
    fun `should keep pendingUpdate and error count on Feign 429 during update`() {
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            jiraErrorCount = 4
        }
        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "CROSSGOAL-1",
            project = "crossgoal",
        )
        val request = Request.create(Request.HttpMethod.GET, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.TooManyRequests("Too Many Requests", request, null, null)

        every { agentRepository.findAllWithPultIdAndPending() } returns emptyList()
        every { agentRepository.findAllPendingJiraUpdate() } returns listOf(agent)
        every {
            jiraIssueRepository.findByAgentIdAndTypeAndProject(agent.id, "initiative", "crossgoal")
        } returns listOf(initiative)
        every { jiraService.getIssue("CROSSGOAL-1", any()) } throws exception
        every { agentRepository.saveAndFlush(agent) } returns agent

        scheduler.sendAgentsToJira()

        assertEquals("pendingUpdate", agent.jiraStatus)
        assertEquals(4, agent.jiraErrorCount)
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), any()) }
    }

    @Test
    fun `should save error traces for all agents with Feign exceptions`() {
        // Given
        val agent1 = mockAgent(1L)
        val agent2 = mockAgent(2L)
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.InternalServerError("Internal Server Error", request, null, null)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent1, agent2)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent1) } throws exception
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent2) } throws exception

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(1L)) }
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(2L)) }
    }

    @Test
    fun `should move matching quality gate tasks forward`() {
        // Given
        val agent = mockAgent(1L).apply {
            agentStatus = StatusEntity().apply {
                id = 3L
                code = "pilot"
                ordering = 3
            }
        }

        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "INIT-1",
            jiraId = "1001"
        )

        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "EPIC-1",
            jiraLink = "done",
            jiraId = "1002"
        ).apply { id = 1L }

        val qualityGateDev = QualityGateEntity().apply {
            code = "dev"
            name = "Dev Gate"
            status = StatusEntity().apply { id = 1L; code = "dev" }
        }

        val qualityGateAnalysis = QualityGateEntity().apply {
            code = "analysis"
            name = "Analysis Gate"
            status = StatusEntity().apply { id = 2L; code = "analysis" }
        }

        val taskDev = JiraIssueEntity(
            agent = agent,
            jiraKey = "TASK-DEV",
            jiraId = "1003",
            qualityGate = qualityGateDev,
            parentId = 1L,
            type = "task",
            jiraTransition = "todo"
        ).apply { id = 10L }

        val taskAnalysis = JiraIssueEntity(
            agent = agent,
            jiraKey = "TASK-ANALYSIS",
            jiraId = "1004",
            qualityGate = qualityGateAnalysis,
            parentId = 1L,
            type = "task",
            jiraTransition = "todo"
        ).apply { id = 11L }

        val jiraStatusDev = JiraStatusEntity().apply { id = "10111" }
        val jiraStatusAnalysis = JiraStatusEntity().apply { id = "10112" }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraIssueRepository.findAllByParentIdAndType(1L, "task") } returns listOf(taskDev, taskAnalysis)
        every { qualityGateService.getAllLessThanStatus(any()) } returns listOf(qualityGateDev, qualityGateAnalysis)
        every { qualityGateService.findAll() } returns listOf(qualityGateDev, qualityGateAnalysis)
        every { jiraService.getIssue("TASK-DEV", listOf("status")) } returns IssueDto(
            fields = GetIssueFields(
                status = GetIssueStatusResponse(
                    id = "10111",
                    name = "In Progress"
                )
            )
        )

        every { jiraService.getIssue("TASK-ANALYSIS", listOf("status")) } returns IssueDto(
            fields = GetIssueFields(
                status = GetIssueStatusResponse(
                    id = "10112",
                    name = "In Progress"
                )
            )
        )
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraService.getJiraStatuses() } returns listOf(jiraStatusDev, jiraStatusAnalysis)
        every { jiraService.moveJiraIssue(taskDev, "10111", JiraTransitionDirection.forward) } just Runs
        every { jiraService.moveJiraIssue(taskAnalysis, "10112", JiraTransitionDirection.forward) } just Runs
        every { agentRepository.saveAndFlush(agent) } returns agent

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { jiraService.moveJiraIssue(taskDev, "10111", JiraTransitionDirection.forward) }
        verify(exactly = 1) { jiraService.moveJiraIssue(taskAnalysis, "10112", JiraTransitionDirection.forward) }
    }

    @Test
    fun `should handle agent with null status`() {
        val agent = mockAgent(1L).apply {
            agentStatus = null
        }
        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "CROSSGOAL-1",
        ).apply { id = 1L }

        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "CROSSGOAL-2",
            jiraLink = "done",
        ).apply { id = 2L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { qualityGateService.findAll(any()) } returns emptyList()
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every {
            jiraIssueRepository.findAllByParentIdAndType(2L, "task")
        } returns emptyList()
        scheduler.sendAgentsToJira()
        verify(exactly = 1) {
            jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent)
        }
        verify(exactly = 1) {
            jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent)
        }
    }

    @Test
    fun `should stop scheduler when jiraError500 reaches error500MaxCount`() {
        // Given
        val agent1 = mockAgent(1L)
        val agent2 = mockAgent(2L)
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.InternalServerError("Internal Server Error", request, null, null)

        setInternalField(scheduler, "error500MaxCount", 1) // scheduler stops after first 500

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent1, agent2)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent1) } throws exception
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent2) } throws exception

        // When
        scheduler.sendAgentsToJira()

        // Then - scheduler stops after agent1 due to jiraError500 >= error500MaxCount (1)
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(1L)) }
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), eq(2L)) }
    }

    @Test
    fun `should keep pending status after the first Feign 500 error`() {
        // Given
        val agent = mockAgent(1L)
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.InternalServerError("Internal Server Error", request, null, null)

        // First call: agent has error count 0, after error becomes 1, still pending
        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws exception
        every { agentRepository.updateJiraSyncStatus(any()) } answers {
            val dto = firstArg<JiraSyncStatusDto>()
            agent.jiraErrorCount = dto.jiraErrorCount
            agent.jiraStatus = dto.jiraStatus
        }

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(1L)) }
        assertEquals(1, agent.jiraErrorCount)
        assertEquals("pending", agent.jiraStatus)
    }

    @Test
    fun `should set jiraStatus to error when error count reaches initiativeErrorMaxCount`() {
        // Given
        val agent = mockAgent(1L)
        agent.jiraErrorCount = 10 // Already at max
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.InternalServerError("Internal Server Error", request, null, null)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws exception
        every { agentRepository.updateJiraSyncStatus(any()) } answers {
            val dto = firstArg<JiraSyncStatusDto>()
            agent.jiraErrorCount = dto.jiraErrorCount
            agent.jiraStatus = dto.jiraStatus
        }

        // When
        scheduler.sendAgentsToJira()

        // Then - should be set to "error" since count >= initiativeErrorMaxCount (10)
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(1L)) }
        assertEquals("error", agent.jiraStatus)
    }

    @Test
    fun `should skip strategy link when jiraLink is already done`() {
        // Given
        val agent = mockAgent(1L)
        val strategy = AgentStrategyEntity().apply {
            jiraLink = "done"
            this.strategy = StrategyEntity().apply { jiraIssue = "STRAT-1" }
        }.apply { id = AgentStrategyId(agent.id, 1L) }
        agent.agentStrategies = mutableSetOf(strategy)

        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "INIT-1",
            jiraId = "1001"
        )

        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "EPIC-1",
            jiraLink = "done",
            jiraId = "1002"
        ).apply { id = 100L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(100L, "task") } returns emptyList()
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent
        every { agentStrategyRepository.saveAndFlush(any<AgentStrategyEntity>()) } returns strategy

        // When
        scheduler.sendAgentsToJira()

        // Then - should NOT create any links since all are already "done"
        verify(exactly = 0) { jiraService.createJiraIssueLink(any(), any()) }
    }

    @Test
    fun `should persist pending status without resetting the error counter on Feign 429`() {
        val agent = mockAgent(1L).apply { jiraErrorCount = 4 }
        val request = Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.TooManyRequests("Too Many Requests", request, null, null)
        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws exception

        scheduler.sendAgentsToJira()

        verify(exactly = 1) {
            agentRepository.updateJiraSyncStatus(match { it.jiraStatus == "pending" && (it.jiraErrorCount == null || it.jiraErrorCount == 4) })
        }
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), any()) }
    }

    @Test
    fun `should handle Feign 400 exception (Bad Request)`() {
        // Given
        val agent = mockAgent(1L)
        val request =
            Request.create(Request.HttpMethod.POST, "http://jira/issue", emptyMap(), Request.Body.empty(), null)
        val exception = FeignException.BadRequest("Bad Request", request, null, null)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws exception

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), eq(1L)) }
    }

    @Test
    fun `should create task links for epics when not already linked`() {
        // Given
        val agent = mockAgent(1L)
        val strategy = AgentStrategyEntity().apply {
            jiraLink = "not_done"
            this.strategy = StrategyEntity().apply { jiraIssue = "STRAT-1" }
        }.apply { id = AgentStrategyId(agent.id, 1L) }
        agent.agentStrategies = mutableSetOf(strategy)

        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "INIT-1",
            jiraId = "1001"
        )

        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "EPIC-1",
            jiraLink = "not_done",
            jiraId = "1002"
        ).apply { id = 100L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(100L, "task") } returns emptyList()
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent
        every { agentStrategyRepository.saveAndFlush(any<AgentStrategyEntity>()) } returns strategy

        // When
        scheduler.sendAgentsToJira()

        // Then - should create 2 links: strategy->initiative and epic->initiative
        verify(exactly = 2) { jiraService.createJiraIssueLink(any(), any()) }
    }

    @Test
    fun `should delete error traces after successful sync`() {
        // Given
        val agent = mockAgent(1L)

        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val epic = JiraIssueEntity(agent = agent, type = "epic", jiraKey = "CROSSGOAL-2", jiraLink = "done")
            .apply { id = 1L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(epic.id, "task") } returns emptyList()
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent

        // When
        scheduler.sendAgentsToJira()

        // Then
        verify(exactly = 1) { errorTraceService.deleteByAgentId(1L) }
    }

    @Test
    fun `should clear jiraErrorCount after successful sync`() {
        val agent = mockAgent(1L)
        agent.jiraErrorCount = 5
        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "CROSSGOAL-1",
        ).apply { id = 1L }

        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "CROSSGOAL-2",
            jiraLink = "done",
        ).apply { id = 2L }

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(epic.id, "task") } returns emptyList()
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent
        every { agentRepository.updateJiraSyncStatus(any()) } answers {
            val dto = firstArg<JiraSyncStatusDto>()
            agent.jiraErrorCount = dto.jiraErrorCount ?: 0
            agent.jiraStatus = dto.jiraStatus
        }

        scheduler.sendAgentsToJira()

        assertEquals(0, agent.jiraErrorCount)
        assertEquals("done", agent.jiraStatus)
    }

    @Test
    fun `should record an initiative creation failure during manual synchronization`() {
        // Given
        val agent = mockAgent(1L)

        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } throws RuntimeException("Test exception")

        // When - calling async method (synchronous in test context)
        scheduler.sendAgentsToJiraAsync()

        verify(exactly = 1) { errorTraceService.saveErrorFromFeignException(any(), agent.id) }
        verify(exactly = 1) { schedulerLock.unlock() }
        verify(exactly = 1) { agentRepository.findAllWithPultIdAndPending() }
    }

    @Test
    fun `should update enablers after creating initiative`() {
        val selectedEnabler = EnablerEntity().apply {
            id = 1L
            name = "Selected"
        }
        val unselectedEnabler = EnablerEntity().apply {
            id = 2L
            name = "Unselected"
        }
        val agent = mockAgent(1L).apply {
            agentStatus = StatusEntity().apply { id = 2L }
            enablers = mutableSetOf(selectedEnabler)
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "CROSSGOAL-2",
            jiraLink = "done",
        ).apply { id = 2L }

        every { enablerRepository.findAll() } returns listOf(selectedEnabler, unselectedEnabler)
        every { agentRepository.findAllWithPultIdAndPending() } returns listOf(agent)
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        every { jiraIssueRepository.findAllByParentIdAndType(epic.id, "task") } returns emptyList()
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent

        scheduler.sendAgentsToJira()

        verify(exactly = 1) {
            jiraService.updateJiraIssue(
                "CROSSGOAL-1",
                mapOf(
                    "customfield_15903" to listOf(
                        JiraCheckboxOption("Selected", true),
                        JiraCheckboxOption("Unselected", false),
                    )
                ),
            )
        }
    }

    @Test
    fun `should update planned date for status task`() {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val status = StatusEntity().apply {
            code = "analysis"
            ordering = 20L
        }
        val task = JiraIssueEntity(
            agent = agent,
            type = "task",
            jiraKey = "CROSSGOAL-2",
            qualityGate = QualityGateEntity(
                code = "analysis",
                type = QualityGateType.status,
                status = status,
            ),
        )
        val plannedDate = LocalDateTime.of(2026, 6, 13, 14, 7)
        val sla = AgentStatusSlaEntity().apply {
            agentStatus = status
            this.plannedDate = plannedDate
        }
        val change = jiraChange(
            agent,
            JiraChangeType.plannedDate,
            """{"statusSla":[{"status":"analysis","plannedDate":"2026-06-13T11:07:00Z"}]}""",
        )

        mockPendingUpdateRun(agent, initiative, listOf(change), listOf(task))
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns listOf(sla)

        scheduler.sendAgentsToJira()

        verify(exactly = 1) {
            jiraService.updateJiraIssue(
                "CROSSGOAL-2",
                mapOf("customfield_16701" to "2026-06-13T14:07:00.000+0300"),
            )
        }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.plannedDate, any()) }
        assertEquals("done", agent.jiraStatus)
    }

    @Test
    fun `should move current status task from todo to inProgress`() {
        val currentStatus = StatusEntity().apply {
            id = 2L
            code = "analysis"
            ordering = 20L
        }
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            agentStatus = currentStatus
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val task = JiraIssueEntity(
            agent = agent,
            type = "task",
            jiraKey = "CROSSGOAL-2",
            qualityGate = QualityGateEntity(
                code = "analysis",
                type = QualityGateType.status,
                status = currentStatus,
            ),
        )
        val change = jiraChange(agent, JiraChangeType.status, "{}")

        mockPendingUpdateRun(agent, initiative, listOf(change), listOf(task))
        every { statusRepository.findAllByDisabledIsFalse() } returns listOf(currentStatus)
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns emptyList()
        every {
            jiraService.getIssue("CROSSGOAL-2", listOf("status", "customfield_16701"))
        } returnsMany listOf(
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "10109"))),
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "3"))),
        )
        every {
            jiraService.moveJiraIssue(task, "10109", JiraTransitionDirection.forward)
        } just Runs

        scheduler.sendAgentsToJira()

        verify(exactly = 1) {
            jiraService.moveJiraIssue(task, "10109", JiraTransitionDirection.forward)
        }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.status, any()) }
        assertEquals("done", agent.jiraStatus)
    }

    @Test
    fun `should complete targetSolution without planned date`() {
        val currentStatus = StatusEntity().apply {
            id = 5L
            code = "targetSolution"
            ordering = 50L
        }
        val agent = mockAgent(1530L).apply {
            jiraStatus = "pendingUpdate"
            jiraErrorCount = 2
            agentStatus = currentStatus
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val task = statusTask(agent, "CROSSGOAL-2", currentStatus)
        val sla = AgentStatusSlaEntity().apply {
            agentStatus = currentStatus
            plannedDate = null
            completedDate = LocalDateTime.of(2026, 6, 13, 14, 7)
        }
        val statusChange = jiraChange(agent, JiraChangeType.status, "{}")
        val plannedDateChange = jiraChange(
            agent,
            JiraChangeType.plannedDate,
            """{"statusSla":[{"status":"targetSolution","plannedDate":null}]}""",
        )

        mockPendingUpdateRun(agent, initiative, listOf(statusChange, plannedDateChange), listOf(task))
        every { statusRepository.findAllByDisabledIsFalse() } returns listOf(currentStatus)
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns listOf(sla)
        every {
            jiraService.getIssue("CROSSGOAL-2", listOf("status", "customfield_16701"))
        } returnsMany listOf(
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "3"))),
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "10110"))),
        )
        every { jiraService.moveJiraIssue(task, "3", JiraTransitionDirection.forward) } just Runs

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraService.moveJiraIssue(task, "3", JiraTransitionDirection.forward) }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.status, any()) }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.plannedDate, any()) }
        verify(exactly = 0) { jiraService.updateJiraIssue(any(), any()) }
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), any()) }
        assertEquals("done", agent.jiraStatus)
        assertEquals(0, agent.jiraErrorCount)
        assertNotNull(agent.jiraUpdated)
    }

    @Test
    fun `should not complete unfinished targetSolution without planned date`() {
        val currentStatus = StatusEntity().apply {
            id = 5L
            code = "targetSolution"
            ordering = 50L
        }
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            agentStatus = currentStatus
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val task = statusTask(agent, "CROSSGOAL-2", currentStatus)
        val sla = AgentStatusSlaEntity().apply {
            agentStatus = currentStatus
            plannedDate = null
            completedDate = null
        }
        val statusChange = jiraChange(agent, JiraChangeType.status, "{}")
        val plannedDateChange = jiraChange(
            agent,
            JiraChangeType.plannedDate,
            """{"statusSla":[{"status":"targetSolution","plannedDate":null}]}""",
        )

        mockPendingUpdateRun(agent, initiative, listOf(statusChange, plannedDateChange), listOf(task))
        every { statusRepository.findAllByDisabledIsFalse() } returns listOf(currentStatus)
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns listOf(sla)
        every {
            jiraService.getIssue("CROSSGOAL-2", listOf("status", "customfield_16701"))
        } returnsMany listOf(
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "10109"))),
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "3"))),
        )
        every { jiraService.moveJiraIssue(task, "10109", JiraTransitionDirection.forward) } just Runs

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraService.moveJiraIssue(task, "10109", JiraTransitionDirection.forward) }
        verify(exactly = 0) { jiraService.moveJiraIssue(task, "3", any()) }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.status, any()) }
        verify(exactly = 0) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.plannedDate, any()) }
        verify(exactly = 0) { jiraService.updateJiraIssue(any(), any()) }
        verify(exactly = 1) {
            errorTraceService.saveErrorFromFeignException(
                match { it is IllegalStateException && it.message == "Planned date for status targetSolution is empty" },
                agent.id
            )
        }
        assertEquals("pendingUpdate", agent.jiraStatus)
        assertEquals(1, agent.jiraErrorCount)
    }

    @Test
    fun `should keep planned date validation for other completed statuses`() {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val status = StatusEntity().apply {
            id = 2L
            code = "analysis"
            ordering = 20L
        }
        val task = statusTask(agent, "CROSSGOAL-2", status)
        val sla = AgentStatusSlaEntity().apply {
            agentStatus = status
            plannedDate = null
            completedDate = LocalDateTime.of(2026, 6, 13, 14, 7)
        }
        val change = jiraChange(
            agent,
            JiraChangeType.plannedDate,
            """{"statusSla":[{"status":"analysis","plannedDate":null}]}""",
        )

        mockPendingUpdateRun(agent, initiative, listOf(change), listOf(task))
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns listOf(sla)

        scheduler.sendAgentsToJira()

        verify(exactly = 0) { jiraService.updateJiraIssue(any(), any()) }
        verify(exactly = 0) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.plannedDate, any()) }
        verify(exactly = 1) {
            errorTraceService.saveErrorFromFeignException(
                match { it is IllegalStateException && it.message == "Planned date for status analysis is empty" },
                agent.id
            )
        }
        assertEquals("pendingUpdate", agent.jiraStatus)
        assertEquals(1, agent.jiraErrorCount)
    }

    @Test
    fun `should synchronize strategy links when strategies changed`() {
        val oldStrategy = StrategyEntity().apply { jiraIssue = "CROSSGOAL-OLD" }
        val newStrategy = StrategyEntity().apply { jiraIssue = "CROSSGOAL-NEW" }
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            agentStrategies = mutableSetOf(
                AgentStrategyEntity().apply { strategy = newStrategy }
            )
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val jiraIssue = IssueDto(
            fields = GetIssueFields(
                issuelinks = listOf(
                    GetIssueLinkResponse(
                        id = "link-old",
                        outwardIssue = GetIssueSimpleResponse(key = "CROSSGOAL-OLD"),
                    )
                )
            )
        )
        val change = jiraChange(agent, JiraChangeType.initiative, """{"strategies":[1]}""")

        mockPendingUpdateRun(agent, initiative, listOf(change), jiraIssue = jiraIssue)
        every { strategyRepository.findAll() } returns listOf(oldStrategy, newStrategy)
        every { jiraService.updateJiraIssue("CROSSGOAL-1", emptyMap()) } just Runs
        every { jiraService.deleteJiraIssueLink("link-old") } just Runs
        every { jiraService.createJiraIssueLink("CROSSGOAL-NEW", initiative) } just Runs

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraService.deleteJiraIssueLink("link-old") }
        verify(exactly = 1) { jiraService.createJiraIssueLink("CROSSGOAL-NEW", initiative) }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiative, any()) }
    }

    @Test
    fun `should set errorUpdate when Jira returns unknown task status`() {
        val currentStatus = StatusEntity().apply {
            id = 2L
            code = "analysis"
            ordering = 20L
        }
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            agentStatus = currentStatus
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val task = JiraIssueEntity(
            agent = agent,
            type = "task",
            jiraKey = "CROSSGOAL-2",
            qualityGate = QualityGateEntity(
                code = "analysis",
                type = QualityGateType.status,
                status = currentStatus,
            ),
        )
        val change = jiraChange(agent, JiraChangeType.status, "{}")

        mockPendingUpdateRun(agent, initiative, listOf(change), listOf(task))
        every { statusRepository.findAllByDisabledIsFalse() } returns listOf(currentStatus)
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns emptyList()
        every {
            jiraService.getIssue("CROSSGOAL-2", listOf("status", "customfield_16701"))
        } returns IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "unknown")))

        scheduler.sendAgentsToJira()

        assertEquals("errorUpdate", agent.jiraStatus)
        verify(exactly = 0) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.status, any()) }
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), any()) }
    }

    @Test
    fun `should move previous status to done and future status to todo`() {
        val previousStatus = StatusEntity().apply {
            id = 1L
            code = "research"
            ordering = 10L
        }
        val currentStatus = StatusEntity().apply {
            id = 2L
            code = "analysis"
            ordering = 20L
        }
        val futureStatus = StatusEntity().apply {
            id = 3L
            code = "development"
            ordering = 30L
        }
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            agentStatus = currentStatus
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val previousTask = statusTask(agent, "CROSSGOAL-2", previousStatus)
        val futureTask = statusTask(agent, "CROSSGOAL-3", futureStatus)
        val change = jiraChange(agent, JiraChangeType.status, "{}")

        mockPendingUpdateRun(agent, initiative, listOf(change), listOf(previousTask, futureTask))
        every { statusRepository.findAllByDisabledIsFalse() } returns listOf(previousStatus, futureStatus)
        every { agentStatusSlaRepository.findAllByAiAgentId(agent.id) } returns emptyList()
        every {
            jiraService.getIssue("CROSSGOAL-2", listOf("status", "customfield_16701"))
        } returnsMany listOf(
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "3"))),
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "10110"))),
        )
        every {
            jiraService.getIssue("CROSSGOAL-3", listOf("status", "customfield_16701"))
        } returnsMany listOf(
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "3"))),
            IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = "10109"))),
        )
        every {
            jiraService.moveJiraIssue(previousTask, "3", JiraTransitionDirection.forward)
        } just Runs
        every {
            jiraService.moveJiraIssue(futureTask, "3", JiraTransitionDirection.backward)
        } just Runs

        scheduler.sendAgentsToJira()

        verify(exactly = 1) {
            jiraService.moveJiraIssue(previousTask, "3", JiraTransitionDirection.forward)
        }
        verify(exactly = 1) {
            jiraService.moveJiraIssue(futureTask, "3", JiraTransitionDirection.backward)
        }
    }

    @Test
    fun `should delete planned date change when matching task is absent`() {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val change = jiraChange(
            agent,
            JiraChangeType.plannedDate,
            """{"statusSla":[{"status":"analysis","plannedDate":"2026-06-13T11:07:00Z"}]}""",
        )

        mockPendingUpdateRun(agent, initiative, listOf(change))

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.plannedDate, any()) }
        verify(exactly = 0) { jiraService.updateJiraIssue(any(), any()) }
        assertEquals("done", agent.jiraStatus)
    }

    @Test
    fun `should keep pendingUpdate when newer changes remain`() {
        val agent = mockAgent(1L).apply {
            jiraStatus = "pendingUpdate"
            jiraErrorCount = 2
        }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val change = jiraChange(agent, JiraChangeType.initiative, """{"agentName":"New name"}""")

        mockPendingUpdateRun(agent, initiative, listOf(change))
        every { jiraService.updateJiraIssue("CROSSGOAL-1", mapOf("summary" to agent.agentName)) } just Runs
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns true

        scheduler.sendAgentsToJira()

        assertEquals("pendingUpdate", agent.jiraStatus)
        assertEquals(2, agent.jiraErrorCount)
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiative, any()) }
    }

    @Test
    fun `should apply initiative transition 61 from status 10865`() {
        verifyInitiativeTransition("10865", "61", expectedCalls = 1)
    }

    @Test
    fun `should apply initiative transition 21 from another status`() {
        verifyInitiativeTransition("3", "21", expectedCalls = 1)
    }

    @Test
    fun `should skip transition 21 when initiative already has status 10865`() {
        verifyInitiativeTransition("10865", "21", expectedCalls = 0)
    }

    @Test
    fun `should skip unsupported initiative transition`() {
        verifyInitiativeTransition("3", "10110", expectedCalls = 0)
    }

    @Test
    fun `should not move issues when no status changes exist`() {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        mockPendingUpdateRun(agent, initiative, emptyList())

        scheduler.sendAgentsToJira()

        verify(exactly = 0) { jiraService.moveJiraIssue(any(), any(), any()) }
        verify(exactly = 0) { jiraService.moveJiraIssueByTransition(any(), any()) }
        verify(exactly = 0) { jiraChangeRepository.deleteProcessed(any(), any(), any()) }
        assertEquals("done", agent.jiraStatus)
    }

    private fun verifyInitiativeTransition(statusId: String, transitionId: String, expectedCalls: Int) {
        val agent = mockAgent(1L).apply { jiraStatus = "pendingUpdate" }
        val initiative = JiraIssueEntity(agent = agent, type = "initiative", jiraKey = "CROSSGOAL-1")
        val change = jiraChange(agent, JiraChangeType.initiativeStatus, "\"$transitionId\"")
        mockPendingUpdateRun(agent, initiative, listOf(change))
        every { jiraService.getIssue("CROSSGOAL-1", listOf("status")) } returns
                IssueDto(fields = GetIssueFields(status = GetIssueStatusResponse(id = statusId)))
        every { jiraService.moveJiraIssueByTransition(initiative, transitionId) } just Runs

        scheduler.sendAgentsToJira()

        verify(exactly = 1) { jiraService.getIssue("CROSSGOAL-1", listOf("status")) }
        verify(exactly = expectedCalls) { jiraService.moveJiraIssueByTransition(initiative, transitionId) }
        verify(exactly = 1) { jiraChangeRepository.deleteProcessed(agent.id, JiraChangeType.initiativeStatus, any()) }
        verify(exactly = 0) { errorTraceService.saveErrorFromFeignException(any(), any()) }
        assertEquals("done", agent.jiraStatus)
    }

    private fun mockPendingUpdateRun(
        agent: AIAgentEntity,
        initiative: JiraIssueEntity,
        changes: List<JiraChangeEntity>,
        tasks: List<JiraIssueEntity> = emptyList(),
        jiraIssue: IssueDto = IssueDto(fields = GetIssueFields()),
    ) {
        every { agentRepository.findAllWithPultIdAndPending() } returns emptyList()
        every { agentRepository.findAllPendingJiraUpdate() } returns listOf(agent)
        every { jiraService.getIssue(initiative.jiraKey!!, any()) } returns jiraIssue
        every { jiraChangeRepository.findAllForProcessing(agent.id, any()) } returns changes
        every { jiraIssueRepository.findAllByAgentIdAndType(agent.id, "task") } returns tasks
        every { jiraIssueRepository.findByAgentIdAndTypeAndProject(agent.id, "initiative", "crossgoal") } returns listOf(initiative)
        every { jiraChangeRepository.existsByAgentId(agent.id) } returns false
        every { agentRepository.saveAndFlush(agent) } returns agent
    }

    private fun jiraChange(
        agent: AIAgentEntity,
        changeType: JiraChangeType,
        payload: String,
    ) = JiraChangeEntity(
        agent = agent,
        changeType = changeType,
        payload = jsonMapper.readTree(payload),
        created = LocalDateTime.now().minusMinutes(1),
    )

    private fun statusTask(
        agent: AIAgentEntity,
        jiraKey: String,
        status: StatusEntity,
    ) = JiraIssueEntity(
        agent = agent,
        type = "task",
        jiraKey = jiraKey,
        qualityGate = QualityGateEntity(
            code = status.code,
            type = QualityGateType.status,
            status = status,
        ),
    )

    private fun mockAgent(id: Long): AIAgentEntity {
        return AIAgentEntity(
            agentName = "Test Agent",
            agentDescription = "Description",
            initiativeType = InitiativeTypeEntity(code = "agent"),
            division = DivisionEntity().apply { label = "Dev" },
            agentEffectOptimization = BigDecimal.valueOf(100.0),
            agentId = "PULT-$id",
            agentStatus = StatusEntity().apply {
                code = "pending"
                ordering = 1
            },
            jiraStatus = "pending",
            jiraErrorCount = 0,
        ).apply {
            this.id = id
            agentStrategies = mutableSetOf()
        }
    }

    private fun mockInitAndEpic(agent: AIAgentEntity): Pair<JiraIssueEntity, JiraIssueEntity> {
        val initiative = JiraIssueEntity(
            agent = agent,
            type = "initiative",
            jiraKey = "INIT-1",
        )
        val epic = JiraIssueEntity(
            agent = agent,
            type = "epic",
            jiraKey = "EPIC-1",
            jiraLink = "done",
        ).apply { id = 100L }
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.initiative, agent) } returns initiative
        every { jiraService.getOrCreateJiraIssue(JiraIssueType.epic, agent) } returns epic
        return Pair(initiative, epic)
    }
}

```
