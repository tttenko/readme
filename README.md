```java

package ru.sber.prm.integration.meta

import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.AfterEach
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertThrows
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.parallel.Execution
import org.junit.jupiter.api.parallel.ExecutionMode
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.core.io.ClassPathResource
import org.springframework.jdbc.core.JdbcTemplate
import org.springframework.jdbc.core.RowMapper
import org.springframework.test.annotation.DirtiesContext
import org.springframework.test.context.ActiveProfiles
import org.springframework.transaction.support.TransactionTemplate
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.JiraIssueEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.integration.AbstractJUnitIntegrationTest
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.StatusRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.meta.MetaAiAgentService
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.meta.MetaControlObjectService
import ru.sber.prm.service.meta.MetaNsiService
import tools.jackson.databind.node.ObjectNode
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.*

/**
 * Интеграционные сценарии META: реальные сервисы, JPA, Liquibase и Embedded PostgreSQL.
 * Kafka, Feign и авторизация внутренних HTTP-методов не входят в область теста.
 */
@Execution(ExecutionMode.SAME_THREAD)
@ActiveProfiles("integration-test")
@DirtiesContext(
    classMode = DirtiesContext.ClassMode.AFTER_CLASS,
)
class MetaAiObjectSynchronizationIntegrationTest : AbstractJUnitIntegrationTest() {

    @Autowired
    private lateinit var metaAiAgentService: MetaAiAgentService

    @Autowired
    private lateinit var metaControlObjectService: MetaControlObjectService

    @Autowired
    private lateinit var metaNsiService: MetaNsiService

    @Autowired
    private lateinit var synchronizationService: MetaAiObjectSynchronizationService

    @Autowired
    private lateinit var aiAgentRepository: AIAgentRepository

    @Autowired
    private lateinit var initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository

    @Autowired
    private lateinit var jiraIssueRepository: JiraIssueRepository

    @Autowired
    private lateinit var metaAiAgentStateRepository: MetaAiAgentStateRepository

    @Autowired
    private lateinit var metaControlObjectStateRepository: MetaControlObjectStateRepository

    @Autowired
    private lateinit var metaNsiValueRepository: MetaNsiValueRepository

    @Autowired
    private lateinit var statusRepository: StatusRepository

    @Autowired
    private lateinit var jdbcTemplate: JdbcTemplate

    @Autowired
    private lateinit var transactionTemplate: TransactionTemplate

    private var initiativeId: Long = 0L
    private var manualObjectId: Long = 0L
    private var automaticObjectId: Long = 0L

    /**
     * Перед сценарием очищаются только данные этого теста,
     * создаётся тестовая инициатива с ручной строкой AI-объекта
     * и проверяется отсутствие snapshots META, EDAS и НСИ.
     */
    @BeforeEach
    fun setUp() {
        cleanupTestData()

        transactionTemplate.executeWithoutResult { prepareInitiative() }

        assertSnapshotsAbsent()
    }

    /**
     * После сценария удаляются только данные этого теста.
     */
    @AfterEach
    fun tearDown() {
        cleanupTestData()
    }

    /**
     * Сквозной сценарий первичного сопоставления агента META с инициативой.
     */
    @Test
    fun `should link manually created initiative to META AI agent after EDAS arrives`() {
        val eventsBeforeScenario = metaSyncEventCount()

        assertThat(eventsBeforeScenario)
            .describedAs("Перед сценарием у тестовой инициативы не должно быть истории META_SYNC")
            .isZero()

        // Файлы остаются эталоном разрешённых полей. К2 добавляем только во входящие копии.
        val agentMessage = readJson(AI_AGENT_JSON).apply {
            put("block_owner", "test-block")
            put("execution_aef", true)
        }
        val controlMessage = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            put("centralization_level", "test-level")
            put("block_owner", "test-block")
            put("block_owner_name", "test-owner")
            put("technological_status", "test-status")
            put("outside_sbergile", true)
        }

        assertNewMetaSyncEvent("AI Agent") { metaAiAgentService.synchronize(agentMessage) }
        assertStateAfterAiAgent()

        assertNewMetaSyncEvent("EDAS") { metaControlObjectService.synchronize(controlMessage) }
        assertStateAfterControlObject()

        receiveNsiItems()
        assertStateAfterNsi()

        assertMetaSyncHistory()
        // Слияние PARTIAL с ручной строкой меняет две записи в рамках одного события.
        assertEquals(listOf(1, 2, 1, 1, 1), historyEvents().map { it.changedObjectsCount })

        assertFinalDatabaseState()
    }

    /** Сначала приходит агент. До EDAS нет основания присвоить ему ручной КЭ. */
    @Test
    fun `agent before EDAS stays partial until EDAS resolves the CI`() {
        assertNewMetaSyncEvent("Агент без EDAS") { receiveAiAgent() }
        assertStateAfterAiAgent()
        assertThat(metaControlObjectStateRepository.existsById(CONTROL_OBJECT_GUID)).isFalse()

        assertNewMetaSyncEvent("Поздний EDAS") { receiveControlObject() }
        assertStateAfterControlObject()
        assertThat(historyEvents().map { it.changedObjectsCount }).containsExactly(1, 2)
    }

    /** Обратный порядок. КЭ уже известен при первой обработке агента. */
    @Test
    fun `EDAS before agent links the existing manual row immediately`() {
        assertNewMetaSyncEvent("ОУ для локального КЭ до появления агента") { receiveControlObject() }
        assertEquals(1, historyEvents().single().changedObjectsCount)
        val manual = findObjectRows().single()
        assertThat(manual.id).isEqualTo(manualObjectId)
        assertThat(manual.metaAgentGuid).isNull()
        assertThat(manual.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC)
        assertThat(manual.lastSyncAt).isNull()
        assertThat(metaAiAgentStateRepository.existsById(META_AGENT_GUID)).isFalse()

        assertNewMetaSyncEvent("Сопоставление по известному КЭ") { receiveAiAgent() }
        assertLinkedManual()
        assertThat(findObjectRows().none { it.isActive && it.source == InitiativeMetaAiObjectSource.META_SYNC }).isTrue()
    }

    @Test
    fun `identical deliveries of all five messages preserve snapshots relations and history`() {
        linkManual()
        receiveNsiItems()
        assertStateAfterNsi()

        assertNoDatabaseChange("Повтор агента") { receiveAiAgent() }
        assertNoDatabaseChange("Повтор EDAS") { receiveControlObject() }
        assertNoDatabaseChange("Та же версия EDAS с другим КЭ") {
            metaControlObjectService.synchronize(readJson(EDAS_CONTROL_OBJECT_JSON).apply { put("service_desk_id", "CI00000099") })
        }
        nsiMessages().forEach { (path, expectation) ->
            assertNoDatabaseChange("Повтор ${expectation.directory}") {
                metaNsiService.synchronize(readJson(path))
            }
            assertNoDatabaseChange("Та же версия ${expectation.directory} с другим названием") {
                metaNsiService.synchronize(readJson(path).apply { put("cv_name", "Конфликт версий") })
            }
        }
        assertLinkedManual()
    }

    /** Содержимое намеренно отличается, чтобы проверялось именно сравнение версий. */
    @Test
    fun `older messages cannot overwrite newer values or change links`() {
        linkManual()
        receiveNsiItems()
        val older = SNAPSHOT_VERSION.minusMinutes(1).toString()
        assertNoDatabaseChange("Устаревший агент") {
            metaAiAgentService.synchronize(readJson(AI_AGENT_JSON).apply {
                put("date_last_change", older)
                put("name", "Устаревшее имя")
                put("crossgoal", UNKNOWN_KEY)
            })
        }
        assertNoDatabaseChange("Устаревший EDAS") {
            metaControlObjectService.synchronize(readJson(EDAS_CONTROL_OBJECT_JSON).apply {
                put("date_last_change", older)
                put("service_desk_id", "CI00000099")
            })
        }
        nsiMessages().forEach { (path, expectation) ->
            assertNoDatabaseChange("Устаревший ${expectation.directory}") {
                metaNsiService.synchronize(readJson(path).apply {
                    put("ct_modify", older)
                    put("cv_name", "Старое значение")
                    put("cl_deleted", true)
                })
            }
        }
        assertLinkedManual()
    }

    @Test
    fun `new agent version replaces attributes without changing the manual row id`() {
        linkManual()
        val ids = findObjectRows().map { it.id }
        val update = nextAgent().apply {
            put("name", "Обновлённый агент")
            put("description", "Новое описание")
            put("is_agent", false)
            remove("gigausage")
        }
        assertNewMetaSyncEvent("Обновление агента") { metaAiAgentService.synchronize(update) }
        val snapshot = metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow()
        assertEquals(update, snapshot.rawPayload)
        assertEquals(NEXT_VERSION.toInstant(), snapshot.sourceChangedAt.toInstant())
        assertEquals("Обновлённый агент", snapshot.name)
        assertEquals("Новое описание", snapshot.description)
        assertEquals(false, snapshot.isAgent)
        assertThat(snapshot.gigausage).isNull()
        assertEquals(ids, findObjectRows().map { it.id })
        val linked = assertLinkedManual()
        assertEquals("Обновлённый агент", linked.name)
        assertEquals(false, linked.isAgent)
        assertThat(linked.gigausage).isNull()
        assertThat(historyEvents().last().changedObjectsCount).isEqualTo(1)
        assertNoDatabaseChange("Повтор обновления") { metaAiAgentService.synchronize(update.deepCopy()) }

        // Изменение только К2 продвигает версию снимка без события и изменения lastSyncAt.
        val before = databaseState()
        val version = NEXT_VERSION.plusMinutes(1)
        val expected = update.deepCopy().apply { put("date_last_change", version.toString()) }
        val incoming = expected.deepCopy().apply {
            put("block_owner", "another-block")
            put("execution_aef", false)
        }
        metaAiAgentService.synchronize(incoming)
        val stored = metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow()
        assertEquals(version.toInstant(), stored.sourceChangedAt.toInstant())
        assertEquals(expected, stored.rawPayload)
        assertEquals(before - "AI", databaseState() - "AI")
    }

    /** У агентов разные id и ci, общий КЭ определяется через один модуль EDAS. */
    @Test
    fun `two agents sharing a CI release manual row and remaining agent rebinds`() {
        linkManual()
        val second = readJson(AI_AGENT_JSON).apply {
            put("id", SECOND_AGENT_GUID.toString())
            put("ci", "AG-00000002")
            put("name", "Второй агент")
        }
        assertNewMetaSyncEvent("Второй агент") { metaAiAgentService.synchronize(second) }
        assertEquals(second, metaAiAgentStateRepository.findById(SECOND_AGENT_GUID).orElseThrow().rawPayload)
        assertReleasedManual()
        val active = findObjectRows().filter { it.isActive }
        assertThat(active).hasSize(3)
        val automatic = active.filter { it.source == InitiativeMetaAiObjectSource.META_SYNC }
        assertThat(automatic).hasSize(2)
        assertThat(automatic.map { it.metaAgentGuid }).containsExactlyInAnyOrder(META_AGENT_GUID, SECOND_AGENT_GUID)
        automatic.forEach {
            assertEquals(MANUAL_CI_SOLUTION, it.ciSolution)
            assertEquals(CROSSGOAL_KEY, it.crossgoal)
            assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, it.syncStatus)
            assertEquals(1, activeRelationCountByGuid(requireNotNull(it.metaAgentGuid)))
        }
        assertEquals("Второй агент", automatic.single { it.metaAgentGuid == SECOND_AGENT_GUID }.name)
        assertNoDatabaseChange("Повтор второго агента") { metaAiAgentService.synchronize(second.deepCopy()) }

        val detached = second.deepCopy().apply {
            put("date_last_change", NEXT_VERSION.toString())
            putNull("crossgoal")
        }
        assertNewMetaSyncEvent("Устранение неоднозначности") { metaAiAgentService.synchronize(detached) }
        assertLinkedManual()
        assertEquals(0, activeRelationCountByGuid(SECOND_AGENT_GUID))
        assertEquals(detached, metaAiAgentStateRepository.findById(SECOND_AGENT_GUID).orElseThrow().rawPayload)
    }

    @Test
    fun `changing crossgoal moves the agent to another initiative and records both events`() {
        linkManual()
        val destinationId = requireNotNull(transactionTemplate.execute {
            createInitiative(SECOND_KEY, SECOND_JIRA_ID).id
        })
        val before = testMetaSyncEvents()
        val move = nextAgent().apply { put("crossgoal", SECOND_KEY) }
        metaAiAgentService.synchronize(move)
        assertEquals(move, metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow().rawPayload)
        assertReleasedManual()
        assertEquals(1, findObjectRows().count { it.isActive })
        val target = findObjectRows(destinationId).single { it.isActive }
        assertEquals(InitiativeMetaAiObjectSource.META_SYNC, target.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, target.syncStatus)
        assertEquals(SECOND_KEY, target.crossgoal)
        assertEquals(META_AGENT_GUID, target.metaAgentGuid)
        assertEquals(MANUAL_CI_SOLUTION, target.ciSolution)
        assertEquals(AGENT_NAME, target.name)
        assertEquals(1, activeRelationCountByGuid())
        val events = testMetaSyncEvents() - before.toSet()
        assertThat(events.map { it.initiativeId }).containsExactlyInAnyOrder(initiativeId, destinationId)
        events.forEach { assertEquals(1, it.changedObjectsCount) }
        assertNoDatabaseChange("Повтор переноса") { metaAiAgentService.synchronize(move.deepCopy()) }
    }

    @Test
    fun `clearing crossgoal detaches agent and restores the original manual CI`() {
        linkManual()
        val detached = nextAgent().apply { putNull("crossgoal") }
        assertNewMetaSyncEvent("Снятие связи") { metaAiAgentService.synchronize(detached) }
        val snapshot = metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow()
        assertEquals(detached, snapshot.rawPayload)
        assertThat(snapshot.crossgoal).isNull()
        assertEquals(NEXT_VERSION.toInstant(), snapshot.sourceChangedAt.toInstant())
        assertReleasedManual()
        assertEquals(1, findObjectRows().count { it.isActive })
        assertEquals(0, activeRelationCountByGuid())
        assertNoDatabaseChange("Повтор отвязки") { metaAiAgentService.synchronize(detached.deepCopy()) }
        assertNoDatabaseChange("Старая версия не восстанавливает снятую связь") { receiveAiAgent() }
        assertNoDatabaseChange("Конфликт равных версий не восстанавливает снятую связь") {
            metaAiAgentService.synchronize(nextAgent())
        }
    }

    /** Совпадения только по КЭ недостаточно даже при наличии EDAS. */
    @Test
    fun `unknown crossgoal stores only the snapshot even if CI matches`() {
        receiveControlObject()
        assertEquals(
            0L, jdbcTemplate.queryForObject(
                "select count(*) from ai_agent where agent_id = ?", Long::class.javaObjectType, UNKNOWN_KEY,
            ) ?: error("Не получено количество инициатив")
        )
        val before = findObjectRows()
        val history = testMetaSyncEvents()
        val orphan = readJson(AI_AGENT_JSON).apply { put("crossgoal", UNKNOWN_KEY) }
        metaAiAgentService.synchronize(orphan)
        val snapshot = metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow()
        assertEquals(orphan, snapshot.rawPayload)
        assertEquals(UNKNOWN_KEY, snapshot.crossgoal)
        assertEquals(CONTROL_OBJECT_GUID, snapshot.moduleControlObjectId)
        assertEquals(before, findObjectRows())
        assertEquals(0, activeRelationCountByGuid())
        assertEquals(
            0L, jdbcTemplate.queryForObject(
                "select count(*) from ai_agent where agent_id = ?", Long::class.javaObjectType, UNKNOWN_KEY,
            ) ?: error("Не получено количество инициатив")
        )
        assertEquals(history, testMetaSyncEvents())
    }

    @Test
    fun `agent requires id and date_last_change`() {
        assertRequiredFields(AI_AGENT_JSON, listOf("id", "date_last_change"), metaAiAgentService::synchronize)
    }

    @Test
    fun `EDAS requires guid and date_last_change`() {
        assertRequiredFields(
            EDAS_CONTROL_OBJECT_JSON,
            listOf("guid", "date_last_change"),
            metaControlObjectService::synchronize
        )
    }

    @Test
    fun `NSI requires directory and ck_id`() {
        assertRequiredFields(NSI_AGENT_STATUS_JSON, listOf("directory", "ck_id"), metaNsiService::synchronize)
        assertRejected(
            "directory",
            readJson(NSI_AGENT_STATUS_JSON).apply { put("directory", "  ") },
            metaNsiService::synchronize
        )
    }

    /** При смене КЭ в EDAS ручная строка сохраняет исходный КЭ, агент получает новый. */
    @Test
    fun `EDAS CI change releases manual row and restoring the CI binds the same row again`() {
        linkManual()
        val previousAgent = databaseState().getValue("AI")
        val changedCi = "CI00000002"
        val update = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            put("date_last_change", NEXT_VERSION.toString())
            put("service_desk_id", changedCi)
        }

        assertNewMetaSyncEvent("Смена КЭ модуля") { metaControlObjectService.synchronize(update) }

        val module = metaControlObjectStateRepository.findById(CONTROL_OBJECT_GUID).orElseThrow()
        assertEquals(changedCi, module.serviceDeskId)
        assertEquals(NEXT_VERSION.toInstant(), module.dateLastChange.toInstant())
        assertReleasedManual()
        val automatic = assertAutomaticRelation(InitiativeMetaAiObjectSyncStatus.SYNCED, changedCi)
        assertEquals(2, historyEvents().last().changedObjectsCount)

        assertNoDatabaseChange("Повтор новой версии EDAS") { metaControlObjectService.synchronize(update.deepCopy()) }
        assertNoDatabaseChange("Старая версия EDAS не возвращает прежний КЭ") { receiveControlObject() }

        val restored = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            put("date_last_change", NEXT_VERSION.plusMinutes(1).toString())
        }
        assertNewMetaSyncEvent("Возврат исходного КЭ") { metaControlObjectService.synchronize(restored) }

        assertLinkedManual()
        assertThat(findObjectRows().single { it.id == automatic.id }.isActive).isFalse()
        assertEquals(2, historyEvents().last().changedObjectsCount)
        assertEquals(previousAgent, databaseState().getValue("AI"))
    }

    /** Старый модуль остаётся в EDAS, но его КЭ нельзя использовать для нового GUID агента. */
    @Test
    fun `changing module GUID makes agent partial until the new EDAS snapshot arrives`() {
        linkManual()
        val newModuleGuid = UUID.randomUUID()
        val changedAgent = nextAgent().apply { put("module_control_object_id", newModuleGuid.toString()) }
        assertNewMetaSyncEvent("Смена GUID модуля агента") { metaAiAgentService.synchronize(changedAgent) }

        val agent = metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow()
        assertEquals(newModuleGuid, agent.moduleControlObjectId)
        assertEquals(NEXT_VERSION.toInstant(), agent.sourceChangedAt.toInstant())
        assertThat(metaControlObjectStateRepository.existsById(newModuleGuid)).isFalse()
        assertReleasedManual()
        val partial = assertAutomaticRelation(InitiativeMetaAiObjectSyncStatus.PARTIAL, null)
        assertNoDatabaseChange("Устаревший AI не возвращает прежний модуль") { receiveAiAgent() }

        // Изменение старого ОУ видно на свободной ручной строке, но агент ждёт новый GUID.
        val oldModuleUpdate = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            put("date_last_change", NEXT_VERSION.toString())
            put("short_name", "Изменённый исходный модуль")
        }
        assertNewMetaSyncEvent("Обновление прежнего ОУ") { metaControlObjectService.synchronize(oldModuleUpdate) }
        assertEquals(partial, assertAutomaticRelation(InitiativeMetaAiObjectSyncStatus.PARTIAL, null))

        // Новый GUID отсутствует в общем SQL очистки. Откатываем только заключительный шаг.
        transactionTemplate.executeWithoutResult { transaction ->
            val newModule = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
                put("guid", newModuleGuid.toString())
                put("code", "TEST-MODULE-002")
                put("kafka_id", EDAS_KAFKA_ID + 1L)
                put("short_name", "Новый модуль")
            }
            assertNewMetaSyncEvent("Получен новый модуль с исходным КЭ") {
                metaControlObjectService.synchronize(newModule)
                initiativeMetaAiObjectRepository.flush()
            }

            assertThat(metaControlObjectStateRepository.existsById(newModuleGuid)).isTrue()
            assertLinkedManual()
            assertThat(findObjectRows().single { it.id == partial.id }.isActive).isFalse()
            transaction.setRollbackOnly()
        }
        assertThat(metaControlObjectStateRepository.existsById(newModuleGuid)).isFalse()
    }

    /** При двух кандидатах ждём однозначного результата и пересчитываем прежний ключ. */
    @Test
    fun `ambiguous CROSSGOAL waits until the previous key has one remaining candidate`() {
        val secondInitiativeId = requireNotNull(transactionTemplate.execute {
            createInitiative(SECOND_KEY, SECOND_JIRA_ID).id
        })

        // Первая инициатива определяется по agent_jira_url, вторая — по jira_issue.
        changeCrossgoalSource(initiativeId) {
            jdbcTemplate.update("DELETE FROM jira_issue WHERE agent_id = ? AND jira_key = ?", initiativeId, CROSSGOAL_KEY)
        }
        replaceJiraKey(secondInitiativeId, SECOND_KEY, CROSSGOAL_KEY)
        assertEquals(CROSSGOAL_KEY, synchronizationService.resolveEffectiveCrossgoal(initiativeId))
        assertEquals(CROSSGOAL_KEY, synchronizationService.resolveEffectiveCrossgoal(secondInitiativeId))

        receiveControlObject()
        val before = databaseState()
        receiveAiAgent()

        assertEquals(CROSSGOAL_KEY, metaAiAgentStateRepository.findById(META_AGENT_GUID).orElseThrow().crossgoal)
        assertEquals(0, activeRelationCountByGuid())
        assertEquals(before - "AI", databaseState() - "AI")
        assertThat(findObjectRows(secondInitiativeId)).isEmpty()
        assertNoDatabaseChange("Повтор при двух кандидатах") { receiveAiAgent() }

        // Изменилась вторая инициатива, а единственным кандидатом по старому ключу стала первая.
        assertNewMetaSyncEvent("Устранение неоднозначности без новой версии AI") {
            replaceJiraKey(secondInitiativeId, CROSSGOAL_KEY, SECOND_KEY)
        }
        assertLinkedManual()
        assertThat(findObjectRows(secondInitiativeId)).isEmpty()

        val events = testMetaSyncEvents()
        replaceJiraKey(secondInitiativeId, SECOND_KEY, CROSSGOAL_KEY)
        assertLinkedManual()
        assertThat(findObjectRows(secondInitiativeId)).isEmpty()
        assertEquals(events, testMetaSyncEvents())
    }

    /** Изменения ПУЛЬТа запускают поиск свободного GUID, но не снимают действующую связь. */
    @Test
    fun `PULT key change binds an orphan from snapshots and later Jira changes preserve the binding`() {
        receiveControlObject()
        val orphan = readJson(AI_AGENT_JSON).apply { put("crossgoal", SECOND_KEY) }
        metaAiAgentService.synchronize(orphan)
        assertEquals(0, activeRelationCountByGuid())
        val before = databaseState()

        assertNewMetaSyncEvent("В Jira появился ключ ранее полученного агента") {
            replaceJiraKey(initiativeId, CROSSGOAL_KEY, SECOND_KEY)
        }
        assertEquals(SECOND_KEY, synchronizationService.resolveEffectiveCrossgoal(initiativeId))
        val bound = findObjectRows().single { it.isActive }
        assertEquals(manualObjectId, bound.id)
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, bound.source)
        assertEquals(SECOND_KEY, bound.crossgoal)
        assertEquals(META_AGENT_GUID, bound.metaAgentGuid)
        assertEquals(MANUAL_CI_SOLUTION, bound.manualCiSolution)
        assertEquals(MANUAL_CI_SOLUTION, bound.ciSolution)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, bound.syncStatus)
        assertThat(bound.lastSyncAt).isNotNull()
        assertEquals(1, historyEvents().last().changedObjectsCount)
        assertEquals(before.getValue("AI"), databaseState().getValue("AI"))
        assertEquals(before.getValue("EDAS"), databaseState().getValue("EDAS"))

        val events = testMetaSyncEvents()
        replaceJiraKey(initiativeId, SECOND_KEY, CROSSGOAL_KEY)
        assertEquals(CROSSGOAL_KEY, synchronizationService.resolveEffectiveCrossgoal(initiativeId))
        assertEquals(bound, findObjectRows().single { it.isActive })
        assertEquals(1, activeRelationCountByGuid())
        assertEquals(events, testMetaSyncEvents())

        val detached = nextAgent().apply { remove("crossgoal") }
        assertNewMetaSyncEvent("Новая полная версия AI без ключа снимает связь") {
            metaAiAgentService.synchronize(detached)
        }
        assertReleasedManual()
        assertEquals(0, activeRelationCountByGuid())
        assertNoDatabaseChange("Старый снимок AI после отвязки") { metaAiAgentService.synchronize(orphan) }
    }

    private fun assertAutomaticRelation(status: InitiativeMetaAiObjectSyncStatus, expectedCi: String?): ObjectRow {
        val active = findObjectRows().filter { it.isActive }
        assertThat(active).hasSize(2)
        val automatic = active.single { it.metaAgentGuid == META_AGENT_GUID }
        assertEquals(InitiativeMetaAiObjectSource.META_SYNC, automatic.source)
        assertEquals(CROSSGOAL_KEY, automatic.crossgoal)
        assertEquals(status, automatic.syncStatus)
        assertEquals(expectedCi, automatic.ciSolution)
        assertEquals(1, activeRelationCountByGuid())
        return automatic
    }

    private fun replaceJiraKey(targetId: Long, previousKey: String, currentKey: String) {
        changeCrossgoalSource(targetId) {
            jdbcTemplate.update(
                "UPDATE jira_issue SET jira_key = ? WHERE agent_id = ? AND jira_key = ?",
                currentKey, targetId, previousKey
            )
        }
    }

    /** Обёртка читает старый ключ до изменения и новый после него в той же транзакции. */
    private fun changeCrossgoalSource(targetId: Long, change: () -> Int) {
        transactionTemplate.executeWithoutResult {
            val changedRows = synchronizationService.updateCrossgoalSources(targetId, change)
            assertEquals(1, changedRows, "Ожидается изменение одной тестовой записи Jira")
        }
    }

    private fun assertRequiredFields(path: String, fields: List<String>, send: (ObjectNode) -> Unit) {
        fields.forEach { field ->
            val original = readJson(path)
            assertThat(original.hasNonNull(field)).describedAs("Исходный ресурс $path, поле $field").isTrue()
            assertRejected(field, original.deepCopy().apply { remove(field) }, send)
            assertRejected(field, original.deepCopy().apply { putNull(field) }, send)
        }
    }

    private fun assertRejected(field: String, payload: ObjectNode, send: (ObjectNode) -> Unit) {
        assertNoDatabaseChange("Ошибка валидации $field") {
            val error = assertThrows(AiBadRequestException::class.java) { send(payload) }
            assertThat(error.message).contains(field)
        }
    }

    private fun nextAgent(): ObjectNode = readJson(AI_AGENT_JSON).apply {
        put("date_last_change", NEXT_VERSION.toString())
    }

    private fun linkManual() {
        receiveAiAgent()
        receiveControlObject()
        assertLinkedManual()
    }

    private fun assertLinkedManual(): ObjectRow {
        val row = findObjectRows().single { it.isActive }
        assertEquals(manualObjectId, row.id)
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, row.source)
        assertEquals(META_AGENT_GUID, row.metaAgentGuid)
        assertEquals(CROSSGOAL_KEY, row.crossgoal)
        assertEquals(MANUAL_CI_SOLUTION, row.manualCiSolution)
        assertEquals(MANUAL_CI_SOLUTION, row.ciSolution)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, row.syncStatus)
        assertThat(row.lastSyncAt).isNotNull()
        assertEquals(1, activeRelationCountByGuid())
        return row
    }

    private fun assertReleasedManual() {
        val row = findObjectRows().single { it.id == manualObjectId }
        assertThat(row.isActive).isTrue()
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, row.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC, row.syncStatus)
        assertEquals(MANUAL_CI_SOLUTION, row.ciSolution)
        assertEquals(MANUAL_CI_SOLUTION, row.manualCiSolution)
        assertThat(row.metaAgentGuid).isNull()
        assertThat(row.crossgoal).isNull()
        assertThat(row.name).isNull()
        assertThat(row.isAgent).isNull()
        assertThat(row.gigausage).isNull()
        assertThat(row.lastSyncAt).isNull()
    }

    private fun assertNoDatabaseChange(step: String, action: () -> Unit) {
        val before = databaseState()
        action()
        assertEquals(before, databaseState(), step)
    }


    /**
     * Формирует снимок состояния тестовых данных в PostgreSQL.
     *
     * Используется для проверки идемпотентности обработки сообщений,
     * игнорирования устаревших версий и отсутствия изменений
     * при ошибках валидации.
     *
     * Сравниваются все поля записей, включая raw_payload,
     * технические даты и неактивные связи.
     */
    private fun databaseState(): Map<String, List<String>> {
        return linkedMapOf(
            "AI" to querySnapshot(
                """
            SELECT to_jsonb(a)::text
            FROM meta_ai_agent_state a
            WHERE meta_agent_guid IN (?, ?)
            ORDER BY meta_agent_guid
            """.trimIndent(),
                META_AGENT_GUID,
                SECOND_AGENT_GUID,
            ),

            "EDAS" to querySnapshot(
                """
            SELECT to_jsonb(e)::text
            FROM meta_control_object_state e
            WHERE guid = ?
            """.trimIndent(),
                CONTROL_OBJECT_GUID,
            ),

            "NSI" to querySnapshot(
                """
            SELECT to_jsonb(n)::text
            FROM meta_nsi_value n
            WHERE value IN (?, ?, ?)
            ORDER BY directory, value
            """.trimIndent(),
                AGENT_STATUS_GUID.toString(),
                CRITICALITY_GUID.toString(),
                CONTROL_OBJECT_STATUS_GUID.toString(),
            ),

            "Связи" to querySnapshot(
                """
            SELECT to_jsonb(r)::text
            FROM initiative_meta_ai_object r
            WHERE initiative_id IN (
                SELECT id
                FROM ai_agent
                WHERE agent_id IN (?, ?, ?)
            )
            OR meta_agent_guid IN (?, ?)
            ORDER BY id
            """.trimIndent(),
                CROSSGOAL_KEY,
                SECOND_KEY,
                UNKNOWN_KEY,
                META_AGENT_GUID,
                SECOND_AGENT_GUID,
            ),

            "История" to querySnapshot(
                """
                SELECT to_jsonb(h)::text
                FROM initiative_ai_object_history h
                WHERE h.ai_agent_id IN (SELECT id FROM ai_agent WHERE agent_id IN (?, ?, ?))
                ORDER BY h.id
                """.trimIndent(),
                CROSSGOAL_KEY, SECOND_KEY, UNKNOWN_KEY
            ),
        )
    }

    /**
     * Выполняет SQL-запрос и возвращает каждую найденную
     * запись в виде JSON-строки.
     *
     * @param sql SQL-запрос для получения снимка данных
     * @param parameters параметры SQL-запроса
     * @return список сериализованных записей
     */
    private fun querySnapshot(
        sql: String,
        vararg parameters: Any,
    ): List<String> {
        return jdbcTemplate.query(
            sql,
            RowMapper<String> { resultSet, _ ->
                requireNotNull(resultSet.getString(1))
            },
            *parameters,
        )
    }


    private fun createInitiative(key: String, jiraId: String): AIAgentEntity {
        val analysisStatus = requireNotNull(
            statusRepository.findAll()
                .firstOrNull { it.code == ANALYSIS_STATUS_CODE }
        ) {
            "В справочнике отсутствует статус $ANALYSIS_STATUS_CODE"
        }

        val initiative = aiAgentRepository.saveAndFlush(
            AIAgentEntity(
                agentId = key,
                agentName = MANUAL_INITIATIVE_NAME,
                agentJiraUrl = key,
                agentStatus = analysisStatus,
            ).apply {
                disabled = false
                created = LocalDateTime.now()
            }
        )

        jiraIssueRepository.saveAndFlush(
            JiraIssueEntity(
                agent = initiative,
                type = JIRA_INITIATIVE_TYPE,
                project = CROSSGOAL_PROJECT,
                jiraKey = key,
                jiraId = jiraId,
                jiraUrl = "$SIGMA_JIRA_URL_PREFIX$key",
            )
        )

        return initiative
    }

    private fun prepareInitiative() {
        val initiative = createInitiative(CROSSGOAL_KEY, CROSSGOAL_JIRA_ID)
        initiativeId = initiative.id

        val manualObject = initiativeMetaAiObjectRepository.saveAndFlush(
            InitiativeMetaAiObjectEntity(
                initiative = initiative,
                crossgoal = null,
                name = MANUAL_INITIATIVE_NAME,
                isAgent = false,
                gigausage = null,
                ciSolution = MANUAL_CI_SOLUTION,
                manualCiSolution = MANUAL_CI_SOLUTION,
                source = InitiativeMetaAiObjectSource.MANUAL,
                isActive = true,
                metaAgentGuid = null,
                syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            )
        )

        manualObjectId = manualObject.id
    }

    /**
     * Шаг 1. Приём сообщения ИИ-агента META.
     */
    private fun receiveAiAgent() {
        metaAiAgentService.synchronize(readJson(AI_AGENT_JSON))
    }

    /**
     * Шаг 2. Приём сообщения об объекте управления EDAS.
     */
    private fun receiveControlObject() {
        metaControlObjectService.synchronize(readJson(EDAS_CONTROL_OBJECT_JSON))
    }

    /**
     * Шаг 3. Приём сообщений справочников META НСИ.
     */
    private fun nsiMessages() =
        listOf(
            NSI_AGENT_STATUS_JSON to NsiExpectation(
                NSI_AGENT_STATUS_DIRECTORY,
                AGENT_STATUS_GUID.toString(),
                AGENT_STATUS_NAME
            ),
            NSI_CRITICALITY_JSON to NsiExpectation(
                NSI_CRITICALITY_DIRECTORY,
                CRITICALITY_GUID.toString(),
                CRITICALITY_NAME
            ),
            NSI_CONTROL_OBJECT_STATUS_JSON to NsiExpectation(
                NSI_CONTROL_OBJECT_STATUS_DIRECTORY,
                CONTROL_OBJECT_STATUS_GUID.toString(),
                CONTROL_OBJECT_STATUS_NAME
            ),
        )

    private fun receiveNsiItems() {
        nsiMessages().forEach { (path, expectation) ->
            assertNewMetaSyncEvent(expectation.directory) {
                metaNsiService.synchronize(readJson(path))
            }
            assertThat(resolveNsiName(expectation.directory, expectation.value))
                .describedAs("Расшифровка НСИ: ${expectation.directory}")
                .isEqualTo(expectation.name)
        }
    }

    /**
     * Проверяет состояние после прихода ИИ-агента: snapshot сохранён,
     * создана автоматическая связь PARTIAL, ручная строка сохранена.
     *
     * Проверки выполняются в отдельных транзакциях,
     * после завершения транзакции синхронизации.
     */
    private fun assertStateAfterAiAgent() {
        assertThat(findObjectRows()).hasSize(2)
        val agent = requireNotNull(
            transactionTemplate.execute { metaAiAgentStateRepository.findById(META_AGENT_GUID).orElse(null) }
        ) {
            "Snapshot ИИ-агента META должен быть сохранён"
        }

        assertThat(agent.ci).isEqualTo(AGENT_NUMBER)
        assertThat(agent.crossgoal).isEqualTo(CROSSGOAL_KEY)
        assertThat(agent.name).isEqualTo(AGENT_NAME)
        assertThat(agent.description).isEqualTo(AGENT_DESCRIPTION)
        assertThat(agent.isAgent == true).describedAs("isAgent").isTrue()
        assertThat(agent.gigausage).isEqualTo(GIGAUSAGE_ID)
        assertThat(agent.maturity).isEqualTo(AGENT_MATURITY)
        assertThat(agent.status).isEqualTo(AGENT_STATUS_GUID.toString())
        assertThat(agent.criticality).isEqualTo(CRITICALITY_GUID.toString())
        assertThat(agent.moduleControlObjectId).isEqualTo(CONTROL_OBJECT_GUID)
        assertThat(agent.processAbsent == true).describedAs("processAbsent").isTrue()
        assertEquals(readJson(AI_AGENT_JSON).get("process"), agent.process, "Массив процессов")
        assertThat(agent.g1LlmUsage == true).describedAs("g1LlmUsage").isTrue()
        assertThat(agent.g2ExternalSources == true).describedAs("g2ExternalSources").isTrue()
        assertThat(agent.g3ToolsSelect == true).describedAs("g3ToolsSelect").isTrue()
        assertThat(agent.g4AgentCycle == true).describedAs("g4AgentCycle").isTrue()
        assertThat(agent.g5Reproducibility == true).describedAs("g5Reproducibility").isTrue()
        assertThat(agent.sourceChangedAt.toInstant()).isEqualTo(SNAPSHOT_VERSION.toInstant())
        assertEquals(readJson(AI_AGENT_JSON), agent.rawPayload, "raw_payload AI без К2")
        assertThat(agent.receivedAt).isNotNull()

        val rows = findObjectRows()

        val manual = rows.single { it.id == manualObjectId }

        assertThat(manual.isActive)
            .describedAs("Исходная ручная строка не должна удаляться до прихода EDAS")
            .isTrue()
        assertThat(manual.source).isEqualTo(InitiativeMetaAiObjectSource.MANUAL)
        assertThat(manual.metaAgentGuid)
            .describedAs("Ручную строку нельзя связывать с агентом только по CROSSGOAL")
            .isNull()
        assertThat(manual.manualCiSolution).isEqualTo(MANUAL_CI_SOLUTION)
        assertThat(manual.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC)

        val automatic = rows.single { it.source == InitiativeMetaAiObjectSource.META_SYNC }
        automaticObjectId = automatic.id

        assertThat(automatic.isActive).describedAs("Автоматическая связь должна быть действующей").isTrue()
        assertThat(automatic.metaAgentGuid).isEqualTo(META_AGENT_GUID)
        assertThat(automatic.crossgoal).isEqualTo(CROSSGOAL_KEY)
        assertThat(automatic.syncStatus)
            .describedAs("Без EDAS КЭ не определён, поэтому статус PARTIAL")
            .isEqualTo(InitiativeMetaAiObjectSyncStatus.PARTIAL)
        assertThat(automatic.ciSolution)
            .describedAs("КЭ автоматической записи отсутствует до прихода EDAS")
            .isNull()
        assertThat(automatic.name).isEqualTo(AGENT_NAME)
        assertThat(automatic.isAgent == true).describedAs("isAgent").isTrue()
        assertThat(automatic.gigausage).isEqualTo(GIGAUSAGE_ID)

        assertThat(rows.filter { it.isActive }).describedAs("У инициативы две действующие строки: ручная и автоматическая")
            .hasSize(2)
        assertThat(activeRelationCountByGuid()).isEqualTo(1)
    }

    /**
     * Проверяет состояние после прихода EDAS: snapshot объекта управления сохранён,
     * GUID агента привязан к исходной ручной строке, статус SYNCED.
     */
    private fun assertStateAfterControlObject() {
        assertThat(findObjectRows()).hasSize(2)
        val controlObject = requireNotNull(
            transactionTemplate.execute {
                metaControlObjectStateRepository.findById(CONTROL_OBJECT_GUID).orElse(null)
            }
        ) {
            "Snapshot объекта управления EDAS должен быть сохранён"
        }

        assertThat(controlObject.kafkaId).isEqualTo(EDAS_KAFKA_ID)
        assertThat(controlObject.code).isEqualTo(EDAS_CODE)
        assertThat(controlObject.serviceDeskId).isEqualTo(MANUAL_CI_SOLUTION)
        assertThat(controlObject.shortName).isEqualTo(EDAS_SHORT_NAME)
        assertThat(controlObject.fullName).isEqualTo(EDAS_FULL_NAME)
        assertThat(controlObject.status).isEqualTo(CONTROL_OBJECT_STATUS_GUID.toString())
        assertThat(controlObject.aiTechnologies == true).describedAs("aiTechnologies").isTrue()
        assertThat(controlObject.releasedInPilotOperationDate?.toInstant()).isEqualTo(EDAS_PILOT_DATE.toInstant())
        assertThat(controlObject.releasedInProductionOperationDate?.toInstant()).isEqualTo(EDAS_PRODUCTION_DATE.toInstant())
        assertThat(controlObject.releaseNameProduction).isEqualTo(EDAS_RELEASE_NAME)
        assertThat(controlObject.releaseUrlProduction).isEqualTo(EDAS_RELEASE_URL)
        assertThat(controlObject.dateCreate?.toInstant()).isEqualTo(EDAS_CREATE_DATE.toInstant())
        assertThat(controlObject.dateLastChange.toInstant()).isEqualTo(SNAPSHOT_VERSION.toInstant())
        assertEquals(readJson(EDAS_CONTROL_OBJECT_JSON), controlObject.rawPayload, "raw_payload EDAS без К2")

        val rows = findObjectRows()

        val linked = rows.single { it.id == manualObjectId }

        assertThat(linked.source)
            .describedAs("При сопоставлении ручная строка изменяется, но не заменяется автоматической")
            .isEqualTo(InitiativeMetaAiObjectSource.MANUAL)
        assertThat(linked.metaAgentGuid)
            .describedAs("GUID агента META должен быть привязан к исходной ручной строке")
            .isEqualTo(META_AGENT_GUID)
        assertThat(linked.ciSolution).isEqualTo(MANUAL_CI_SOLUTION)
        assertThat(linked.manualCiSolution)
            .describedAs("Исходный ручной КЭ должен сохраниться")
            .isEqualTo(MANUAL_CI_SOLUTION)
        assertThat(linked.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
        assertThat(linked.lastSyncAt).isNotNull()
        assertThat(linked.name).isEqualTo(AGENT_NAME)
        assertThat(linked.isAgent == true).describedAs("isAgent").isTrue()
        assertThat(linked.gigausage).isEqualTo(GIGAUSAGE_ID)
        assertThat(linked.isActive == true).describedAs("isActive").isTrue()

        val activeRows = rows.filter { it.isActive }

        assertThat(activeRows).describedAs("У инициативы остаётся ровно одна действующая запись").hasSize(1)
        assertThat(activeRows.single().id).isEqualTo(manualObjectId)

        val partialAutomatic = rows.single { it.id == automaticObjectId }
        assertThat(partialAutomatic.metaAgentGuid).isNull()
        assertThat(partialAutomatic.ciSolution).isNull()
        assertThat(partialAutomatic.source).isEqualTo(InitiativeMetaAiObjectSource.META_SYNC)
        assertThat(partialAutomatic.isActive)
            .describedAs("Ранее созданная PARTIAL-запись должна быть деактивирована")
            .isFalse()

        assertThat(activeRelationCountByGuid()).isEqualTo(1)
    }

    /**
     * Проверяет состояние после прихода справочников: три значения НСИ сохранены,
     * связь агента осталась SYNCED, новые связи не появились.
     */
    private fun assertStateAfterNsi() {
        val expectedDirectories = nsiMessages().map { it.second }

        val storedValues = transactionTemplate.execute {
            metaNsiValueRepository.findAll()
                .filter { stored ->
                    expectedDirectories.any { it.directory == stored.id.directory && it.value == stored.id.value }
                }
        }.orEmpty()

        assertThat(storedValues)
            .describedAs("В meta_nsi_value сохранены три ожидаемые записи")
            .hasSize(expectedDirectories.size)

        expectedDirectories.forEach { expectation ->
            val stored = storedValues.single {
                it.id.directory == expectation.directory && it.id.value == expectation.value
            }

            assertThat(stored.id.value).isEqualTo(expectation.value)
            assertThat(stored.name).isEqualTo(expectation.name)
            assertThat(stored.sourceChangedAt?.toInstant()).isEqualTo(SNAPSHOT_VERSION.toInstant())
            assertThat(stored.isActive == true).describedAs("isActive").isTrue()
        }

        assertThat(
            resolveNsiName(
                NSI_AGENT_STATUS_DIRECTORY,
                AGENT_STATUS_GUID.toString()
            )
        ).isEqualTo(AGENT_STATUS_NAME)
        assertThat(resolveNsiName(NSI_CRITICALITY_DIRECTORY, CRITICALITY_GUID.toString())).isEqualTo(CRITICALITY_NAME)
        assertThat(resolveNsiName(NSI_CONTROL_OBJECT_STATUS_DIRECTORY, CONTROL_OBJECT_STATUS_GUID.toString()))
            .isEqualTo(CONTROL_OBJECT_STATUS_NAME)

        val activeRows = findObjectRows().filter { it.isActive }

        assertThat(activeRows).describedAs("Справочники не создают новых связей").hasSize(1)
        assertThat(activeRows.single().syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
        assertThat(activeRelationCountByGuid()).isEqualTo(1)
    }

    /**
     * Проверяет историю каждой операции по новым ID событий, а не по общему
     * количеству событий или времени создания. Проверяем одну запись на инициативу
     * за обработку сообщения, которое изменило отображаемые данные.
     * Тест выполняется без параллельной обработки посторонних событий в этой БД.
     */
    private fun assertNewMetaSyncEvent(step: String, action: () -> Unit) {
        val existingEventIds = testMetaSyncEvents().map { it.id }.toSet()

        action()

        val newEvents = testMetaSyncEvents().filter { it.id !in existingEventIds }
        assertThat(newEvents)
            .describedAs("$step: ожидается одно новое событие META_SYNC по затронутой инициативе")
            .hasSize(1)

        newEvents.forEach { event ->
            assertThat(event.initiativeId).describedAs("$step: инициатива события").isEqualTo(initiativeId)
            assertThat(event.eventType).isEqualTo(InitiativeAiObjectEventType.META_SYNC.name)
            assertThat(event.changedObjectsCount).describedAs("$step: количество изменённых объектов").isGreaterThan(0)
        }
    }

    /** Проверяет итоговую историю тестовой инициативы. */
    private fun assertMetaSyncHistory() {
        val events = historyEvents()
        assertThat(events).describedAs("История автоматической синхронизации должна быть создана").isNotEmpty()
        events.forEach { event ->
            assertThat(event.initiativeId).isEqualTo(initiativeId)
            assertThat(event.eventType).isEqualTo(InitiativeAiObjectEventType.META_SYNC.name)
            assertThat(event.changedObjectsCount).isGreaterThan(0)
        }
    }

    /**
     * Повторно читает итоговое состояние PostgreSQL по тестовым идентификаторам.
     */
    private fun assertFinalDatabaseState() {
        val snapshotCount = jdbcTemplate.queryForObject(
            "select count(*) from meta_ai_agent_state where meta_agent_guid = ?::uuid",
            Long::class.java,
            META_AGENT_GUID.toString(),
        )

        assertThat(snapshotCount).describedAs("Один snapshot AI").isEqualTo(1L)

        val controlObjectCount = jdbcTemplate.queryForObject(
            "select count(*) from meta_control_object_state where guid = ?::uuid",
            Long::class.java,
            CONTROL_OBJECT_GUID.toString(),
        )

        assertThat(controlObjectCount).describedAs("Один snapshot EDAS").isEqualTo(1L)

        val nsiCount = jdbcTemplate.queryForObject(
            """
            select count(*) from meta_nsi_value
            where (directory, value) in ((?, ?), (?, ?), (?, ?))
            """.trimIndent(),
            Long::class.java,
            NSI_AGENT_STATUS_DIRECTORY, AGENT_STATUS_GUID.toString(),
            NSI_CRITICALITY_DIRECTORY, CRITICALITY_GUID.toString(),
            NSI_CONTROL_OBJECT_STATUS_DIRECTORY, CONTROL_OBJECT_STATUS_GUID.toString(),
        )

        assertThat(nsiCount).describedAs("Три тестовые записи НСИ").isEqualTo(3L)

        val activeRows = findObjectRows().filter { it.isActive }

        assertThat(activeRows).describedAs("Одна действующая связь агента с инициативой").hasSize(1)

        val relation = activeRows.single()

        assertThat(relation.id).describedAs("ID исходной ручной записи сохраняется").isEqualTo(manualObjectId)
        assertThat(relation.source).isEqualTo(InitiativeMetaAiObjectSource.MANUAL)
        assertThat(relation.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
        assertThat(relation.manualCiSolution).isEqualTo(MANUAL_CI_SOLUTION)
        assertThat(relation.ciSolution).isEqualTo(MANUAL_CI_SOLUTION)

        assertThat(activeRelationCountByGuid()).describedAs("Дублей действующих связей нет").isEqualTo(1)

        assertThat(historyEvents()).describedAs("История автоматической синхронизации сохранена").isNotEmpty()
    }

    /**
     * Проверяет, что snapshots META, EDAS и НСИ отсутствуют перед сценарием.
     */
    private fun assertSnapshotsAbsent() {
        val present = transactionTemplate.execute {
            metaAiAgentStateRepository.existsById(SECOND_AGENT_GUID) ||
                    metaAiAgentStateRepository.findById(META_AGENT_GUID).isPresent ||
                    metaControlObjectStateRepository.findById(CONTROL_OBJECT_GUID).isPresent ||
                    metaNsiValueRepository.findAll().any { stored ->
                        (stored.id.directory == NSI_AGENT_STATUS_DIRECTORY && stored.id.value == AGENT_STATUS_GUID.toString()) ||
                                (stored.id.directory == NSI_CRITICALITY_DIRECTORY && stored.id.value == CRITICALITY_GUID.toString()) ||
                                (stored.id.directory == NSI_CONTROL_OBJECT_STATUS_DIRECTORY && stored.id.value == CONTROL_OBJECT_STATUS_GUID.toString())
                    }
        }

        assertThat(requireNotNull(present)).describedAs("Тестовые snapshots META отсутствуют перед сценарием").isFalse()
    }

    /**
     * Возвращает все строки связей тестовой инициативы, включая деактивированные.
     *
     * Читается через SQL: после открепления автоматической связи
     * её `meta_agent_guid` и `ci_solution` обнуляются, поэтому
     * репозиторные выборки по КЭ такую строку уже не вернут.
     */
    private fun findObjectRows(targetId: Long = initiativeId): List<ObjectRow> = jdbcTemplate.query(
        """
        select id, source, sync_status, meta_agent_guid, crossgoal,
               manual_ci_solution, ci_solution, name, is_agent, gigausage,
               is_active, last_sync_at
        from initiative_meta_ai_object
        where initiative_id = ?
        order by id
        """.trimIndent(),
        RowMapper { resultSet, _ ->
            ObjectRow(
                id = resultSet.getLong("id"),
                source = InitiativeMetaAiObjectSource.valueOf(resultSet.getString("source")),
                syncStatus = InitiativeMetaAiObjectSyncStatus.valueOf(resultSet.getString("sync_status")),
                metaAgentGuid = resultSet.getString("meta_agent_guid")?.let(UUID::fromString),
                crossgoal = resultSet.getString("crossgoal"),
                manualCiSolution = resultSet.getString("manual_ci_solution"),
                ciSolution = resultSet.getString("ci_solution"),
                name = resultSet.getString("name"),
                isAgent = resultSet.getObject("is_agent") as Boolean?,
                gigausage = resultSet.getString("gigausage"),
                isActive = resultSet.getBoolean("is_active"),
                lastSyncAt = resultSet.getObject("last_sync_at", OffsetDateTime::class.java),
            )
        },
        targetId,
    )

    /**
     * Возвращает количество действующих связей тестового GUID агента.
     */
    private fun activeRelationCountByGuid(guid: UUID = META_AGENT_GUID): Int {
        val count = jdbcTemplate.queryForObject(
            """
            select count(*)
            from initiative_meta_ai_object
            where meta_agent_guid = ?::uuid and is_active = true
            """.trimIndent(),
            Long::class.java,
            guid.toString(),
        )

        return requireNotNull(count).toInt()
    }

    /**
     * Возвращает количество событий META_SYNC тестовой инициативы.
     */
    private fun metaSyncEventCount(): Long = requireNotNull(
        jdbcTemplate.queryForObject(
            """
            select count(*)
            from initiative_ai_object_history
            where ai_agent_id = ? and event_type = ?
            """.trimIndent(),
            Long::class.java,
            initiativeId,
            InitiativeAiObjectEventType.META_SYNC.name,
        )
    )

    /** Возвращает события META_SYNC тестовых инициатив для проверки области изменений. */
    private fun testMetaSyncEvents(): List<HistoryEventRow> = jdbcTemplate.query(
        """
        select id, ai_agent_id, event_type, changed_objects_count, created_at
        from initiative_ai_object_history
        where event_type = ?
          and ai_agent_id in (select id from ai_agent where agent_id in (?, ?, ?))
        order by id
        """.trimIndent(),
        RowMapper { resultSet, _ ->
            HistoryEventRow(
                id = resultSet.getLong("id"),
                initiativeId = resultSet.getLong("ai_agent_id"),
                eventType = resultSet.getString("event_type"),
                changedObjectsCount = resultSet.getInt("changed_objects_count"),
                createdAt = resultSet.getTimestamp("created_at")?.toLocalDateTime(),
            )
        },
        InitiativeAiObjectEventType.META_SYNC.name, CROSSGOAL_KEY, SECOND_KEY, UNKNOWN_KEY,
    )

    /** Возвращает события автоматической синхронизации тестовой инициативы. */
    private fun historyEvents(): List<HistoryEventRow> =
        testMetaSyncEvents().filter { it.initiativeId == initiativeId }

    /**
     * Разрешает человекочитаемое значение справочника
     * по сохранённым идентификаторам.
     */
    private fun resolveNsiName(directory: String, value: String): String? = jdbcTemplate.queryForObject(
        """
        select name
        from meta_nsi_value
        where directory = ? and value = ? and is_active = true
        """.trimIndent(),
        String::class.java,
        directory,
        value,
    )

    /**
     * Читает JSON-сообщение из classpath тестовых ресурсов.
     */
    private fun readJson(path: String): ObjectNode = ClassPathResource(path).inputStream.use { inputStream ->
        val node = mapper.readTree(inputStream)
        require(node is ObjectNode) { "Ожидается JSON-объект: $path" }
        node
    }

    /**
     * Удаляет только данные этого теста.
     */
    private fun cleanupTestData() {
        executeSqlScript(CLEAR_META_DATA_SQL)
    }

    private data class NsiExpectation(val directory: String, val value: String, val name: String)

    private data class ObjectRow(
        val id: Long,
        val source: InitiativeMetaAiObjectSource,
        val syncStatus: InitiativeMetaAiObjectSyncStatus,
        val metaAgentGuid: UUID?,
        val crossgoal: String?,
        val manualCiSolution: String?,
        val ciSolution: String?,
        val name: String?,
        val isAgent: Boolean?,
        val gigausage: String?,
        val isActive: Boolean,
        val lastSyncAt: OffsetDateTime?,
    )

    private data class HistoryEventRow(
        val id: Long,
        val initiativeId: Long,
        val eventType: String,
        val changedObjectsCount: Int,
        val createdAt: LocalDateTime?,
    )

    private companion object {
        const val CLEAR_META_DATA_SQL = "integration/sql/clearMetaIntegrationData.sql"
        const val JSON_PATH = "integration/json/meta"

        const val AI_AGENT_JSON = "$JSON_PATH/ai-agent.json"
        const val EDAS_CONTROL_OBJECT_JSON = "$JSON_PATH/edas-control-object.json"
        const val NSI_AGENT_STATUS_JSON = "$JSON_PATH/nsi-ai-agent-status.json"
        const val NSI_CRITICALITY_JSON = "$JSON_PATH/nsi-criticality.json"
        const val NSI_CONTROL_OBJECT_STATUS_JSON = "$JSON_PATH/nsi-control-object-status.json"

        const val CROSSGOAL_KEY = "CROSSGOAL-12345"
        const val SECOND_KEY = "CROSSGOAL-9234567"
        const val SECOND_JIRA_ID = "9234567"
        const val UNKNOWN_KEY = "CROSSGOAL-9234568"
        const val CROSSGOAL_JIRA_ID = "12345"
        const val CROSSGOAL_PROJECT = "crossgoal"
        const val JIRA_INITIATIVE_TYPE = "initiative"
        const val SIGMA_JIRA_URL_PREFIX = "https://atlassianstack.sigma.sbrf.ru/jirasilver/browse/"

        const val MANUAL_CI_SOLUTION = "CI00000001"
        const val MANUAL_INITIATIVE_NAME = "Инициатива ручного ведения"

        const val AGENT_NUMBER = "AG-00000001"
        const val AGENT_NAME = "Тестовый ИИ-агент META"
        const val AGENT_DESCRIPTION = "Проверка автоматической синхронизации"
        const val GIGAUSAGE_ID = "GIGAUSAGE-001"
        const val AGENT_MATURITY = 500

        const val EDAS_KAFKA_ID = 1001L
        const val EDAS_CODE = "TEST-MODULE-001"
        const val EDAS_SHORT_NAME = "Тестовый модуль EDAS"
        const val EDAS_FULL_NAME = "Тестовый объект управления EDAS"
        const val EDAS_RELEASE_NAME = "release-1"
        const val EDAS_RELEASE_URL = "https://example.org/release-1"
        const val ANALYSIS_STATUS_CODE = "analysis"

        const val NSI_AGENT_STATUS_DIRECTORY = "ai_agent_status"
        const val NSI_CRITICALITY_DIRECTORY = "as_criticality_type"
        const val NSI_CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"
        const val AGENT_STATUS_NAME = "Проектирование"
        const val CRITICALITY_NAME = "Mission Critical"
        const val CONTROL_OBJECT_STATUS_NAME = "Промышленная эксплуатация"

        val SECOND_AGENT_GUID = UUID.fromString("550e8400-e29b-41d4-a716-446655440005")
        val META_AGENT_GUID = UUID.fromString("550e8400-e29b-41d4-a716-446655440001")
        val CONTROL_OBJECT_GUID = UUID.fromString("550e8400-e29b-41d4-a716-446655440000")
        val AGENT_STATUS_GUID = UUID.fromString("550e8400-e29b-41d4-a716-446655440002")
        val CRITICALITY_GUID = UUID.fromString("550e8400-e29b-41d4-a716-446655440003")
        val CONTROL_OBJECT_STATUS_GUID = UUID.fromString("550e8400-e29b-41d4-a716-446655440004")

        /** Версия date_last_change / ct_modify из JSON-сообщений, приведённая к UTC. */
        val SNAPSHOT_VERSION: OffsetDateTime =
            OffsetDateTime.of(2026, 12, 4, 9, 0, 0, 0, ZoneOffset.UTC)

        val NEXT_VERSION = SNAPSHOT_VERSION.plusMinutes(1)

        val EDAS_PILOT_DATE: OffsetDateTime =
            OffsetDateTime.of(2026, 10, 1, 10, 0, 0, 0, ZoneOffset.UTC)

        val EDAS_PRODUCTION_DATE: OffsetDateTime =
            OffsetDateTime.of(2026, 11, 1, 10, 0, 0, 0, ZoneOffset.UTC)

        val EDAS_CREATE_DATE: OffsetDateTime =
            OffsetDateTime.of(2026, 9, 1, 10, 0, 0, 0, ZoneOffset.UTC)
    }
}


```
