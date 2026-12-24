```java

package ru.sber.prm.integration.meta

import io.mockk.clearMocks
import io.mockk.every
import io.mockk.mockk
import io.mockk.verify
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
import org.springframework.http.HttpStatus
import org.springframework.jdbc.core.JdbcTemplate
import org.springframework.jdbc.core.RowMapper
import org.springframework.test.annotation.DirtiesContext
import org.springframework.test.context.ActiveProfiles
import org.springframework.test.context.bean.override.convention.TestBean
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import org.springframework.transaction.support.TransactionTemplate
import ru.sber.prm.client.feign.InternalMetaFeignClient
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.JiraIssueEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.integration.AbstractJUnitIntegrationTest
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.StatusRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.aiagent.CiSolutionsUpdater
import ru.sber.prm.service.meta.MetaAiAgentService
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.meta.MetaControlObjectService
import ru.sber.prm.service.meta.MetaInitialLoadCompletionService
import ru.sber.prm.service.meta.MetaLocalSyncStatusResolver
import ru.sber.prm.service.meta.MetaNsiService
import ru.sber.prm.service.meta.MetaSnapshotLockService
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.*
import java.util.concurrent.CyclicBarrier
import java.util.concurrent.Executors
import java.util.concurrent.TimeUnit

/**
 * Интеграционные тесты синхронизации данных META.
 *
 * Проверяет:
 * - обработку сообщений AI, EDAS и НСИ;
 * - контроль версий и идемпотентность;
 * - исключение запрещённых атрибутов К2;
 * - сопоставление агентов META с инициативами;
 * - управление локальными и защищёнными КЭ;
 * - завершение первоначальной загрузки;
 * - формирование истории META_SYNC;
 * - атомарность изменений и откат транзакций.
 *
 * Использует реальные сервисы, JPA-репозитории,
 * Liquibase и Embedded PostgreSQL.
 *
 * Взаимодействие с prm-integr заменено тестовым Feign-клиентом.
 */
@Execution(ExecutionMode.SAME_THREAD)
@ActiveProfiles("integration-test")
@Transactional(propagation = Propagation.NOT_SUPPORTED)
@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)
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
    private lateinit var initialLoadCompletionService: MetaInitialLoadCompletionService

    @Autowired
    private lateinit var localSyncStatusResolver: MetaLocalSyncStatusResolver

    @Autowired
    private lateinit var metaSnapshotLockService: MetaSnapshotLockService

    @Autowired
    private lateinit var ciSolutionsUpdater: CiSolutionsUpdater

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

    @TestBean(methodName = "createInternalMetaFeignClient")
    private lateinit var internalMetaFeignClient: InternalMetaFeignClient

    private var initiativeId: Long = 0L
    private var manualObjectId: Long = 0L
    private var automaticObjectId: Long = 0L

    /**
     * Подготавливает тестовую инициативу и локальный AI-объект.
     */
    @BeforeEach
    fun setUp() {
        clearMocks(internalMetaFeignClient)

        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } returns false

        cleanupTestData()

        transactionTemplate.executeWithoutResult {
            prepareInitiative()
        }

        assertSnapshotsAbsent()
    }

    /**
     * Удаляет тестовые данные после выполнения сценария.
     */
    @AfterEach
    fun tearDown() {
        cleanupTestData()
    }

    // ============================================================
    // Первичная синхронизация AI, EDAS и НСИ
    // ============================================================

    /**
     * Проверяет полный сценарий автоматической синхронизации
     * инициативы и исключение запрещённых атрибутов К2.
     */
    @Test
    fun `should link manually created initiative to META AI agent after EDAS arrives`() {
        assertEquals(0L, metaSyncEventCount())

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

        assertNewMetaSyncEvent("AI Agent") {
            metaAiAgentService.synchronize(agentMessage)
        }

        assertStateAfterAiAgent()

        assertNewMetaSyncEvent("EDAS") {
            metaControlObjectService.synchronize(controlMessage)
        }

        assertStateAfterControlObject()

        receiveNsiItems()

        assertStateAfterNsi()

        assertMetaSyncHistory()

        assertEquals(
            listOf(1, 2, 1, 1, 1),
            historyEvents().map { it.changedObjectsCount }
        )

        assertFinalDatabaseState()
    }

    /**
     * При отсутствии объекта управления агент имеет PARTIAL
     * до получения соответствующего сообщения EDAS.
     */
    @Test
    fun `agent before EDAS stays partial until EDAS resolves the CI`() {
        assertNewMetaSyncEvent("Агент без EDAS") {
            receiveAiAgent()
        }

        assertStateAfterAiAgent()

        assertThat(
            metaControlObjectStateRepository.existsById(CONTROL_OBJECT_GUID)
        ).isFalse()

        assertNewMetaSyncEvent("Поздний EDAS") {
            receiveControlObject()
        }

        assertStateAfterControlObject()

        assertThat(historyEvents().map { it.changedObjectsCount })
            .containsExactly(1, 2)
    }

    /**
     * Если объект управления уже сохранён,
     * агент сразу сопоставляется с локальным КЭ.
     */
    @Test
    fun `EDAS before agent links the existing manual row immediately`() {
        assertNewMetaSyncEvent("Получение EDAS до AI") {
            receiveControlObject()
        }

        assertEquals(1, historyEvents().single().changedObjectsCount)

        val manual = findObjectRows().single()

        assertEquals(manualObjectId, manual.id)
        assertThat(manual.metaAgentGuid).isNull()
        assertThat(manual.lastSyncAt).isNull()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            manual.syncStatus
        )

        assertThat(
            metaAiAgentStateRepository.existsById(META_AGENT_GUID)
        ).isFalse()

        assertNewMetaSyncEvent("Сопоставление по известному КЭ") {
            receiveAiAgent()
        }

        assertLinkedManual()

        assertThat(
            findObjectRows().filter {
                it.isActive && it.source == InitiativeMetaAiObjectSource.META_SYNC
            }
        ).isEmpty()
    }

    // ============================================================
    // Контроль версий и идемпотентность
    // ============================================================

    /**
     * Повторная доставка сообщений не изменяет snapshots,
     * связи, технические даты и историю.
     */
    @Test
    fun `identical deliveries of all five messages preserve snapshots relations and history`() {
        linkManual()
        receiveNsiItems()
        assertStateAfterNsi()

        assertNoDatabaseChange("Повтор агента") {
            receiveAiAgent()
        }

        assertNoDatabaseChange("Повтор EDAS") {
            receiveControlObject()
        }

        assertNoDatabaseChange("Та же версия AI с другим CROSSGOAL") {
            metaAiAgentService.synchronize(
                readJson(AI_AGENT_JSON).apply {
                    put("crossgoal", UNKNOWN_KEY)
                }
            )
        }

        assertNoDatabaseChange("Та же версия EDAS с другим КЭ") {
            metaControlObjectService.synchronize(
                readJson(EDAS_CONTROL_OBJECT_JSON).apply {
                    put("service_desk_id", "CI00000099")
                }
            )
        }

        nsiMessages().forEach { (path, expectation) ->
            assertNoDatabaseChange("Повтор ${expectation.directory}") {
                metaNsiService.synchronize(readJson(path))
            }

            assertNoDatabaseChange("Конфликт версий ${expectation.directory}") {
                metaNsiService.synchronize(
                    readJson(path).apply {
                        put("cv_name", "Конфликт версий")
                    }
                )
            }
        }

        assertLinkedManual()
    }

    /**
     * Устаревшие сообщения не перезаписывают актуальные
     * данные и не изменяют действующие связи.
     */
    @Test
    fun `older messages cannot overwrite newer values or change links`() {
        linkManual()
        receiveNsiItems()

        val older = SNAPSHOT_VERSION.minusMinutes(1).toString()

        assertNoDatabaseChange("Устаревший AI") {
            metaAiAgentService.synchronize(
                readJson(AI_AGENT_JSON).apply {
                    put("date_last_change", older)
                    put("name", "Устаревшее имя")
                    put("crossgoal", UNKNOWN_KEY)
                }
            )
        }

        assertNoDatabaseChange("Устаревший EDAS") {
            metaControlObjectService.synchronize(
                readJson(EDAS_CONTROL_OBJECT_JSON).apply {
                    put("date_last_change", older)
                    put("service_desk_id", "CI00000099")
                }
            )
        }

        nsiMessages().forEach { (path, expectation) ->
            assertNoDatabaseChange("Устаревший ${expectation.directory}") {
                metaNsiService.synchronize(
                    readJson(path).apply {
                        put("ct_modify", older)
                        put("cv_name", "Старое значение")
                        put("cl_deleted", true)
                    }
                )
            }
        }

        assertLinkedManual()
    }

    /**
     * Новая версия AI заменяет отображаемые атрибуты
     * и сохраняет идентификатор локальной записи.
     */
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

        assertNewMetaSyncEvent("Обновление агента") {
            metaAiAgentService.synchronize(update)
        }

        val snapshot = metaAiAgentStateRepository
            .findById(META_AGENT_GUID)
            .orElseThrow()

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

        assertEquals(1, historyEvents().last().changedObjectsCount)

        assertNoDatabaseChange("Повтор обновления AI") {
            metaAiAgentService.synchronize(update.deepCopy())
        }

        val before = databaseState()
        val version = NEXT_VERSION.plusMinutes(1)

        val expected = update.deepCopy().apply {
            put("date_last_change", version.toString())
        }

        val incoming = expected.deepCopy().apply {
            put("block_owner", "another-block")
            put("execution_aef", false)
        }

        metaAiAgentService.synchronize(incoming)

        val stored = metaAiAgentStateRepository
            .findById(META_AGENT_GUID)
            .orElseThrow()

        assertEquals(version.toInstant(), stored.sourceChangedAt.toInstant())
        assertEquals(expected, stored.rawPayload)

        assertEquals(before - "AI", databaseState() - "AI")
    }

    /**
     * Изменение только запрещённых атрибутов EDAS
     * не создаёт изменений пользовательских данных.
     */
    @Test
    fun `EDAS restricted fields do not affect relations or history`() {
        linkManual()

        val before = databaseState()

        val expected = nextControlObject()

        val incoming = expected.deepCopy().apply {
            put("block_owner", "restricted")
            put("block_owner_name", "restricted")
            put("centralization_level", "restricted")
            put("technological_status", "restricted")
            put("outside_sbergile", true)
        }

        metaControlObjectService.synchronize(incoming)

        val stored = metaControlObjectStateRepository
            .findById(CONTROL_OBJECT_GUID)
            .orElseThrow()

        assertEquals(expected, stored.rawPayload)
        assertEquals(NEXT_VERSION.toInstant(), stored.dateLastChange.toInstant())

        assertEquals(before - "EDAS", databaseState() - "EDAS")

        assertLinkedManual()
    }

    /**
     * Повторный пересчёт инициативы без изменения исходных
     * данных сохраняет действующую связь.
     */
    @Test
    fun `initiative recalculation preserves existing META binding`() {
        linkManual()

        assertNoDatabaseChange("Повторный пересчёт инициативы") {
            transactionTemplate.executeWithoutResult {
                synchronizationService.synchronizeByInitiative(
                    initiativeId,
                    setOf(CROSSGOAL_KEY)
                )
            }
        }

        assertLinkedManual()
    }

    // ============================================================
    // Сопоставление и перенос агентов
    // ============================================================

    /**
     * При нескольких агентах с одинаковым КЭ ручная запись
     * освобождается до устранения неоднозначности.
     */
    @Test
    fun `two agents sharing a CI release manual row and remaining agent rebinds`() {
        linkManual()

        val secondAgent = secondAgentMessage()

        assertNewMetaSyncEvent("Получение второго агента") {
            metaAiAgentService.synchronize(secondAgent)
        }

        assertEquals(
            secondAgent,
            metaAiAgentStateRepository.findById(SECOND_AGENT_GUID)
                .orElseThrow().rawPayload
        )

        assertReleasedManual()

        val active = findObjectRows().filter { it.isActive }

        assertThat(active).hasSize(3)

        val automatic = active.filter {
            it.source == InitiativeMetaAiObjectSource.META_SYNC
        }

        assertThat(automatic).hasSize(2)

        assertThat(automatic.map { it.metaAgentGuid })
            .containsExactlyInAnyOrder(META_AGENT_GUID, SECOND_AGENT_GUID)

        automatic.forEach {
            assertEquals(MANUAL_CI_SOLUTION, it.ciSolution)
            assertEquals(CROSSGOAL_KEY, it.crossgoal)

            assertEquals(
                InitiativeMetaAiObjectSyncStatus.SYNCED,
                it.syncStatus
            )

            assertEquals(
                1,
                activeRelationCountByGuid(requireNotNull(it.metaAgentGuid))
            )
        }

        assertEquals(
            "Второй агент",
            automatic.single { it.metaAgentGuid == SECOND_AGENT_GUID }.name
        )

        assertNoDatabaseChange("Повтор второго агента") {
            metaAiAgentService.synchronize(secondAgent.deepCopy())
        }

        assertThat(actualCiSolutions())
            .containsExactly(MANUAL_CI_SOLUTION)

        val detached = secondAgent.deepCopy().apply {
            put("date_last_change", NEXT_VERSION.toString())
            putNull("crossgoal")
        }

        assertNewMetaSyncEvent("Устранение неоднозначности") {
            metaAiAgentService.synchronize(detached)
        }

        assertLinkedManual()

        assertEquals(0, activeRelationCountByGuid(SECOND_AGENT_GUID))

        assertEquals(
            detached,
            metaAiAgentStateRepository.findById(SECOND_AGENT_GUID)
                .orElseThrow().rawPayload
        )
    }

    /**
     * Новая версия AI с другим CROSSGOAL переносит агента
     * и формирует историю для обеих инициатив.
     */
    @Test
    fun `changing crossgoal moves the agent to another initiative and records both events`() {
        linkManual()

        val destinationId = createSecondInitiative()

        val before = testMetaSyncEvents().toSet()

        val move = nextAgent().apply {
            put("crossgoal", SECOND_KEY)
        }

        metaAiAgentService.synchronize(move)

        assertEquals(
            move,
            metaAiAgentStateRepository.findById(META_AGENT_GUID)
                .orElseThrow().rawPayload
        )

        assertReleasedManual()

        assertEquals(1, findObjectRows().count { it.isActive })

        val target = findObjectRows(destinationId)
            .single { it.isActive }

        assertEquals(
            InitiativeMetaAiObjectSource.META_SYNC,
            target.source
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            target.syncStatus
        )

        assertEquals(SECOND_KEY, target.crossgoal)
        assertEquals(META_AGENT_GUID, target.metaAgentGuid)
        assertEquals(MANUAL_CI_SOLUTION, target.ciSolution)
        assertEquals(AGENT_NAME, target.name)

        assertEquals(1, activeRelationCountByGuid())

        val events = testMetaSyncEvents() - before

        assertThat(events.map { it.initiativeId })
            .containsExactlyInAnyOrder(initiativeId, destinationId)

        events.forEach {
            assertEquals(1, it.changedObjectsCount)
        }

        assertNoDatabaseChange("Повтор переноса") {
            metaAiAgentService.synchronize(move.deepCopy())
        }
    }

    /**
     * Удаление CROSSGOAL отвязывает агента и восстанавливает
     * исходный ручной КЭ.
     */
    @Test
    fun `clearing crossgoal detaches agent and restores the original manual CI`() {
        linkManual()

        val detached = nextAgent().apply {
            putNull("crossgoal")
        }

        assertNewMetaSyncEvent("Удаление CROSSGOAL") {
            metaAiAgentService.synchronize(detached)
        }

        val snapshot = metaAiAgentStateRepository
            .findById(META_AGENT_GUID)
            .orElseThrow()

        assertEquals(detached, snapshot.rawPayload)
        assertThat(snapshot.crossgoal).isNull()

        assertEquals(
            NEXT_VERSION.toInstant(),
            snapshot.sourceChangedAt.toInstant()
        )

        assertReleasedManual()

        assertEquals(1, findObjectRows().count { it.isActive })
        assertEquals(0, activeRelationCountByGuid())

        assertNoDatabaseChange("Повтор отвязки") {
            metaAiAgentService.synchronize(detached.deepCopy())
        }

        assertNoDatabaseChange("Старая версия AI после отвязки") {
            receiveAiAgent()
        }

        assertNoDatabaseChange("Конфликт версии AI после отвязки") {
            metaAiAgentService.synchronize(nextAgent())
        }
    }

    /**
     * Совпадения только по КЭ недостаточно
     * для привязки агента к инициативе.
     */
    @Test
    fun `unknown crossgoal stores only the snapshot even if CI matches`() {
        receiveControlObject()

        assertEquals(0L, initiativeCountByKey(UNKNOWN_KEY))

        val before = databaseState()

        val orphan = readJson(AI_AGENT_JSON).apply {
            put("crossgoal", UNKNOWN_KEY)
        }

        metaAiAgentService.synchronize(orphan)

        val snapshot = metaAiAgentStateRepository
            .findById(META_AGENT_GUID)
            .orElseThrow()

        assertEquals(orphan, snapshot.rawPayload)
        assertEquals(UNKNOWN_KEY, snapshot.crossgoal)
        assertEquals(CONTROL_OBJECT_GUID, snapshot.moduleControlObjectId)

        assertEquals(before - "AI", databaseState() - "AI")

        assertEquals(0, activeRelationCountByGuid())
        assertEquals(0L, initiativeCountByKey(UNKNOWN_KEY))
    }

    /**
     * Смена КЭ в EDAS освобождает исходную ручную запись.
     * Восстановление КЭ повторно сопоставляет эту же запись.
     */
    @Test
    fun `EDAS CI change releases manual row and restoring the CI binds the same row again`() {
        linkManual()

        val previousAgent = databaseState().getValue("AI")

        val update = nextControlObject().apply {
            put("service_desk_id", SECOND_CI_SOLUTION)
        }

        assertNewMetaSyncEvent("Смена КЭ EDAS") {
            metaControlObjectService.synchronize(update)
        }

        val module = metaControlObjectStateRepository
            .findById(CONTROL_OBJECT_GUID)
            .orElseThrow()

        assertEquals(SECOND_CI_SOLUTION, module.serviceDeskId)

        assertEquals(
            NEXT_VERSION.toInstant(),
            module.dateLastChange.toInstant()
        )

        assertReleasedManual()

        val automatic = assertAutomaticRelation(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            SECOND_CI_SOLUTION
        )

        assertEquals(2, historyEvents().last().changedObjectsCount)

        assertNoDatabaseChange("Повтор новой версии EDAS") {
            metaControlObjectService.synchronize(update.deepCopy())
        }

        assertNoDatabaseChange("Устаревший EDAS") {
            receiveControlObject()
        }

        val restored = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            put("date_last_change", NEXT_VERSION.plusMinutes(1).toString())
        }

        assertNewMetaSyncEvent("Восстановление КЭ") {
            metaControlObjectService.synchronize(restored)
        }

        assertLinkedManual()

        assertThat(
            findObjectRows().single { it.id == automatic.id }.isActive
        ).isFalse()

        assertEquals(2, historyEvents().last().changedObjectsCount)

        assertEquals(previousAgent, databaseState().getValue("AI"))
    }

    /**
     * При отсутствии КЭ у объекта управления агент получает
     * PARTIAL, сохраняя связь с инициативой.
     */
    @Test
    fun `EDAS without CI makes agent partial without losing initiative`() {
        linkManual()

        val update = nextControlObject().apply {
            remove("service_desk_id")
        }

        assertNewMetaSyncEvent("Удаление КЭ из EDAS") {
            metaControlObjectService.synchronize(update)
        }

        assertThat(
            metaControlObjectStateRepository.findById(CONTROL_OBJECT_GUID)
                .orElseThrow().serviceDeskId
        ).isNull()

        assertReleasedManual()

        assertAutomaticRelation(
            InitiativeMetaAiObjectSyncStatus.PARTIAL,
            null
        )

        assertEquals(1, activeRelationCountByGuid())

        assertNoDatabaseChange("Повтор EDAS без КЭ") {
            metaControlObjectService.synchronize(update.deepCopy())
        }
    }

    /**
     * После смены GUID модуля старый объект управления
     * не используется для получения КЭ агента.
     */
    @Test
    fun `changing module GUID makes agent partial until the new EDAS snapshot arrives`() {
        linkManual()

        val newModuleGuid = UUID.randomUUID()

        val changedAgent = nextAgent().apply {
            put("module_control_object_id", newModuleGuid.toString())
        }

        assertNewMetaSyncEvent("Смена GUID модуля") {
            metaAiAgentService.synchronize(changedAgent)
        }

        val agent = metaAiAgentStateRepository
            .findById(META_AGENT_GUID)
            .orElseThrow()

        assertEquals(newModuleGuid, agent.moduleControlObjectId)

        assertEquals(
            NEXT_VERSION.toInstant(),
            agent.sourceChangedAt.toInstant()
        )

        assertThat(
            metaControlObjectStateRepository.existsById(newModuleGuid)
        ).isFalse()

        assertReleasedManual()

        val partial = assertAutomaticRelation(
            InitiativeMetaAiObjectSyncStatus.PARTIAL,
            null
        )

        assertNoDatabaseChange("Старая версия AI") {
            receiveAiAgent()
        }

        val oldModuleUpdate = nextControlObject().apply {
            put("short_name", "Изменённый исходный модуль")
        }

        assertNewMetaSyncEvent("Обновление прежнего ОУ") {
            metaControlObjectService.synchronize(oldModuleUpdate)
        }

        assertEquals(
            partial,
            assertAutomaticRelation(
                InitiativeMetaAiObjectSyncStatus.PARTIAL,
                null
            )
        )

        transactionTemplate.executeWithoutResult { transaction ->
            val newModule = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
                put("guid", newModuleGuid.toString())
                put("code", "TEST-MODULE-002")
                put("kafka_id", EDAS_KAFKA_ID + 1L)
                put("short_name", "Новый модуль")
            }

            assertNewMetaSyncEvent("Получение нового ОУ") {
                metaControlObjectService.synchronize(newModule)
                initiativeMetaAiObjectRepository.flush()
            }

            assertThat(
                metaControlObjectStateRepository.existsById(newModuleGuid)
            ).isTrue()

            assertLinkedManual()

            assertThat(
                findObjectRows().single { it.id == partial.id }.isActive
            ).isFalse()

            transaction.setRollbackOnly()
        }

        assertThat(
            metaControlObjectStateRepository.existsById(newModuleGuid)
        ).isFalse()

        assertEquals(
            partial,
            assertAutomaticRelation(
                InitiativeMetaAiObjectSyncStatus.PARTIAL,
                null
            )
        )
    }

    /**
     * При нескольких кандидатах CROSSGOAL привязка
     * создаётся только после устранения неоднозначности.
     */
    @Test
    fun `ambiguous CROSSGOAL waits until the previous key has one remaining candidate`() {
        val secondInitiativeId = createSecondInitiative()

        changeCrossgoalSource(initiativeId) {
            jdbcTemplate.update(
                """
                DELETE FROM jira_issue
                WHERE agent_id = ? AND jira_key = ?
                """.trimIndent(),
                initiativeId,
                CROSSGOAL_KEY
            )
        }

        replaceJiraKey(
            secondInitiativeId,
            SECOND_KEY,
            CROSSGOAL_KEY
        )

        assertEquals(
            CROSSGOAL_KEY,
            synchronizationService.resolveEffectiveCrossgoal(initiativeId)
        )

        assertEquals(
            CROSSGOAL_KEY,
            synchronizationService.resolveEffectiveCrossgoal(secondInitiativeId)
        )

        receiveControlObject()

        val before = databaseState()

        receiveAiAgent()

        assertEquals(
            CROSSGOAL_KEY,
            metaAiAgentStateRepository.findById(META_AGENT_GUID)
                .orElseThrow().crossgoal
        )

        assertEquals(0, activeRelationCountByGuid())

        assertEquals(before - "AI", databaseState() - "AI")

        assertThat(findObjectRows(secondInitiativeId)).isEmpty()

        assertNoDatabaseChange("Повтор при двух кандидатах") {
            receiveAiAgent()
        }

        assertNewMetaSyncEvent("Устранение неоднозначности") {
            replaceJiraKey(
                secondInitiativeId,
                CROSSGOAL_KEY,
                SECOND_KEY
            )
        }

        assertLinkedManual()

        assertThat(findObjectRows(secondInitiativeId)).isEmpty()

        val events = testMetaSyncEvents()

        replaceJiraKey(
            secondInitiativeId,
            SECOND_KEY,
            CROSSGOAL_KEY
        )

        assertLinkedManual()

        assertThat(findObjectRows(secondInitiativeId)).isEmpty()

        assertEquals(events, testMetaSyncEvents())
    }

    /**
     * Изменение Jira-ключа инициирует сопоставление
     * ранее полученного агента, сохраняя действующие связи.
     */
    @Test
    fun `PULT key change binds an orphan from snapshots and later Jira changes preserve the binding`() {
        receiveControlObject()

        val orphan = readJson(AI_AGENT_JSON).apply {
            put("crossgoal", SECOND_KEY)
        }

        metaAiAgentService.synchronize(orphan)

        assertEquals(0, activeRelationCountByGuid())

        val before = databaseState()

        assertNewMetaSyncEvent("Появление ключа агента в Jira") {
            replaceJiraKey(
                initiativeId,
                CROSSGOAL_KEY,
                SECOND_KEY
            )
        }

        assertEquals(
            SECOND_KEY,
            synchronizationService.resolveEffectiveCrossgoal(initiativeId)
        )

        val bound = assertLinkedManual(expectedCrossgoal = SECOND_KEY)

        assertEquals(1, historyEvents().last().changedObjectsCount)

        assertEquals(before.getValue("AI"), databaseState().getValue("AI"))
        assertEquals(before.getValue("EDAS"), databaseState().getValue("EDAS"))

        val events = testMetaSyncEvents()

        replaceJiraKey(
            initiativeId,
            SECOND_KEY,
            CROSSGOAL_KEY
        )

        assertEquals(
            CROSSGOAL_KEY,
            synchronizationService.resolveEffectiveCrossgoal(initiativeId)
        )

        assertEquals(
            bound,
            findObjectRows().single { it.isActive }
        )

        assertEquals(1, activeRelationCountByGuid())
        assertEquals(events, testMetaSyncEvents())

        val detached = nextAgent().apply {
            remove("crossgoal")
        }

        assertNewMetaSyncEvent("AI без CROSSGOAL") {
            metaAiAgentService.synchronize(detached)
        }

        assertReleasedManual()

        assertEquals(0, activeRelationCountByGuid())

        assertNoDatabaseChange("Устаревший AI после отвязки") {
            metaAiAgentService.synchronize(orphan)
        }
    }

    // ============================================================
    // Валидация
    // ============================================================

    /**
     * Проверяет обязательные технические поля AI.
     */
    @Test
    fun `agent requires id and date_last_change`() {
        assertRequiredFields(
            AI_AGENT_JSON,
            listOf("id", "date_last_change"),
            metaAiAgentService::synchronize
        )
    }

    /**
     * Проверяет обязательные технические поля EDAS.
     */
    @Test
    fun `EDAS requires guid and date_last_change`() {
        assertRequiredFields(
            EDAS_CONTROL_OBJECT_JSON,
            listOf("guid", "date_last_change"),
            metaControlObjectService::synchronize
        )
    }

    /**
     * Проверяет обязательные поля используемых справочников НСИ.
     */
    @Test
    fun `NSI requires directory and ck_id`() {
        assertRequiredFields(
            NSI_AGENT_STATUS_JSON,
            listOf("directory", "ck_id"),
            metaNsiService::synchronize
        )

        assertRejected(
            "directory",
            readJson(NSI_AGENT_STATUS_JSON).apply {
                put("directory", "  ")
            },
            metaNsiService::synchronize
        )
    }

    /**
     * Все отсутствующие технические атрибуты AI
     * возвращаются в одном списке fieldErrors.
     */
    @Test
    fun `AI validation returns all missing mandatory fields`() {
        val payload = readJson(AI_AGENT_JSON).apply {
            remove("id")
            remove("date_last_change")
        }

        assertNoDatabaseChange("Отсутствуют обязательные поля AI") {
            val exception = assertThrows(AiBadRequestException::class.java) {
                metaAiAgentService.synchronize(payload)
            }

            assertEquals(HttpStatus.BAD_REQUEST, exception.status)
            assertEquals(META_REQUIRED_FIELD, exception.errorCode)

            assertThat(exception.fieldErrors.orEmpty().map { it.key })
                .containsExactlyInAnyOrder("id", "date_last_change")
        }
    }

    /**
     * Все отсутствующие технические атрибуты EDAS
     * возвращаются в одном списке fieldErrors.
     */
    @Test
    fun `EDAS validation returns all missing mandatory fields`() {
        val payload = readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            remove("guid")
            remove("date_last_change")
        }

        assertNoDatabaseChange("Отсутствуют обязательные поля EDAS") {
            val exception = assertThrows(AiBadRequestException::class.java) {
                metaControlObjectService.synchronize(payload)
            }

            assertEquals(HttpStatus.BAD_REQUEST, exception.status)
            assertEquals(META_REQUIRED_FIELD, exception.errorCode)

            assertThat(exception.fieldErrors.orEmpty().map { it.key })
                .containsExactlyInAnyOrder("guid", "date_last_change")
        }
    }

    // ============================================================
    // Обработка НСИ
    // ============================================================

    /**
     * Неподдерживаемые справочники пропускаются
     * без сохранения и дополнительной валидации.
     */
    @Test
    fun `unsupported NSI directory is ignored`() {
        val directory = "unsupported_directory"

        val payload = readJson(NSI_AGENT_STATUS_JSON).apply {
            put("directory", directory)
        }

        val id = MetaNsiValueId(
            directory = directory,
            value = AGENT_STATUS_GUID.toString()
        )

        assertNoDatabaseChange("Неподдерживаемый справочник") {
            metaNsiService.synchronize(payload)
        }

        assertThat(metaNsiValueRepository.existsById(id)).isFalse()

        assertNoDatabaseChange("Неизвестный справочник без ck_id") {
            metaNsiService.synchronize(
                mapper.createObjectNode().apply {
                    put("directory", directory)
                }
            )
        }
    }

    /**
     * Удалённое значение НСИ сохраняется в БД
     * и становится неактивным.
     */
    @Test
    fun `deleted NSI item is stored as inactive`() {
        linkManual()

        metaNsiService.synchronize(
            readJson(NSI_AGENT_STATUS_JSON)
        )

        val payload = nextNsiItem().apply {
            put("cl_active", true)
            put("cl_deleted", true)
        }

        assertNewMetaSyncEvent("Удаление значения НСИ") {
            metaNsiService.synchronize(payload)
        }

        val stored = findAgentStatusNsi()

        assertEquals(false, stored.isActive)
        assertEquals(AGENT_STATUS_NAME, stored.name)

        assertEquals(
            NEXT_VERSION.toInstant(),
            stored.sourceChangedAt?.toInstant()
        )

        assertLinkedManual()

        assertNoDatabaseChange("Повтор удаления справочника") {
            metaNsiService.synchronize(payload.deepCopy())
        }
    }

    /**
     * Новая версия позволяет восстановить удалённое
     * значение справочника НСИ.
     */
    @Test
    fun `new NSI version restores previously deleted item`() {
        val deleted = readJson(NSI_AGENT_STATUS_JSON).apply {
            put("cl_deleted", true)
            put("cl_active", false)
        }

        metaNsiService.synchronize(deleted)

        assertEquals(false, findAgentStatusNsi().isActive)

        val restored = nextNsiItem().apply {
            put("cl_active", true)
            put("cl_deleted", false)
            put("cv_name", "Восстановленное значение")
        }

        metaNsiService.synchronize(restored)

        val stored = findAgentStatusNsi()

        assertEquals(true, stored.isActive)
        assertEquals("Восстановленное значение", stored.name)

        assertEquals(
            NEXT_VERSION.toInstant(),
            stored.sourceChangedAt?.toInstant()
        )

        assertNoDatabaseChange("Устаревшее удаление НСИ") {
            metaNsiService.synchronize(deleted)
        }
    }

    /**
     * Проверяет все комбинации признаков активности и удаления.
     *
     * Подтверждённое удаление имеет приоритет.
     * При отсутствии обоих признаков запись считается активной.
     */
    @Test
    fun `NSI activity follows active and deleted flags`() {
        val scenarios = listOf(
            Triple(true, true, false),
            Triple(false, true, false),
            Triple(null, true, false),
            Triple(true, false, true),
            Triple(false, false, false),
            Triple(null, false, true),
            Triple(true, null, true),
            Triple(false, null, false),
            Triple(null, null, true)
        )

        scenarios.forEachIndexed { index, (active, deleted, expected) ->
            val version = SNAPSHOT_VERSION.plusMinutes(index.toLong())

            val payload = readJson(NSI_AGENT_STATUS_JSON).apply {
                put("ct_modify", version.toString())

                if (active == null) {
                    remove("cl_active")
                } else {
                    put("cl_active", active)
                }

                if (deleted == null) {
                    remove("cl_deleted")
                } else {
                    put("cl_deleted", deleted)
                }
            }

            metaNsiService.synchronize(payload)

            val stored = findAgentStatusNsi()

            assertEquals(
                expected,
                stored.isActive,
                "cl_active=$active, cl_deleted=$deleted"
            )

            assertEquals(
                version.toInstant(),
                stored.sourceChangedAt?.toInstant()
            )
        }

        assertEquals(0L, metaSyncEventCount())
    }

    /**
     * НСИ без версии сохраняется при первом поступлении,
     * но не перезаписывает существующую запись.
     */
    @Test
    fun `NSI without version cannot overwrite existing value`() {
        val withoutVersion = readJson(NSI_AGENT_STATUS_JSON).apply {
            remove("ct_modify")
        }

        metaNsiService.synchronize(withoutVersion)

        val first = findAgentStatusNsi()

        assertThat(first.sourceChangedAt).isNull()
        assertEquals(AGENT_STATUS_NAME, first.name)

        assertNoDatabaseChange("Повтор НСИ без версии") {
            metaNsiService.synchronize(
                withoutVersion.deepCopy().apply {
                    put("cv_name", "Конфликтующее значение")
                }
            )
        }

        val versioned = readJson(NSI_AGENT_STATUS_JSON).apply {
            put("cv_name", "Актуальное значение")
        }

        metaNsiService.synchronize(versioned)

        val stored = findAgentStatusNsi()

        assertEquals("Актуальное значение", stored.name)

        assertEquals(
            SNAPSHOT_VERSION.toInstant(),
            stored.sourceChangedAt?.toInstant()
        )

        assertNoDatabaseChange("НСИ без версии после актуальной записи") {
            metaNsiService.synchronize(withoutVersion)
        }
    }

    // ============================================================
    // Атомарность синхронизации
    // ============================================================

    /**
     * Откат обработки сообщения восстанавливает прежнее
     * состояние snapshot, связей и истории.
     */
    @Test
    fun `AI transaction rollback restores snapshots relations and history`() {
        linkManual()

        val payload = nextAgent().apply {
            put("name", "Изменение с последующим откатом")
            putNull("crossgoal")
        }

        assertNoDatabaseChange("Откат обработки сообщения AI") {
            transactionTemplate.executeWithoutResult { transaction ->
                metaAiAgentService.synchronize(payload)

                initiativeMetaAiObjectRepository.flush()

                assertEquals(0, activeRelationCountByGuid())

                transaction.setRollbackOnly()
            }
        }

        assertLinkedManual()
    }

    // ============================================================
    // Первоначальная загрузка META (BE-14)
    // ============================================================

    /**
     * До завершения загрузки локальная запись
     * остаётся в статусе PENDING_SYNC.
     */
    @Test
    fun `local object remains pending before initial load completion`() {
        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            localSyncStatusResolver.resolve()
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            findObjectRows().single().syncStatus
        )

        assertEquals(0L, metaSyncEventCount())

        verify(exactly = 1) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * После завершения загрузки локальная запись
     * без агента переводится в NOT_FOUND_IN_META.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `initial load completion marks unmatched local object as not found`() {
        val before = findObjectRows().single()

        assertNewMetaSyncEvent("Завершение первоначальной загрузки") {
            initialLoadCompletionService.completeInitialLoad()
        }

        val after = findObjectRows().single()

        assertEquals(
            before.copy(
                syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
            ),
            after
        )

        assertEquals(1, historyEvents().single().changedObjectsCount)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            localSyncStatusResolver.resolve()
        )

        verify(exactly = 0) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * Повторные уведомления о завершении загрузки
     * не изменяют состояния и историю.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `repeated initial load completion is idempotent`() {
        initialLoadCompletionService.completeInitialLoad()

        assertEquals(1L, metaSyncEventCount())

        assertNoDatabaseChange("Повторное завершение загрузки") {
            repeat(3) {
                initialLoadCompletionService.completeInitialLoad()
            }
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single().syncStatus
        )

        assertEquals(1L, metaSyncEventCount())
    }

    /**
     * Завершение загрузки не затрагивает
     * уже синхронизированные записи.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `initial load completion does not affect synced relations`() {
        linkManual()

        assertNoDatabaseChange("Завершение загрузки для SYNCED") {
            initialLoadCompletionService.completeInitialLoad()
        }

        assertLinkedManual()
    }

    /**
     * Автоматическая запись PARTIAL сохраняет свой статус,
     * а свободная локальная запись получает NOT_FOUND_IN_META.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `initial load completion preserves partial agents`() {
        receiveAiAgent()

        val partialBefore = assertAutomaticRelation(
            InitiativeMetaAiObjectSyncStatus.PARTIAL,
            null
        )

        assertNewMetaSyncEvent("Завершение загрузки при PARTIAL") {
            initialLoadCompletionService.completeInitialLoad()
        }

        assertEquals(
            partialBefore,
            assertAutomaticRelation(
                InitiativeMetaAiObjectSyncStatus.PARTIAL,
                null
            )
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single { it.id == manualObjectId }.syncStatus
        )

        assertEquals(1, historyEvents().last().changedObjectsCount)
    }

    /**
     * Массовое завершение загрузки формирует одно событие
     * META_SYNC на каждую затронутую инициативу.
     *
     * Учитываются активные локальные записи MANUAL и FILE_IMPORT.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `initial load completion creates one history event per initiative`() {
        val secondInitiativeId = requireNotNull(
            transactionTemplate.execute {
                val first = aiAgentRepository
                    .findById(initiativeId)
                    .orElseThrow()

                val second = createInitiative(SECOND_KEY, SECOND_JIRA_ID)

                createLocalObject(
                    initiative = first,
                    ci = SECOND_CI_SOLUTION,
                    source = InitiativeMetaAiObjectSource.FILE_IMPORT
                )

                createLocalObject(
                    initiative = second,
                    ci = THIRD_CI_SOLUTION
                )

                createLocalObject(
                    initiative = second,
                    ci = FOURTH_CI_SOLUTION,
                    active = false
                )

                second.id
            }
        )

        val inactiveBefore = findObjectRows(secondInitiativeId)
            .single { !it.isActive }

        initialLoadCompletionService.completeInitialLoad()

        val firstRows = findObjectRows(initiativeId)
        val secondRows = findObjectRows(secondInitiativeId)

        assertThat(firstRows).hasSize(2)
        assertThat(secondRows).hasSize(2)

        firstRows.forEach {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                it.syncStatus
            )
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            secondRows.single { it.isActive }.syncStatus
        )

        assertEquals(
            inactiveBefore,
            secondRows.single { !it.isActive }
        )

        val events = testMetaSyncEvents()

        assertThat(events).hasSize(2)

        assertEquals(
            2,
            events.single { it.initiativeId == initiativeId }
                .changedObjectsCount
        )

        assertEquals(
            1,
            events.single { it.initiativeId == secondInitiativeId }
                .changedObjectsCount
        )

        assertNoDatabaseChange("Повтор массового завершения") {
            initialLoadCompletionService.completeInitialLoad()
        }
    }

    /**
     * При откате транзакции завершения загрузки
     * изменения статусов и истории не фиксируются.
     */
    @Test
    fun `initial load completion rollback does not confirm completion`() {
        assertNoDatabaseChange("Откат завершения загрузки") {
            transactionTemplate.executeWithoutResult { transaction ->
                initialLoadCompletionService.completeInitialLoad()

                initiativeMetaAiObjectRepository.flush()

                assertEquals(
                    InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                    findObjectRows().single().syncStatus
                )

                assertEquals(1L, metaSyncEventCount())

                transaction.setRollbackOnly()
            }
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            localSyncStatusResolver.resolve()
        )

        verify(exactly = 1) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * Ошибка получения состояния prm-integr не приводит
     * к преждевременному завершению загрузки.
     */
    @Test
    fun `integr failure keeps local object pending without additional retries`() {
        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } throws IllegalStateException("prm-integr unavailable")

        assertNoDatabaseChange("Ошибка взаимодействия с prm-integr") {
            transactionTemplate.executeWithoutResult {
                repeat(3) {
                    assertEquals(
                        InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                        localSyncStatusResolver.resolve()
                    )
                }
            }
        }

        verify(exactly = 1) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * В рамках одной транзакции выполняется только один
     * запрос состояния загрузки.
     */
    @Test
    fun `initial load status is requested once per transaction`() {
        repeat(2) {
            transactionTemplate.executeWithoutResult {
                repeat(5) {
                    assertEquals(
                        InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                        localSyncStatusResolver.resolve()
                    )
                }
            }
        }

        verify(exactly = 2) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * После восстановления доступности prm-integr
     * положительный ответ инициирует обработку PENDING_SYNC
     * после commit текущей транзакции.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `positive integr response recovers pending objects after commit`() {
        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } throws IllegalStateException("prm-integr unavailable")

        transactionTemplate.executeWithoutResult {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                localSyncStatusResolver.resolve()
            )
        }

        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } returns true

        transactionTemplate.executeWithoutResult {
            repeat(3) {
                assertEquals(
                    InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                    localSyncStatusResolver.resolve()
                )
            }

            assertEquals(
                InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                findObjectRows().single().syncStatus
            )

            assertEquals(0L, metaSyncEventCount())
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single().syncStatus
        )

        assertEquals(1L, metaSyncEventCount())

        repeat(3) {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                localSyncStatusResolver.resolve()
            )
        }

        verify(exactly = 2) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * При откате транзакции событие восстановления
     * первоначальной загрузки не должно обрабатываться.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `positive integr response is processed only after successful commit`() {
        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } returns true

        assertNoDatabaseChange("Откат транзакции с событием завершения") {
            transactionTemplate.executeWithoutResult { transaction ->
                assertEquals(
                    InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                    localSyncStatusResolver.resolve()
                )

                transaction.setRollbackOnly()
            }
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            findObjectRows().single().syncStatus
        )

        assertEquals(0L, metaSyncEventCount())

        transactionTemplate.executeWithoutResult {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                localSyncStatusResolver.resolve()
            )
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single().syncStatus
        )

        assertEquals(1L, metaSyncEventCount())

        verify(exactly = 2) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * Обработчик события запуска восстанавливает состояние
     * при пропущенном уведомлении от prm-integr.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `application startup restores pending objects after completed load`() {
        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } returns true

        localSyncStatusResolver.onReady()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single().syncStatus
        )

        assertEquals(1L, metaSyncEventCount())

        assertNoDatabaseChange("Повторная обработка события запуска") {
            localSyncStatusResolver.onReady()
        }

        verify(exactly = 1) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * Одновременные уведомления о завершении загрузки
     * не создают дублирующие события META_SYNC.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `concurrent initial load completion creates history only once`() {
        val executor = Executors.newFixedThreadPool(2)
        val barrier = CyclicBarrier(2)

        try {
            val tasks = List(2) {
                executor.submit {
                    barrier.await(10, TimeUnit.SECONDS)

                    initialLoadCompletionService.completeInitialLoad()
                }
            }

            tasks.forEach {
                it.get(30, TimeUnit.SECONDS)
            }
        } finally {
            executor.shutdownNow()
            executor.awaitTermination(10, TimeUnit.SECONDS)
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single().syncStatus
        )

        assertEquals(1L, metaSyncEventCount())
        assertEquals(1, historyEvents().single().changedObjectsCount)
    }

    /**
     * Агент, поступивший после завершения загрузки,
     * может обогатить запись NOT_FOUND_IN_META.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `late META agent enriches previously unmatched local object`() {
        initialLoadCompletionService.completeInitialLoad()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            findObjectRows().single().syncStatus
        )

        receiveControlObject()
        receiveAiAgent()

        assertLinkedManual()
    }

    /**
     * После завершения загрузки при отвязке агента
     * ручная запись получает NOT_FOUND_IN_META.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `detached manual object becomes not found after initial load`() {
        linkManual()

        initialLoadCompletionService.completeInitialLoad()

        assertNewMetaSyncEvent("Отвязка после завершённой загрузки") {
            metaAiAgentService.synchronize(
                nextAgent().apply {
                    putNull("crossgoal")
                }
            )
        }

        assertReleasedManual(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        )

        assertEquals(0, activeRelationCountByGuid())
    }

    // ============================================================
    // Редактирование КЭ (UC-4, BE-25, BE-26)
    // ============================================================

    /**
     * Новые локальные КЭ до завершения загрузки
     * создаются в статусе PENDING_SYNC.
     */
    @Test
    fun `new manual CI is pending before initial load completion`() {
        assertThat(
            updateCiSolutions(
                listOf(MANUAL_CI_SOLUTION, SECOND_CI_SOLUTION)
            )
        ).isTrue()

        val rows = findObjectRows().filter { it.isActive }

        assertThat(rows).hasSize(2)

        val added = rows.single {
            it.ciSolution == SECOND_CI_SOLUTION
        }

        assertEquals(InitiativeMetaAiObjectSource.MANUAL, added.source)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            added.syncStatus
        )

        assertThat(added.metaAgentGuid).isNull()
        assertEquals(SECOND_CI_SOLUTION, added.manualCiSolution)

        assertThat(actualCiSolutions())
            .containsExactlyInAnyOrder(
                MANUAL_CI_SOLUTION,
                SECOND_CI_SOLUTION
            )

        assertEquals(0L, metaSyncEventCount())
    }

    /**
     * После завершения загрузки новые локальные КЭ
     * сразу создаются в статусе NOT_FOUND_IN_META.
     */
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    fun `new manual CI is immediately not found after initial load completion`() {
        initialLoadCompletionService.completeInitialLoad()

        val eventsBefore = historyEvents()

        assertThat(
            updateCiSolutions(
                listOf(MANUAL_CI_SOLUTION, SECOND_CI_SOLUTION)
            )
        ).isTrue()

        val added = findObjectRows().single {
            it.ciSolution == SECOND_CI_SOLUTION
        }

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            added.syncStatus
        )

        assertEquals(InitiativeMetaAiObjectSource.MANUAL, added.source)
        assertThat(added.metaAgentGuid).isNull()

        assertEquals(eventsBefore, historyEvents())

        verify(exactly = 0) {
            internalMetaFeignClient.isInitialLoadComplete()
        }
    }

    /**
     * Изменение порядка и повторение КЭ не считается
     * изменением редактируемого набора.
     */
    @Test
    fun `CI order and duplicates do not change stored data`() {
        updateCiSolutions(
            listOf(MANUAL_CI_SOLUTION, SECOND_CI_SOLUTION)
        )

        assertNoDatabaseChange("Повторение и изменение порядка КЭ") {
            assertThat(
                updateCiSolutions(
                    listOf(
                        SECOND_CI_SOLUTION,
                        MANUAL_CI_SOLUTION,
                        SECOND_CI_SOLUTION,
                        MANUAL_CI_SOLUTION
                    )
                )
            ).isFalse()
        }
    }

    /**
     * Передача ciSolutions=null не изменяет сохранённый набор.
     */
    @Test
    fun `null CI solutions are ignored`() {
        assertNoDatabaseChange("Передача ciSolutions=null") {
            assertThat(updateCiSolutions(null)).isFalse()
        }
    }

    /**
     * Некорректный тип или пустое значение КЭ приводит
     * к отказу без частичного сохранения изменений.
     */
    @Test
    fun `invalid CI values are rejected without partial changes`() {
        val invalidValues = listOf<Any>(
            "CI00000002",
            123,
            true,
            listOf(123),
            listOf(null),
            listOf(""),
            listOf(" "),
            listOf("\t"),
            listOf(SECOND_CI_SOLUTION, 123),
            listOf(SECOND_CI_SOLUTION, ""),
            listOf(SECOND_CI_SOLUTION, null),
            listOf(mapOf("ci" to SECOND_CI_SOLUTION))
        )

        invalidValues.forEach { value ->
            assertNoDatabaseChange("Некорректный набор КЭ: $value") {
                val exception = assertThrows(AiBadRequestException::class.java) {
                    updateCiSolutions(value)
                }

                assertEquals(HttpStatus.BAD_REQUEST, exception.status)
            }
        }
    }

    /**
     * Пустой массив деактивирует редактируемые записи
     * без физического удаления.
     */
    @Test
    fun `empty CI list deactivates editable local objects`() {
        assertThat(updateCiSolutions(emptyList<String>())).isTrue()

        val manual = findObjectRows().single()

        assertEquals(manualObjectId, manual.id)
        assertThat(manual.isActive).isFalse()
        assertThat(actualCiSolutions()).isEmpty()

        assertNoDatabaseChange("Повторная очистка КЭ") {
            assertThat(updateCiSolutions(emptyList<String>())).isFalse()
        }
    }

    /**
     * Связанный с META КЭ защищён от удаления
     * при передаче пустого массива.
     */
    @Test
    fun `empty CI list preserves protected META relation`() {
        linkManual()

        assertNoDatabaseChange("Попытка удаления защищённого КЭ") {
            assertThat(updateCiSolutions(emptyList<String>())).isFalse()
        }

        assertLinkedManual()

        assertThat(actualCiSolutions())
            .containsExactly(MANUAL_CI_SOLUTION)
    }

    /**
     * Замена набора изменяет только свободные КЭ,
     * сохраняя действующую связь с агентом META.
     */
    @Test
    fun `CI replacement removes only editable objects`() {
        linkManual()

        val linkedBefore = assertLinkedManual()

        updateCiSolutions(
            listOf(
                MANUAL_CI_SOLUTION,
                SECOND_CI_SOLUTION,
                THIRD_CI_SOLUTION
            )
        )

        assertThat(actualCiSolutions())
            .containsExactlyInAnyOrder(
                MANUAL_CI_SOLUTION,
                SECOND_CI_SOLUTION,
                THIRD_CI_SOLUTION
            )

        updateCiSolutions(listOf(FOURTH_CI_SOLUTION))

        val rows = findObjectRows()

        assertEquals(
            linkedBefore,
            rows.single { it.id == manualObjectId }
        )

        assertThat(
            rows.single { it.ciSolution == SECOND_CI_SOLUTION }.isActive
        ).isFalse()

        assertThat(
            rows.single { it.ciSolution == THIRD_CI_SOLUTION }.isActive
        ).isFalse()

        assertThat(
            rows.single { it.ciSolution == FOURTH_CI_SOLUTION }.isActive
        ).isTrue()

        assertThat(actualCiSolutions())
            .containsExactlyInAnyOrder(
                MANUAL_CI_SOLUTION,
                FOURTH_CI_SOLUTION
            )
    }

    /**
     * Повторное ручное добавление ранее удалённого КЭ
     * восстанавливает исходную запись.
     */
    @Test
    fun `manually restored CI preserves original object id`() {
        updateCiSolutions(emptyList<String>())

        assertThat(findObjectRows().single().isActive).isFalse()

        updateCiSolutions(listOf(MANUAL_CI_SOLUTION))

        val restored = findObjectRows().single()

        assertEquals(manualObjectId, restored.id)
        assertEquals(MANUAL_CI_SOLUTION, restored.ciSolution)
        assertThat(restored.isActive).isTrue()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            restored.syncStatus
        )
    }

    /**
     * Поступление EDAS не восстанавливает запись,
     * ранее удалённую пользователем.
     */
    @Test
    fun `EDAS does not restore deleted manual CI`() {
        updateCiSolutions(emptyList<String>())

        val before = findObjectRows().single()

        receiveControlObject()

        val after = findObjectRows().single()

        assertEquals(before, after)
        assertThat(after.isActive).isFalse()
        assertThat(actualCiSolutions()).isEmpty()
    }

    /**
     * Для связанного агента возвращается актуальный КЭ
     * из состояния объекта управления EDAS.
     */
    @Test
    fun `linked CI is resolved from current EDAS snapshot`() {
        linkManual()

        transactionTemplate.executeWithoutResult { transaction ->
            val updated = jdbcTemplate.update(
                """
                UPDATE meta_control_object_state
                SET service_desk_id = ?
                WHERE guid = ?
                """.trimIndent(),
                SECOND_CI_SOLUTION,
                CONTROL_OBJECT_GUID
            )

            assertEquals(1, updated)

            assertEquals(
                MANUAL_CI_SOLUTION,
                findObjectRows().single { it.isActive }.ciSolution
            )

            assertThat(actualCiSolutions())
                .containsExactly(SECOND_CI_SOLUTION)

            transaction.setRollbackOnly()
        }
    }

    /**
     * При отсутствии актуального КЭ EDAS старое ручное
     * значение не используется как подстановка.
     */
    @Test
    fun `linked agent without EDAS CI does not expose previous manual CI`() {
        linkManual()

        transactionTemplate.executeWithoutResult { transaction ->
            val updated = jdbcTemplate.update(
                """
                UPDATE meta_control_object_state
                SET service_desk_id = NULL
                WHERE guid = ?
                """.trimIndent(),
                CONTROL_OBJECT_GUID
            )

            assertEquals(1, updated)

            assertThat(actualCiSolutions()).isEmpty()

            transaction.setRollbackOnly()
        }
    }

    // ============================================================
    // Вспомогательные методы подготовки данных
    // ============================================================

    /**
     * Создаёт исходную тестовую инициативу с локальным КЭ.
     */
    private fun prepareInitiative() {
        val initiative = createInitiative(
            CROSSGOAL_KEY,
            CROSSGOAL_JIRA_ID
        )

        initiativeId = initiative.id

        val manual = createLocalObject(
            initiative = initiative,
            ci = MANUAL_CI_SOLUTION,
            name = MANUAL_INITIATIVE_NAME
        )

        manualObjectId = manual.id
    }

    /**
     * Создаёт инициативу и соответствующую связь Jira.
     */
    private fun createInitiative(
        key: String,
        jiraId: String
    ): AIAgentEntity {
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
                agentStatus = analysisStatus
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
                jiraUrl = "$SIGMA_JIRA_URL_PREFIX$key"
            )
        )

        return initiative
    }

    /**
     * Создаёт вторую тестовую инициативу.
     */
    private fun createSecondInitiative(): Long =
        requireNotNull(
            transactionTemplate.execute {
                createInitiative(
                    SECOND_KEY,
                    SECOND_JIRA_ID
                ).id
            }
        )

    /**
     * Создаёт локальный AI-объект с указанным источником,
     * КЭ и признаком активности.
     */
    private fun createLocalObject(
        initiative: AIAgentEntity,
        ci: String,
        source: InitiativeMetaAiObjectSource = InitiativeMetaAiObjectSource.MANUAL,
        active: Boolean = true,
        name: String? = null
    ): InitiativeMetaAiObjectEntity {
        return initiativeMetaAiObjectRepository.saveAndFlush(
            InitiativeMetaAiObjectEntity(
                initiative = initiative,
                crossgoal = null,
                name = name,
                isAgent = if (name != null) false else null,
                gigausage = null,
                ciSolution = ci,
                manualCiSolution = ci,
                source = source,
                isActive = active,
                metaAgentGuid = null,
                syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
            )
        )
    }

    /**
     * Изменяет набор локальных КЭ в транзакции
     * с блокировками синхронизации META.
     */
    private fun updateCiSolutions(value: Any?): Boolean =
        requireNotNull(
            transactionTemplate.execute {
                metaSnapshotLockService.lockSynchronization()

                val initiative = requireNotNull(
                    aiAgentRepository.findByIdForUpdate(initiativeId)
                )

                ciSolutionsUpdater.updateCiSolutions(
                    initiative,
                    value,
                    TEST_USER_ID
                )
            }
        )

    /**
     * Получает актуальные уникальные КЭ инициативы
     * по алгоритму формирования карточки.
     */
    private fun actualCiSolutions(): List<String> =
        initiativeMetaAiObjectRepository
            .findActiveCiSolutionValuesByInitiativeId(initiativeId)

    /**
     * Заменяет Jira-ключ инициативы с пересчётом связей META.
     */
    private fun replaceJiraKey(
        targetId: Long,
        previousKey: String,
        currentKey: String
    ) {
        changeCrossgoalSource(targetId) {
            jdbcTemplate.update(
                """
                UPDATE jira_issue
                SET jira_key = ?
                WHERE agent_id = ? AND jira_key = ?
                """.trimIndent(),
                currentKey,
                targetId,
                previousKey
            )
        }
    }

    /**
     * Изменяет источники CROSSGOAL и выполняет
     * пересчёт связей в одной транзакции.
     */
    private fun changeCrossgoalSource(
        targetId: Long,
        change: () -> Int
    ) {
        transactionTemplate.executeWithoutResult {
            val changedRows = synchronizationService.updateCrossgoalSources(
                targetId,
                change
            )

            assertEquals(1, changedRows)
        }
    }

    // ============================================================
    // Подготовка и получение сообщений META
    // ============================================================

    /**
     * Получает исходное сообщение AI.
     */
    private fun receiveAiAgent() {
        metaAiAgentService.synchronize(readJson(AI_AGENT_JSON))
    }

    /**
     * Получает исходное сообщение EDAS.
     */
    private fun receiveControlObject() {
        metaControlObjectService.synchronize(
            readJson(EDAS_CONTROL_OBJECT_JSON)
        )
    }

    /**
     * Создаёт более новую версию сообщения AI.
     */
    private fun nextAgent(): ObjectNode =
        readJson(AI_AGENT_JSON).apply {
            put("date_last_change", NEXT_VERSION.toString())
        }

    /**
     * Создаёт более новую версию сообщения EDAS.
     */
    private fun nextControlObject(): ObjectNode =
        readJson(EDAS_CONTROL_OBJECT_JSON).apply {
            put("date_last_change", NEXT_VERSION.toString())
        }

    /**
     * Создаёт более новую версию сообщения НСИ.
     */
    private fun nextNsiItem(): ObjectNode =
        readJson(NSI_AGENT_STATUS_JSON).apply {
            put("ct_modify", NEXT_VERSION.toString())
        }

    /**
     * Создаёт сообщение второго агента с тем же КЭ EDAS.
     */
    private fun secondAgentMessage(): ObjectNode =
        readJson(AI_AGENT_JSON).apply {
            put("id", SECOND_AGENT_GUID.toString())
            put("ci", "AG-00000002")
            put("name", "Второй агент")
        }

    /**
     * Выполняет полную синхронизацию ручной записи.
     */
    private fun linkManual() {
        receiveAiAgent()
        receiveControlObject()

        assertLinkedManual()
    }

    /**
     * Возвращает сообщения используемых справочников
     * и ожидаемые значения после обработки.
     */
    private fun nsiMessages() = listOf(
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
        )
    )

    /**
     * Обрабатывает все используемые справочники НСИ
     * и проверяет формирование истории.
     */
    private fun receiveNsiItems() {
        nsiMessages().forEach { (path, expectation) ->
            assertNewMetaSyncEvent(expectation.directory) {
                metaNsiService.synchronize(readJson(path))
            }

            assertEquals(
                expectation.name,
                resolveNsiName(
                    expectation.directory,
                    expectation.value
                )
            )
        }
    }

    /**
     * Читает JSON-сообщение из тестовых ресурсов.
     */
    private fun readJson(path: String): ObjectNode =
        ClassPathResource(path).inputStream.use { inputStream ->
            val node = mapper.readTree(inputStream)

            require(node is ObjectNode) {
                "Ожидается JSON-объект: $path"
            }

            node
        }

    // ============================================================
    // Проверки состояния после синхронизации
    // ============================================================

    /**
     * Проверяет snapshot AI и состояние связей до получения EDAS.
     */
    private fun assertStateAfterAiAgent() {
        val rows = findObjectRows()

        assertThat(rows).hasSize(2)

        val agent = metaAiAgentStateRepository
            .findById(META_AGENT_GUID)
            .orElseThrow()

        assertEquals(AGENT_NUMBER, agent.ci)
        assertEquals(CROSSGOAL_KEY, agent.crossgoal)
        assertEquals(AGENT_NAME, agent.name)
        assertEquals(AGENT_DESCRIPTION, agent.description)
        assertEquals(true, agent.isAgent)
        assertEquals(GIGAUSAGE_ID, agent.gigausage)
        assertEquals(AGENT_MATURITY, agent.maturity)

        assertEquals(
            AGENT_STATUS_GUID.toString(),
            agent.status
        )

        assertEquals(
            CRITICALITY_GUID.toString(),
            agent.criticality
        )

        assertEquals(
            CONTROL_OBJECT_GUID,
            agent.moduleControlObjectId
        )

        assertEquals(true, agent.processAbsent)

        assertEquals(
            readJson(AI_AGENT_JSON).get("process"),
            agent.process
        )

        assertEquals(true, agent.g1LlmUsage)
        assertEquals(true, agent.g2ExternalSources)
        assertEquals(true, agent.g3ToolsSelect)
        assertEquals(true, agent.g4AgentCycle)
        assertEquals(true, agent.g5Reproducibility)

        assertEquals(
            SNAPSHOT_VERSION.toInstant(),
            agent.sourceChangedAt.toInstant()
        )

        assertEquals(
            readJson(AI_AGENT_JSON),
            agent.rawPayload
        )

        assertThat(agent.receivedAt).isNotNull()

        val manual = rows.single { it.id == manualObjectId }

        assertThat(manual.isActive).isTrue()

        assertEquals(
            InitiativeMetaAiObjectSource.MANUAL,
            manual.source
        )

        assertThat(manual.metaAgentGuid).isNull()

        assertEquals(
            MANUAL_CI_SOLUTION,
            manual.manualCiSolution
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            manual.syncStatus
        )

        val automatic = assertAutomaticRelation(
            InitiativeMetaAiObjectSyncStatus.PARTIAL,
            null
        )

        automaticObjectId = automatic.id

        assertEquals(AGENT_NAME, automatic.name)
        assertEquals(true, automatic.isAgent)
        assertEquals(GIGAUSAGE_ID, automatic.gigausage)

        assertEquals(2, rows.count { it.isActive })
    }

    /**
     * Проверяет snapshot EDAS и сопоставление агента
     * с исходной ручной записью.
     */
    private fun assertStateAfterControlObject() {
        assertThat(findObjectRows()).hasSize(2)

        val controlObject = metaControlObjectStateRepository
            .findById(CONTROL_OBJECT_GUID)
            .orElseThrow()

        assertEquals(EDAS_KAFKA_ID, controlObject.kafkaId)
        assertEquals(EDAS_CODE, controlObject.code)
        assertEquals(MANUAL_CI_SOLUTION, controlObject.serviceDeskId)
        assertEquals(EDAS_SHORT_NAME, controlObject.shortName)
        assertEquals(EDAS_FULL_NAME, controlObject.fullName)

        assertEquals(
            CONTROL_OBJECT_STATUS_GUID.toString(),
            controlObject.status
        )

        assertEquals(true, controlObject.aiTechnologies)

        assertEquals(
            EDAS_PILOT_DATE.toInstant(),
            controlObject.releasedInPilotOperationDate?.toInstant()
        )

        assertEquals(
            EDAS_PRODUCTION_DATE.toInstant(),
            controlObject.releasedInProductionOperationDate?.toInstant()
        )

        assertEquals(
            EDAS_RELEASE_NAME,
            controlObject.releaseNameProduction
        )

        assertEquals(
            EDAS_RELEASE_URL,
            controlObject.releaseUrlProduction
        )

        assertEquals(
            EDAS_CREATE_DATE.toInstant(),
            controlObject.dateCreate?.toInstant()
        )

        assertEquals(
            SNAPSHOT_VERSION.toInstant(),
            controlObject.dateLastChange.toInstant()
        )

        assertEquals(
            readJson(EDAS_CONTROL_OBJECT_JSON),
            controlObject.rawPayload
        )

        val linked = assertLinkedManual()

        assertEquals(AGENT_NAME, linked.name)
        assertEquals(true, linked.isAgent)
        assertEquals(GIGAUSAGE_ID, linked.gigausage)

        val partialAutomatic = findObjectRows()
            .single { it.id == automaticObjectId }

        assertThat(partialAutomatic.metaAgentGuid).isNull()
        assertThat(partialAutomatic.ciSolution).isNull()
        assertThat(partialAutomatic.isActive).isFalse()

        assertEquals(
            InitiativeMetaAiObjectSource.META_SYNC,
            partialAutomatic.source
        )
    }

    /**
     * Проверяет сохранение и доступность значений
     * всех используемых справочников НСИ.
     */
    private fun assertStateAfterNsi() {
        nsiMessages().forEach { (_, expectation) ->
            val stored = metaNsiValueRepository.findById(
                MetaNsiValueId(
                    directory = expectation.directory,
                    value = expectation.value
                )
            ).orElseThrow()

            assertEquals(expectation.value, stored.id.value)
            assertEquals(expectation.name, stored.name)
            assertEquals(true, stored.isActive)

            assertEquals(
                SNAPSHOT_VERSION.toInstant(),
                stored.sourceChangedAt?.toInstant()
            )

            assertEquals(
                expectation.name,
                resolveNsiName(
                    expectation.directory,
                    expectation.value
                )
            )
        }

        assertLinkedManual()
    }

    /**
     * Проверяет действующую связь агента META
     * с исходной локальной записью.
     */
    private fun assertLinkedManual(
        expectedCrossgoal: String = CROSSGOAL_KEY
    ): ObjectRow {
        val row = findObjectRows().single { it.isActive }

        assertEquals(manualObjectId, row.id)

        assertEquals(
            InitiativeMetaAiObjectSource.MANUAL,
            row.source
        )

        assertEquals(META_AGENT_GUID, row.metaAgentGuid)
        assertEquals(expectedCrossgoal, row.crossgoal)
        assertEquals(MANUAL_CI_SOLUTION, row.manualCiSolution)
        assertEquals(MANUAL_CI_SOLUTION, row.ciSolution)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            row.syncStatus
        )

        assertThat(row.lastSyncAt).isNotNull()

        assertEquals(1, activeRelationCountByGuid())

        return row
    }

    /**
     * Проверяет восстановление локальной записи
     * после освобождения связи с агентом META.
     */
    private fun assertReleasedManual(
        expectedStatus: InitiativeMetaAiObjectSyncStatus =
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
    ) {
        val row = findObjectRows().single {
            it.id == manualObjectId
        }

        assertThat(row.isActive).isTrue()

        assertEquals(
            InitiativeMetaAiObjectSource.MANUAL,
            row.source
        )

        assertEquals(expectedStatus, row.syncStatus)

        assertEquals(MANUAL_CI_SOLUTION, row.ciSolution)
        assertEquals(MANUAL_CI_SOLUTION, row.manualCiSolution)

        assertThat(row.metaAgentGuid).isNull()
        assertThat(row.crossgoal).isNull()
        assertThat(row.name).isNull()
        assertThat(row.isAgent).isNull()
        assertThat(row.gigausage).isNull()
        assertThat(row.lastSyncAt).isNull()
    }

    /**
     * Проверяет действующую автоматическую связь агента.
     */
    private fun assertAutomaticRelation(
        status: InitiativeMetaAiObjectSyncStatus,
        expectedCi: String?
    ): ObjectRow {
        val active = findObjectRows().filter { it.isActive }

        assertThat(active).hasSize(2)

        val automatic = active.single {
            it.metaAgentGuid == META_AGENT_GUID
        }

        assertEquals(
            InitiativeMetaAiObjectSource.META_SYNC,
            automatic.source
        )

        assertEquals(CROSSGOAL_KEY, automatic.crossgoal)
        assertEquals(status, automatic.syncStatus)
        assertEquals(expectedCi, automatic.ciSolution)

        assertEquals(1, activeRelationCountByGuid())

        return automatic
    }

    /**
     * Проверяет отсутствие тестовых snapshots
     * перед выполнением сценария.
     */
    private fun assertSnapshotsAbsent() {
        assertThat(
            metaAiAgentStateRepository.existsById(META_AGENT_GUID)
        ).isFalse()

        assertThat(
            metaAiAgentStateRepository.existsById(SECOND_AGENT_GUID)
        ).isFalse()

        assertThat(
            metaControlObjectStateRepository.existsById(CONTROL_OBJECT_GUID)
        ).isFalse()

        nsiMessages().forEach { (_, expectation) ->
            assertThat(
                metaNsiValueRepository.existsById(
                    MetaNsiValueId(
                        directory = expectation.directory,
                        value = expectation.value
                    )
                )
            ).isFalse()
        }
    }

    /**
     * Повторно проверяет итоговое состояние PostgreSQL.
     */
    private fun assertFinalDatabaseState() {
        val snapshotCount = jdbcTemplate.queryForObject(
            """
            SELECT COUNT(*)
            FROM meta_ai_agent_state
            WHERE meta_agent_guid = ?
            """.trimIndent(),
            Long::class.javaObjectType,
            META_AGENT_GUID
        )

        assertEquals(1L, snapshotCount)

        val controlObjectCount = jdbcTemplate.queryForObject(
            """
            SELECT COUNT(*)
            FROM meta_control_object_state
            WHERE guid = ?
            """.trimIndent(),
            Long::class.javaObjectType,
            CONTROL_OBJECT_GUID
        )

        assertEquals(1L, controlObjectCount)

        val nsiCount = jdbcTemplate.queryForObject(
            """
            SELECT COUNT(*)
            FROM meta_nsi_value
            WHERE (directory, value) IN ((?, ?), (?, ?), (?, ?))
            """.trimIndent(),
            Long::class.javaObjectType,
            NSI_AGENT_STATUS_DIRECTORY,
            AGENT_STATUS_GUID.toString(),
            NSI_CRITICALITY_DIRECTORY,
            CRITICALITY_GUID.toString(),
            NSI_CONTROL_OBJECT_STATUS_DIRECTORY,
            CONTROL_OBJECT_STATUS_GUID.toString()
        )

        assertEquals(3L, nsiCount)

        assertLinkedManual()

        assertThat(actualCiSolutions())
            .containsExactly(MANUAL_CI_SOLUTION)

        assertThat(historyEvents()).isNotEmpty()
    }

    // ============================================================
    // Проверки валидации и истории
    // ============================================================

    /**
     * Проверяет отсутствие и явное null обязательных полей.
     */
    private fun assertRequiredFields(
        path: String,
        fields: List<String>,
        send: (ObjectNode) -> Unit
    ) {
        fields.forEach { field ->
            val original = readJson(path)

            assertThat(original.hasNonNull(field)).isTrue()

            assertRejected(
                field,
                original.deepCopy().apply {
                    remove(field)
                },
                send
            )

            assertRejected(
                field,
                original.deepCopy().apply {
                    putNull(field)
                },
                send
            )
        }
    }

    /**
     * Проверяет структурированную ошибку валидации
     * и отсутствие изменений PostgreSQL.
     */
    private fun assertRejected(
        field: String,
        payload: ObjectNode,
        send: (ObjectNode) -> Unit
    ) {
        assertNoDatabaseChange("Ошибка валидации $field") {
            val exception = assertThrows(AiBadRequestException::class.java) {
                send(payload)
            }

            assertEquals(HttpStatus.BAD_REQUEST, exception.status)
            assertEquals(META_REQUIRED_FIELD, exception.errorCode)

            assertThat(exception.message).contains(field)

            assertThat(
                exception.fieldErrors.orEmpty().map { it.key }
            ).contains(field)

            assertThat(
                exception.fieldErrors.orEmpty()
                    .flatMap { it.messages }
            ).isNotEmpty()
        }
    }

    /**
     * Проверяет создание ровно одного нового события
     * META_SYNC для тестовой инициативы.
     */
    private fun assertNewMetaSyncEvent(
        step: String,
        action: () -> Unit
    ) {
        val existingIds = testMetaSyncEvents()
            .map { it.id }
            .toSet()

        action()

        val newEvents = testMetaSyncEvents().filter {
            it.id !in existingIds
        }

        assertThat(newEvents)
            .describedAs("$step: ожидается одно событие META_SYNC")
            .hasSize(1)

        val event = newEvents.single()

        assertEquals(initiativeId, event.initiativeId)

        assertEquals(
            InitiativeAiObjectEventType.META_SYNC.name,
            event.eventType
        )

        assertThat(event.changedObjectsCount).isGreaterThan(0)
    }

    /**
     * Проверяет историю автоматической синхронизации.
     */
    private fun assertMetaSyncHistory() {
        val events = historyEvents()

        assertThat(events).isNotEmpty()

        events.forEach {
            assertEquals(initiativeId, it.initiativeId)

            assertEquals(
                InitiativeAiObjectEventType.META_SYNC.name,
                it.eventType
            )

            assertThat(it.changedObjectsCount).isGreaterThan(0)
        }
    }

    /**
     * Проверяет полное отсутствие изменений
     * snapshots, связей, технических дат и истории.
     */
    private fun assertNoDatabaseChange(
        step: String,
        action: () -> Unit
    ) {
        val before = databaseState()

        action()

        assertEquals(
            before,
            databaseState(),
            step
        )
    }

    // ============================================================
    // Чтение состояния PostgreSQL
    // ============================================================

    /**
     * Формирует полный снимок тестовых данных PostgreSQL.
     *
     * Включает snapshots, активные и неактивные связи,
     * технические даты и историю изменений.
     */
    private fun databaseState(): Map<String, List<String>> =
        linkedMapOf(
            "AI" to querySnapshot(
                """
                SELECT to_jsonb(a)::text
                FROM meta_ai_agent_state a
                WHERE meta_agent_guid IN (?, ?)
                ORDER BY meta_agent_guid
                """.trimIndent(),
                META_AGENT_GUID,
                SECOND_AGENT_GUID
            ),
            "EDAS" to querySnapshot(
                """
                SELECT to_jsonb(e)::text
                FROM meta_control_object_state e
                WHERE guid = ?
                """.trimIndent(),
                CONTROL_OBJECT_GUID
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
                CONTROL_OBJECT_STATUS_GUID.toString()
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
                SECOND_AGENT_GUID
            ),
            "История" to querySnapshot(
                """
                SELECT to_jsonb(h)::text
                FROM initiative_ai_object_history h
                WHERE h.ai_agent_id IN (
                    SELECT id
                    FROM ai_agent
                    WHERE agent_id IN (?, ?, ?)
                )
                ORDER BY h.id
                """.trimIndent(),
                CROSSGOAL_KEY,
                SECOND_KEY,
                UNKNOWN_KEY
            )
        )

    /**
     * Выполняет SQL-запрос и возвращает каждую запись
     * в виде JSON-строки.
     */
    private fun querySnapshot(
        sql: String,
        vararg parameters: Any
    ): List<String> =
        jdbcTemplate.query(
            sql,
            RowMapper<String> { resultSet, _ ->
                requireNotNull(resultSet.getString(1))
            },
            *parameters
        )

    /**
     * Возвращает все AI-объекты инициативы,
     * включая деактивированные записи.
     */
    private fun findObjectRows(
        targetId: Long = initiativeId
    ): List<ObjectRow> =
        jdbcTemplate.query(
            """
            SELECT id,
                   source,
                   sync_status,
                   meta_agent_guid,
                   crossgoal,
                   manual_ci_solution,
                   ci_solution,
                   name,
                   is_agent,
                   gigausage,
                   is_active,
                   last_sync_at
            FROM initiative_meta_ai_object
            WHERE initiative_id = ?
            ORDER BY id
            """.trimIndent(),
            RowMapper { resultSet, _ ->
                ObjectRow(
                    id = resultSet.getLong("id"),
                    source = InitiativeMetaAiObjectSource.valueOf(
                        resultSet.getString("source")
                    ),
                    syncStatus = InitiativeMetaAiObjectSyncStatus.valueOf(
                        resultSet.getString("sync_status")
                    ),
                    metaAgentGuid = resultSet
                        .getString("meta_agent_guid")
                        ?.let(UUID::fromString),
                    crossgoal = resultSet.getString("crossgoal"),
                    manualCiSolution = resultSet.getString("manual_ci_solution"),
                    ciSolution = resultSet.getString("ci_solution"),
                    name = resultSet.getString("name"),
                    isAgent = resultSet.getObject("is_agent") as Boolean?,
                    gigausage = resultSet.getString("gigausage"),
                    isActive = resultSet.getBoolean("is_active"),
                    lastSyncAt = resultSet.getObject(
                        "last_sync_at",
                        OffsetDateTime::class.java
                    )
                )
            },
            targetId
        )

    /**
     * Возвращает количество действующих связей
     * указанного агента META.
     */
    private fun activeRelationCountByGuid(
        guid: UUID = META_AGENT_GUID
    ): Int =
        requireNotNull(
            jdbcTemplate.queryForObject(
                """
                SELECT COUNT(*)
                FROM initiative_meta_ai_object
                WHERE meta_agent_guid = ?
                  AND is_active = TRUE
                """.trimIndent(),
                Long::class.javaObjectType,
                guid
            )
        ).toInt()

    /**
     * Возвращает количество инициатив с указанным ключом.
     */
    private fun initiativeCountByKey(key: String): Long =
        requireNotNull(
            jdbcTemplate.queryForObject(
                """
                SELECT COUNT(*)
                FROM ai_agent
                WHERE agent_id = ?
                """.trimIndent(),
                Long::class.javaObjectType,
                key
            )
        )

    /**
     * Возвращает количество событий META_SYNC
     * основной тестовой инициативы.
     */
    private fun metaSyncEventCount(): Long =
        requireNotNull(
            jdbcTemplate.queryForObject(
                """
                SELECT COUNT(*)
                FROM initiative_ai_object_history
                WHERE ai_agent_id = ?
                  AND event_type = ?
                """.trimIndent(),
                Long::class.javaObjectType,
                initiativeId,
                InitiativeAiObjectEventType.META_SYNC.name
            )
        )

    /**
     * Возвращает события автоматической синхронизации
     * всех тестовых инициатив.
     */
    private fun testMetaSyncEvents(): List<HistoryEventRow> =
        jdbcTemplate.query(
            """
            SELECT id,
                   ai_agent_id,
                   event_type,
                   changed_objects_count,
                   created_at
            FROM initiative_ai_object_history
            WHERE event_type = ?
              AND ai_agent_id IN (
                  SELECT id
                  FROM ai_agent
                  WHERE agent_id IN (?, ?, ?)
              )
            ORDER BY id
            """.trimIndent(),
            RowMapper { resultSet, _ ->
                HistoryEventRow(
                    id = resultSet.getLong("id"),
                    initiativeId = resultSet.getLong("ai_agent_id"),
                    eventType = resultSet.getString("event_type"),
                    changedObjectsCount = resultSet.getInt("changed_objects_count"),
                    createdAt = resultSet.getTimestamp("created_at")
                        ?.toLocalDateTime()
                )
            },
            InitiativeAiObjectEventType.META_SYNC.name,
            CROSSGOAL_KEY,
            SECOND_KEY,
            UNKNOWN_KEY
        )

    /**
     * Возвращает историю основной тестовой инициативы.
     */
    private fun historyEvents(): List<HistoryEventRow> =
        testMetaSyncEvents().filter {
            it.initiativeId == initiativeId
        }

    /**
     * Возвращает сохранённое значение справочника
     * статусов AI-агента.
     */
    private fun findAgentStatusNsi() =
        metaNsiValueRepository.findById(
            MetaNsiValueId(
                directory = NSI_AGENT_STATUS_DIRECTORY,
                value = AGENT_STATUS_GUID.toString()
            )
        ).orElseThrow()

    /**
     * Возвращает отображаемое название активного значения НСИ.
     */
    private fun resolveNsiName(
        directory: String,
        value: String
    ): String? =
        jdbcTemplate.queryForObject(
            """
            SELECT name
            FROM meta_nsi_value
            WHERE directory = ?
              AND value = ?
              AND is_active = TRUE
            """.trimIndent(),
            String::class.java,
            directory,
            value
        )

    /**
     * Удаляет тестовые данные с помощью существующего SQL-скрипта.
     */
    private fun cleanupTestData() {
        executeSqlScript(CLEAR_META_DATA_SQL)
    }

    // ============================================================
    // Внутренние модели тестовых данных
    // ============================================================

    /**
     * Ожидаемые данные значения справочника НСИ.
     */
    private data class NsiExpectation(
        val directory: String,
        val value: String,
        val name: String
    )

    /**
     * Сохранённое состояние связи инициативы с AI-объектом.
     */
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
        val lastSyncAt: OffsetDateTime?
    )

    /**
     * Сохранённое событие истории автоматической синхронизации.
     */
    private data class HistoryEventRow(
        val id: Long,
        val initiativeId: Long,
        val eventType: String,
        val changedObjectsCount: Int,
        val createdAt: LocalDateTime?
    )

    companion object {

        private const val CLEAR_META_DATA_SQL =
            "integration/sql/clearMetaIntegrationData.sql"

        private const val JSON_PATH = "integration/json/meta"

        private const val AI_AGENT_JSON =
            "$JSON_PATH/ai-agent.json"

        private const val EDAS_CONTROL_OBJECT_JSON =
            "$JSON_PATH/edas-control-object.json"

        private const val NSI_AGENT_STATUS_JSON =
            "$JSON_PATH/nsi-ai-agent-status.json"

        private const val NSI_CRITICALITY_JSON =
            "$JSON_PATH/nsi-criticality.json"

        private const val NSI_CONTROL_OBJECT_STATUS_JSON =
            "$JSON_PATH/nsi-control-object-status.json"

        private const val CROSSGOAL_KEY = "CROSSGOAL-12345"
        private const val SECOND_KEY = "CROSSGOAL-9234567"
        private const val UNKNOWN_KEY = "CROSSGOAL-9234568"

        private const val CROSSGOAL_JIRA_ID = "12345"
        private const val SECOND_JIRA_ID = "9234567"

        private const val CROSSGOAL_PROJECT = "crossgoal"
        private const val JIRA_INITIATIVE_TYPE = "initiative"

        private const val SIGMA_JIRA_URL_PREFIX =
            "https://atlassianstack.sigma.sbrf.ru/jirasilver/browse/"

        private const val MANUAL_CI_SOLUTION = "CI00000001"
        private const val SECOND_CI_SOLUTION = "CI00000002"
        private const val THIRD_CI_SOLUTION = "CI00000003"
        private const val FOURTH_CI_SOLUTION = "CI00000004"

        private const val MANUAL_INITIATIVE_NAME =
            "Инициатива ручного ведения"

        private const val AGENT_NUMBER = "AG-00000001"
        private const val AGENT_NAME = "Тестовый ИИ-агент META"

        private const val AGENT_DESCRIPTION =
            "Проверка автоматической синхронизации"

        private const val GIGAUSAGE_ID = "GIGAUSAGE-001"
        private const val AGENT_MATURITY = 500

        private const val EDAS_KAFKA_ID = 1001L
        private const val EDAS_CODE = "TEST-MODULE-001"

        private const val EDAS_SHORT_NAME =
            "Тестовый модуль EDAS"

        private const val EDAS_FULL_NAME =
            "Тестовый объект управления EDAS"

        private const val EDAS_RELEASE_NAME = "release-1"
        private const val EDAS_RELEASE_URL = "https://example.org/release-1"

        private const val ANALYSIS_STATUS_CODE = "analysis"

        private const val NSI_AGENT_STATUS_DIRECTORY = "ai_agent_status"
        private const val NSI_CRITICALITY_DIRECTORY = "as_criticality_type"
        private const val NSI_CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"

        private const val AGENT_STATUS_NAME = "Проектирование"
        private const val CRITICALITY_NAME = "Mission Critical"

        private const val CONTROL_OBJECT_STATUS_NAME =
            "Промышленная эксплуатация"

        private const val TEST_USER_ID = 1001L

        private val CONTROL_OBJECT_GUID =
            UUID.fromString("550e8400-e29b-41d4-a716-446655440000")

        private val META_AGENT_GUID =
            UUID.fromString("550e8400-e29b-41d4-a716-446655440001")

        private val AGENT_STATUS_GUID =
            UUID.fromString("550e8400-e29b-41d4-a716-446655440002")

        private val CRITICALITY_GUID =
            UUID.fromString("550e8400-e29b-41d4-a716-446655440003")

        private val CONTROL_OBJECT_STATUS_GUID =
            UUID.fromString("550e8400-e29b-41d4-a716-446655440004")

        private val SECOND_AGENT_GUID =
            UUID.fromString("550e8400-e29b-41d4-a716-446655440005")

        private val SNAPSHOT_VERSION: OffsetDateTime =
            OffsetDateTime.of(
                2026, 12, 4,
                9, 0, 0, 0,
                ZoneOffset.UTC
            )

        private val NEXT_VERSION: OffsetDateTime =
            SNAPSHOT_VERSION.plusMinutes(1)

        private val EDAS_PILOT_DATE: OffsetDateTime =
            OffsetDateTime.of(
                2026, 10, 1,
                10, 0, 0, 0,
                ZoneOffset.UTC
            )

        private val EDAS_PRODUCTION_DATE: OffsetDateTime =
            OffsetDateTime.of(
                2026, 11, 1,
                10, 0, 0, 0,
                ZoneOffset.UTC
            )

        private val EDAS_CREATE_DATE: OffsetDateTime =
            OffsetDateTime.of(
                2026, 9, 1,
                10, 0, 0, 0,
                ZoneOffset.UTC
            )

        /**
         * Создаёт тестовый Feign-клиент до запуска
         * Spring-контекста и обработки ApplicationReadyEvent.
         */
        @JvmStatic
        fun createInternalMetaFeignClient(): InternalMetaFeignClient =
            mockk<InternalMetaFeignClient> {
                every {
                    isInitialLoadComplete()
                } returns false
            }
    }
}

```
