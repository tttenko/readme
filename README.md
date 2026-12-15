```java

package ru.sber.prm.integration.meta

import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.AfterEach
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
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
import ru.sber.prm.integration.AbstractJUnitIntegrationTest
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.meta.MetaAiAgentService
import ru.sber.prm.service.meta.MetaControlObjectService
import ru.sber.prm.service.meta.MetaNsiService
import tools.jackson.databind.node.ObjectNode
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.UUID


/**
 * Интеграционный Happy Path: реальные сервисы, JPA, Liquibase и Embedded PostgreSQL.
 * Kafka, Feign и авторизация внутренних HTTP-методов не входят в область теста.
 */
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

        assertNewMetaSyncEvent("AI Agent") { receiveAiAgent() }
        assertStateAfterAiAgent()

        assertNewMetaSyncEvent("EDAS") { receiveControlObject() }
        assertStateAfterControlObject()

        receiveNsiItems()
        assertStateAfterNsi()

        assertMetaSyncHistory()

        assertFinalDatabaseState()
    }

    /**
     * Создаёт тестовую CROSSGOAL-инициативу, её Jira-связь
     * и исходную ручную строку связанного AI-объекта с исходным КЭ.
     *
     * Ручная строка существует до первого сообщения META
     * и не должна удаляться при последующей автоматической синхронизации.
     */
    private fun prepareInitiative() {
        val initiative = aiAgentRepository.saveAndFlush(
            AIAgentEntity(
                agentId = CROSSGOAL_KEY,
                agentName = MANUAL_INITIATIVE_NAME,
                agentJiraUrl = CROSSGOAL_KEY,
            ).apply {
                disabled = false
                created = LocalDateTime.now()
            }
        )

        initiativeId = initiative.id

        jiraIssueRepository.saveAndFlush(
            JiraIssueEntity(
                agent = initiative,
                type = JIRA_INITIATIVE_TYPE,
                project = CROSSGOAL_PROJECT,
                jiraKey = CROSSGOAL_KEY,
                jiraId = CROSSGOAL_JIRA_ID,
                jiraUrl = "$SIGMA_JIRA_URL_PREFIX$CROSSGOAL_KEY",
            )
        )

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
    private fun receiveNsiItems() {
        val messages = listOf(
            NSI_AGENT_STATUS_JSON to NsiExpectation(NSI_AGENT_STATUS_DIRECTORY, AGENT_STATUS_GUID.toString(), AGENT_STATUS_NAME),
            NSI_CRITICALITY_JSON to NsiExpectation(NSI_CRITICALITY_DIRECTORY, CRITICALITY_GUID.toString(), CRITICALITY_NAME),
            NSI_CONTROL_OBJECT_STATUS_JSON to NsiExpectation(NSI_CONTROL_OBJECT_STATUS_DIRECTORY, CONTROL_OBJECT_STATUS_GUID.toString(), CONTROL_OBJECT_STATUS_NAME),
        )

        messages.forEach { (path, expectation) ->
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
        assertEquals(readJson(AI_AGENT_JSON), agent.rawPayload, "Полный raw_payload AI")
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

        assertThat(rows.filter { it.isActive }).describedAs("У инициативы две действующие строки: ручная и автоматическая").hasSize(2)
        assertThat(activeRelationCountByGuid()).isEqualTo(1)
    }

    /**
     * Проверяет состояние после прихода EDAS: snapshot объекта управления сохранён,
     * GUID агента привязан к исходной ручной строке, статус SYNCED.
     */
    private fun assertStateAfterControlObject() {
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
        assertEquals(readJson(EDAS_CONTROL_OBJECT_JSON), controlObject.rawPayload, "Полный raw_payload EDAS")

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
        val expectedDirectories = listOf(
            NsiExpectation(NSI_AGENT_STATUS_DIRECTORY, AGENT_STATUS_GUID.toString(), AGENT_STATUS_NAME),
            NsiExpectation(NSI_CRITICALITY_DIRECTORY, CRITICALITY_GUID.toString(), CRITICALITY_NAME),
            NsiExpectation(NSI_CONTROL_OBJECT_STATUS_DIRECTORY, CONTROL_OBJECT_STATUS_GUID.toString(), CONTROL_OBJECT_STATUS_NAME),
        )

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

        assertThat(resolveNsiName(NSI_AGENT_STATUS_DIRECTORY, AGENT_STATUS_GUID.toString())).isEqualTo(AGENT_STATUS_NAME)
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
        val existingEventIds = allMetaSyncEvents().map { it.id }.toSet()

        action()

        val newEvents = allMetaSyncEvents().filter { it.id !in existingEventIds }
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

        assertThat(snapshotCount).describedAs("Один snapshot AI").isEqualTo(1)

        val controlObjectCount = jdbcTemplate.queryForObject(
            "select count(*) from meta_control_object_state where guid = ?::uuid",
            Long::class.java,
            CONTROL_OBJECT_GUID.toString(),
        )

        assertThat(controlObjectCount).describedAs("Один snapshot EDAS").isEqualTo(1)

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

        assertThat(nsiCount).describedAs("Три тестовые записи НСИ").isEqualTo(3)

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
    private fun findObjectRows(): List<ObjectRow> = jdbcTemplate.query(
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
        initiativeId,
    )

    /**
     * Возвращает количество действующих связей тестового GUID агента.
     */
    private fun activeRelationCountByGuid(): Int {
        val count = jdbcTemplate.queryForObject(
            """
            select count(*)
            from initiative_meta_ai_object
            where meta_agent_guid = ?::uuid and is_active = true
            """.trimIndent(),
            Long::class.java,
            META_AGENT_GUID.toString(),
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

    /** Возвращает события META_SYNC всех инициатив для проверки области изменений. */
    private fun allMetaSyncEvents(): List<HistoryEventRow> = jdbcTemplate.query(
        """
        select id, ai_agent_id, event_type, changed_objects_count, created_at
        from initiative_ai_object_history
        where event_type = ?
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
        InitiativeAiObjectEventType.META_SYNC.name,
    )

    /** Возвращает события автоматической синхронизации тестовой инициативы. */
    private fun historyEvents(): List<HistoryEventRow> =
        allMetaSyncEvents().filter { it.initiativeId == initiativeId }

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

        const val NSI_AGENT_STATUS_DIRECTORY = "ai_agent_status"
        const val NSI_CRITICALITY_DIRECTORY = "as_criticality_type"
        const val NSI_CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"
        const val AGENT_STATUS_NAME = "Проектирование"
        const val CRITICALITY_NAME = "Mission Critical"
        const val CONTROL_OBJECT_STATUS_NAME = "Промышленная эксплуатация"

        val META_AGENT_GUID = java.util.UUID.fromString("550e8400-e29b-41d4-a716-446655440001")
        val CONTROL_OBJECT_GUID = java.util.UUID.fromString("550e8400-e29b-41d4-a716-446655440000")
        val AGENT_STATUS_GUID = java.util.UUID.fromString("550e8400-e29b-41d4-a716-446655440002")
        val CRITICALITY_GUID = java.util.UUID.fromString("550e8400-e29b-41d4-a716-446655440003")
        val CONTROL_OBJECT_STATUS_GUID = java.util.UUID.fromString("550e8400-e29b-41d4-a716-446655440004")

        /** Версия date_last_change / ct_modify из JSON-сообщений, приведённая к UTC. */
        val SNAPSHOT_VERSION: OffsetDateTime =
            OffsetDateTime.of(2026, 12, 4, 9, 0, 0, 0, ZoneOffset.UTC)

        val EDAS_PILOT_DATE: OffsetDateTime =
            OffsetDateTime.of(2026, 10, 1, 10, 0, 0, 0, ZoneOffset.UTC)

        val EDAS_PRODUCTION_DATE: OffsetDateTime =
            OffsetDateTime.of(2026, 11, 1, 10, 0, 0, 0, ZoneOffset.UTC)

        val EDAS_CREATE_DATE: OffsetDateTime =
            OffsetDateTime.of(2026, 9, 1, 10, 0, 0, 0, ZoneOffset.UTC)
    }
}

/*
 * Очистка данных Happy Path META. Выполнять только в тестовой PostgreSQL.
 * Удаляем записи выделенной тестовой инициативы и snapshots с тестовыми GUID.
 * Общие справочники и записи других инициатив с таким же КЭ не удаляем.
 */

-- История и связи удаляются до инициативы и snapshots.
delete from initiative_ai_object_history
where ai_agent_id in (
    select id
    from ai_agent
    where agent_id = 'CROSSGOAL-12345'
      and agent_jira_url = 'CROSSGOAL-12345'
      and agent_name = 'Инициатива ручного ведения'
);

delete from initiative_meta_ai_object
where initiative_id in (
    select id
    from ai_agent
    where agent_id = 'CROSSGOAL-12345'
      and agent_jira_url = 'CROSSGOAL-12345'
      and agent_name = 'Инициатива ручного ведения'
);

delete from jira_issue
where agent_id in (
    select id
    from ai_agent
    where agent_id = 'CROSSGOAL-12345'
      and agent_jira_url = 'CROSSGOAL-12345'
      and agent_name = 'Инициатива ручного ведения'
);

delete from ai_agent
where agent_id = 'CROSSGOAL-12345'
  and agent_jira_url = 'CROSSGOAL-12345'
  and agent_name = 'Инициатива ручного ведения';

delete from meta_ai_agent_state
where meta_agent_guid = '550e8400-e29b-41d4-a716-446655440001'::uuid;

delete from meta_control_object_state
where guid = '550e8400-e29b-41d4-a716-446655440000'::uuid;

delete from meta_nsi_value
where (directory, value) in (
    ('ai_agent_status', '550e8400-e29b-41d4-a716-446655440002'),
    ('as_criticality_type', '550e8400-e29b-41d4-a716-446655440003'),
    ('as_status_type', '550e8400-e29b-41d4-a716-446655440004')
);

{
  "guid": "550e8400-e29b-41d4-a716-446655440100",
  "kafka_id": 9001,
  "code": "MODULE-9001",
  "service_desk_id": "CI00000901",
  "short_name": "Тестовый модуль",
  "full_name": "Тестовый объект управления EDAS",
  "short_description": "Проверка синхронизации META",
  "status": "550e8400-e29b-41d4-a716-446655440103",
  "ai_technologies": true,
  "is_reusable": false,
  "released_in_pilot_operation_date": "2026-11-01T10:00:00Z",
  "released_in_production_operation_date": "2026-12-01T10:00:00Z",
  "release_name_trial": "release-1.0",
  "release_url_trial": "https://example.com/releases/1.0",
  "release_name_production": "release-2.0",
  "release_url_production": "https://example.com/releases/2.0",
  "date_create": "2026-11-01T09:00:00Z",
  "date_last_change": "2026-12-14T09:00:00Z"
}

{
  "id": "550e8400-e29b-41d4-a716-446655440101",
  "ci": "AG-00000901",
  "crossgoal": "CROSSGOAL-12345",
  "name": "Тестовый ИИ-агент META",
  "description": "Проверка автоматической синхронизации",
  "is_agent": true,
  "gigausage": "GIGAUSAGE-9001",
  "status": "550e8400-e29b-41d4-a716-446655440102",
  "criticality": "550e8400-e29b-41d4-a716-446655440104",
  "maturity": 500,
  "process_absent": false,
  "process": [
    "550e8400-e29b-41d4-a716-446655440105"
  ],
  "ekou": [100, 200],
  "g1_llm_usage": true,
  "g2_external_sources": true,
  "g3_tools_select": true,
  "g4_agent_cycle": true,
  "g5_reproducibility": true,
  "validation": true,
  "risk_assessment": false,
  "module_control_object_id": "550e8400-e29b-41d4-a716-446655440100",
  "fp_control_object_id": null,
  "date_last_change": "2026-12-14T09:00:00Z"
}

{
  "directory": "ai_agent_status",
  "ck_id": "550e8400-e29b-41d4-a716-446655440102",
  "ck_parent": null,
  "ck_code": "DESIGN",
  "cv_name": "Проектирование",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}

{
  "directory": "as_status_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440103",
  "ck_parent": null,
  "ck_code": "EXPLOIT",
  "cv_name": "Промышленная эксплуатация",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}

{
  "directory": "as_criticality_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440104",
  "ck_parent": null,
  "ck_code": "MISSION_CRITICAL",
  "cv_name": "Mission Critical",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}


logging:
  level:
    root: WARN

    # Наша интеграция с META
    ru.sber.prm.sdex.kafka.MetaKafkaMessageProcessor: INFO
    ru.sber.prm.sdex.kafka.MetaKafkaConsumerConfiguration: INFO
    ru.sber.prm.sdex.client.aibackend: INFO

    # Существующие интеграции
    ru.sber.prm.sdex.scheduler: WARN
    ru.sber.prm.sdex.service: WARN
    ru.sber.prm.sdex.kafka.SdexDatasetStatusProducer: WARN
    ru.sber.prm.sdex.kafka.SendUploadStatusOfRegisterProducer: WARN
    ru.sber.prm.sdex.client.sbp.feign.FeignSbpClient: WARN

    # Системное логирование
    org.apache.kafka: WARN
    org.springframework.kafka: WARN
    org.springframework.cloud.stream: WARN
    org.springframework.integration: WARN
    org.springframework: WARN
    org.hibernate: WARN
    com.zaxxer.hikari: WARN
    liquibase: WARN



```
