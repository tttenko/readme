```java

package ru.sber.prm.service.meta

import io.mockk.every
import io.mockk.impl.annotations.MockK
import io.mockk.junit5.MockKExtension
import io.mockk.verify
import io.mockk.verifyOrder
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.api.extension.ExtendWith
import ru.sber.prm.dto.meta.MetaAiAgentDto
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import tools.jackson.module.kotlin.jacksonObjectMapper
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.Optional
import java.util.UUID

/**
 * Проверяет обработку входящих сообщений AI-агентов META.
 *
 * Покрывает валидацию обязательных атрибутов, контроль версий,
 * исключение запрещённых полей, сохранение снимков,
 * синхронизацию связей и формирование истории изменений.
 */
@ExtendWith(MockKExtension::class)
internal class MetaAiAgentServiceTest {

    @MockK
    private lateinit var metaPayloadMapper: MetaPayloadMapper

    @MockK
    private lateinit var metaAiAgentStateRepository: MetaAiAgentStateRepository

    @MockK
    private lateinit var metaSnapshotLockService: MetaSnapshotLockService

    @MockK
    private lateinit var metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService

    @MockK
    private lateinit var metaAiObjectsHistoryService: MetaAiObjectsHistoryService

    @MockK
    private lateinit var messageProvider: MessageProvider

    private lateinit var service: MetaAiAgentService

    private val payload: ObjectNode = jacksonObjectMapper()
        .createObjectNode()
        .put("id", AGENT_GUID.toString())
        .put("crossgoal", CROSSGOAL)
        .put("name", "Ассистент")

    @BeforeEach
    fun setUp() {
        service = MetaAiAgentService(
            metaPayloadMapper = metaPayloadMapper,
            metaAiAgentStateRepository = metaAiAgentStateRepository,
            metaSnapshotLockService = metaSnapshotLockService,
            metaAiObjectSynchronizationService = metaAiObjectSynchronizationService,
            metaAiObjectsHistoryService = metaAiObjectsHistoryService,
            messageProvider = messageProvider
        )

        every { messageProvider[META_REQUIRED_FIELD] } returns REQUIRED_FIELD_MESSAGE

        every { metaSnapshotLockService.lockSynchronization() } returns Unit
        every { metaSnapshotLockService.lock(any(), any()) } returns Unit

        every { metaPayloadMapper.mapAiAgent(any()) } returns agentDto()

        every { metaPayloadMapper.toAiAgentState(any(), any(), any(), any()) } answers {
            val dto = firstArg<MetaAiAgentDto>()

            MetaAiAgentStateEntity(
                metaAgentGuid = requireNotNull(dto.id),
                sourceChangedAt = thirdArg<OffsetDateTime>(),
                receivedAt = arg<OffsetDateTime>(3),
                rawPayload = secondArg<ObjectNode>(),
                crossgoal = dto.crossgoal,
                moduleControlObjectId = dto.moduleControlObjectId,
                name = dto.name,
                description = dto.description,
                isAgent = dto.isAgent,
                gigausage = dto.gigausage
            )
        }

        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } returns Optional.empty()

        every {
            metaAiAgentStateRepository.saveAndFlush(any())
        } returnsArgument 0

        every {
            metaAiObjectSynchronizationService.capturePreviousState(any(), any(), any())
        } answers {
            PreviousMetaAgentState(
                agentGuid = firstArg(),
                relationId = null,
                initiativeId = null,
                relationCrossgoal = null,
                agentCrossgoal = secondArg(),
                moduleGuid = thirdArg()
            )
        }

        every {
            metaAiObjectSynchronizationService.affectedByAi(any(), any())
        } returns AFFECTED_INITIATIVES

        every {
            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                AGENT_GUID,
                any(),
                MetaRecalculationReason.AGENT_SNAPSHOT
            )
        } returns AFFECTED_INITIATIVES

        every {
            metaAiObjectsHistoryService.captureVisibleState(any())
        } returns emptyMap()

        every {
            metaAiObjectsHistoryService.writeMetaSyncEvents(any(), any())
        } returns 0
    }

    /** Проверяет сохранение первого сообщения AI-агента. */
    @Test
    fun `saves new agent snapshot when previous version is absent`() {
        service.synchronize(payload)

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(
                match {
                    it.metaAgentGuid == AGENT_GUID &&
                        it.sourceChangedAt == INCOMING_VERSION
                }
            )
        }

        verify(exactly = 1) {
            metaAiObjectSynchronizationService.capturePreviousState(
                AGENT_GUID,
                null,
                null
            )
        }

        verifySynchronization()
    }

    /** Проверяет принятие новой версии существующего агента. */
    @Test
    fun `updates snapshot when newer version arrives`() {
        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } returns Optional.of(state(STORED_VERSION))

        service.synchronize(payload)

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(
                match { it.sourceChangedAt == INCOMING_VERSION }
            )
        }

        verifySynchronization()
    }

    /** Проверяет игнорирование устаревшей версии. */
    @Test
    fun `ignores stale version without saving and synchronization`() {
        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } returns Optional.of(
            state(INCOMING_VERSION.plusSeconds(1))
        )

        service.synchronize(payload)

        verifyNoChanges()
    }

    /** Проверяет идемпотентность повторного сообщения. */
    @Test
    fun `ignores repeated version with same content`() {
        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } returns Optional.of(
            state(INCOMING_VERSION, payload.deepCopy())
        )

        service.synchronize(payload)

        verifyNoChanges()
    }

    /** Сообщение с той же версией и другим содержимым не заменяет снимок. */
    @Test
    fun `ignores same version with different content`() {
        val storedPayload = payload.deepCopy()
            .put("name", "Предыдущее наименование")

        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } returns Optional.of(
            state(INCOMING_VERSION, storedPayload)
        )

        service.synchronize(payload)

        verifyNoChanges()
    }

    /** Проверяет исключение запрещённых атрибутов К2. */
    @Test
    fun `passes sanitized payload copy without forbidden fields to mapper`() {
        val original = payload.deepCopy()
            .put("block_owner", "owner")
            .put("execution_aef", "aef")

        service.synchronize(original)

        verify(exactly = 1) {
            metaPayloadMapper.mapAiAgent(
                match<ObjectNode> {
                    it == payload &&
                        it !== original &&
                        !it.has("block_owner") &&
                        !it.has("execution_aef")
                }
            )
        }

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(
                match {
                    !it.rawPayload.has("block_owner") &&
                        !it.rawPayload.has("execution_aef")
                }
            )
        }

        assertThat(original.has("block_owner")).isTrue()
        assertThat(original.has("execution_aef")).isTrue()
    }

    /** Проверяет порядок получения блокировок. */
    @Test
    fun `acquires synchronization and object lock before reading state`() {
        service.synchronize(payload)

        verifyOrder {
            metaSnapshotLockService.lockSynchronization()

            metaSnapshotLockService.lock(
                namespace = NAMESPACE,
                objectKey = AGENT_GUID.toString()
            )

            metaAiAgentStateRepository.findById(AGENT_GUID)
        }
    }

    /** Предыдущая связь фиксируется до сохранения нового снимка. */
    @Test
    fun `captures previous state before saving snapshot`() {
        val existing = state(STORED_VERSION)

        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } returns Optional.of(existing)

        service.synchronize(payload)

        verifyOrder {
            metaAiAgentStateRepository.findById(AGENT_GUID)

            metaAiObjectSynchronizationService.capturePreviousState(
                AGENT_GUID,
                CROSSGOAL,
                CONTROL_GUID
            )

            metaAiAgentStateRepository.saveAndFlush(any())
        }
    }

    /** История учитывает предыдущую и текущую инициативы агента. */
    @Test
    fun `includes previous initiative in affected initiatives`() {
        val previous = PreviousMetaAgentState(
            agentGuid = AGENT_GUID,
            relationId = 100L,
            initiativeId = 30L,
            relationCrossgoal = "CROSSGOAL-OLD",
            agentCrossgoal = "CROSSGOAL-OLD",
            moduleGuid = CONTROL_GUID
        )

        every {
            metaAiObjectSynchronizationService.capturePreviousState(any(), any(), any())
        } returns previous

        service.synchronize(payload)

        val expected = AFFECTED_INITIATIVES + 30L

        verify(exactly = 1) {
            metaAiObjectsHistoryService.captureVisibleState(expected)
        }

        verify(exactly = 1) {
            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                AGENT_GUID,
                previous,
                MetaRecalculationReason.AGENT_SNAPSHOT
            )
        }

        verify(exactly = 1) {
            metaAiObjectsHistoryService.writeMetaSyncEvents(any(), expected)
        }
    }

    /** Проверяет порядок формирования истории и синхронизации. */
    @Test
    fun `determines affected initiatives before saving snapshot`() {
        service.synchronize(payload)

        verifyOrder {
            metaAiObjectSynchronizationService.capturePreviousState(
                AGENT_GUID,
                null,
                null
            )

            metaAiObjectSynchronizationService.affectedByAi(
                AGENT_GUID,
                CROSSGOAL
            )

            metaAiObjectsHistoryService.captureVisibleState(AFFECTED_INITIATIVES)

            metaAiAgentStateRepository.saveAndFlush(any())

            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                AGENT_GUID,
                any(),
                MetaRecalculationReason.AGENT_SNAPSHOT
            )

            metaAiObjectsHistoryService.writeMetaSyncEvents(
                any(),
                AFFECTED_INITIATIVES
            )
        }
    }

    /** Проверяет передачу версии и времени получения сообщения в маппер. */
    @Test
    fun `passes version and received time to state mapper`() {
        val startedAt = OffsetDateTime.now(ZoneOffset.UTC)

        service.synchronize(payload)

        val finishedAt = OffsetDateTime.now(ZoneOffset.UTC)

        verify(exactly = 1) {
            metaPayloadMapper.toAiAgentState(
                dto = match { it.id == AGENT_GUID },
                payload = match { it == payload },
                sourceChangedAt = INCOMING_VERSION,
                receivedAt = match {
                    it.offset == ZoneOffset.UTC &&
                        !it.isBefore(startedAt) &&
                        !it.isAfter(finishedAt)
                }
            )
        }
    }

    /** Проверяет нормализацию версии к UTC и точности PostgreSQL. */
    @Test
    fun `normalizes incoming version`() {
        val incoming = INCOMING_VERSION
            .withOffsetSameInstant(ZoneOffset.ofHours(3))
            .plusNanos(123)

        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(dateLastChange = incoming)

        service.synchronize(payload)

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(
                match { it.sourceChangedAt == INCOMING_VERSION }
            )
        }
    }

    /** Проверяет валидацию обязательного идентификатора. */
    @Test
    fun `rejects message without required id`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(id = null)

        val exception = assertThrows<AiBadRequestException> {
            service.synchronize(payload)
        }

        assertThat(exception.errorCode).isEqualTo(META_REQUIRED_FIELD)
        assertThat(exception.fieldErrors.orEmpty().map { it.key })
            .containsExactly("id")

        verify(exactly = 0) {
            metaSnapshotLockService.lockSynchronization()
        }

        verifyNoChanges()
    }

    /** Проверяет валидацию обязательной версии сообщения. */
    @Test
    fun `rejects message without required date last change`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(dateLastChange = null)

        val exception = assertThrows<AiBadRequestException> {
            service.synchronize(payload)
        }

        assertThat(exception.errorCode).isEqualTo(META_REQUIRED_FIELD)
        assertThat(exception.fieldErrors.orEmpty().map { it.key })
            .containsExactly("date_last_change")

        verify(exactly = 0) {
            metaSnapshotLockService.lockSynchronization()
        }

        verifyNoChanges()
    }

    /** Проверяет формирование ошибок сразу по всем обязательным полям. */
    @Test
    fun `rejects message with multiple missing required fields`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(
            id = null,
            dateLastChange = null
        )

        val exception = assertThrows<AiBadRequestException> {
            service.synchronize(payload)
        }

        assertThat(exception.errorCode).isEqualTo(META_REQUIRED_FIELD)

        assertThat(exception.fieldErrors.orEmpty().map { it.key })
            .containsExactlyInAnyOrder("id", "date_last_change")

        verifyNoChanges()
    }

    /** Необязательные бизнес-атрибуты могут отсутствовать. */
    @Test
    fun `allows absent nullable agent attributes`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(
            crossgoal = null,
            name = null,
            description = null,
            isAgent = null,
            gigausage = null,
            moduleControlObjectId = null
        )

        service.synchronize(payload)

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(
                match {
                    it.crossgoal == null &&
                        it.name == null &&
                        it.moduleControlObjectId == null
                }
            )
        }

        verifySynchronization()
    }

    /** Отсутствие CROSSGOAL не препятствует сохранению снимка. */
    @Test
    fun `handles missing CROSSGOAL when determining affected initiatives`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(crossgoal = null)

        service.synchronize(payload)

        verify(exactly = 1) {
            metaAiObjectSynchronizationService.affectedByAi(
                AGENT_GUID,
                null
            )
        }

        verifySynchronization()
    }

    /** Отсутствие GUID объекта управления не препятствует сохранению. */
    @Test
    fun `handles missing module control object id`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } returns agentDto(moduleControlObjectId = null)

        service.synchronize(payload)

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(
                match { it.moduleControlObjectId == null }
            )
        }
    }

    /** Ошибка десериализации передаётся вызывающей стороне. */
    @Test
    fun `propagates mapper exception without saving`() {
        every {
            metaPayloadMapper.mapAiAgent(any())
        } throws IllegalStateException("Mapping error")

        assertThrows<IllegalStateException> {
            service.synchronize(payload)
        }

        verify(exactly = 0) {
            metaSnapshotLockService.lockSynchronization()
        }

        verifyNoChanges()
    }

    /** Ошибка блокировки не должна приводить к сохранению снимка. */
    @Test
    fun `propagates lock exception without saving`() {
        every {
            metaSnapshotLockService.lockSynchronization()
        } throws IllegalStateException("Lock error")

        assertThrows<IllegalStateException> {
            service.synchronize(payload)
        }

        verifyNoChanges()
    }

    /** Ошибка чтения снимка не должна приводить к дальнейшей обработке. */
    @Test
    fun `propagates repository exception when reading state`() {
        every {
            metaAiAgentStateRepository.findById(AGENT_GUID)
        } throws IllegalStateException("Database error")

        assertThrows<IllegalStateException> {
            service.synchronize(payload)
        }

        verifyNoChanges()
    }

    /** Ошибка сохранения не должна приводить к синхронизации связей. */
    @Test
    fun `does not synchronize when saving snapshot fails`() {
        every {
            metaAiAgentStateRepository.saveAndFlush(any())
        } throws IllegalStateException("Saving error")

        assertThrows<IllegalStateException> {
            service.synchronize(payload)
        }

        verify(exactly = 0) {
            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                any(),
                any(),
                any()
            )
        }

        verify(exactly = 0) {
            metaAiObjectsHistoryService.writeMetaSyncEvents(any(), any())
        }
    }

    /** Ошибка синхронизации не должна приводить к созданию истории. */
    @Test
    fun `propagates synchronization exception after saving`() {
        every {
            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                AGENT_GUID,
                any(),
                MetaRecalculationReason.AGENT_SNAPSHOT
            )
        } throws IllegalStateException("Synchronization error")

        assertThrows<IllegalStateException> {
            service.synchronize(payload)
        }

        verify(exactly = 1) {
            metaAiAgentStateRepository.saveAndFlush(any())
        }

        verify(exactly = 0) {
            metaAiObjectsHistoryService.writeMetaSyncEvents(any(), any())
        }
    }

    /** Проверяет запуск синхронизации после принятия снимка. */
    private fun verifySynchronization() {
        verify(exactly = 1) {
            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                AGENT_GUID,
                any(),
                MetaRecalculationReason.AGENT_SNAPSHOT
            )
        }
    }

    /** Проверяет отсутствие операций изменения состояния. */
    private fun verifyNoChanges() {
        verify(exactly = 0) {
            metaAiAgentStateRepository.saveAndFlush(any())
        }

        verify(exactly = 0) {
            metaAiObjectSynchronizationService.capturePreviousState(any(), any(), any())
        }

        verify(exactly = 0) {
            metaAiObjectSynchronizationService.synchronizeByMetaAgentId(
                any(),
                any(),
                any()
            )
        }

        verify(exactly = 0) {
            metaAiObjectsHistoryService.captureVisibleState(any())
        }

        verify(exactly = 0) {
            metaAiObjectsHistoryService.writeMetaSyncEvents(any(), any())
        }
    }

    /** Формирует входящий DTO агента META. */
    private fun agentDto(
        id: UUID? = AGENT_GUID,
        dateLastChange: OffsetDateTime? = INCOMING_VERSION,
        crossgoal: String? = CROSSGOAL,
        name: String? = "Ассистент",
        description: String? = "Описание",
        isAgent: Boolean? = true,
        gigausage: String? = "GIGAUSAGE-1",
        moduleControlObjectId: UUID? = CONTROL_GUID
    ): MetaAiAgentDto = MetaAiAgentDto(
        id = id,
        crossgoal = crossgoal,
        name = name,
        description = description,
        isAgent = isAgent,
        gigausage = gigausage,
        moduleControlObjectId = moduleControlObjectId,
        dateLastChange = dateLastChange
    )

    /** Формирует ранее сохранённое состояние агента. */
    private fun state(
        sourceChangedAt: OffsetDateTime,
        rawPayload: ObjectNode = payload
    ): MetaAiAgentStateEntity = MetaAiAgentStateEntity(
        metaAgentGuid = AGENT_GUID,
        sourceChangedAt = sourceChangedAt,
        receivedAt = RECEIVED_AT,
        rawPayload = rawPayload,
        crossgoal = CROSSGOAL,
        moduleControlObjectId = CONTROL_GUID
    )

    private companion object {

        const val NAMESPACE = "meta_ai_agent_state"
        const val CROSSGOAL = "CROSSGOAL-1"
        const val REQUIRED_FIELD_MESSAGE = "Обязательное поле {1} объекта {0}"

        val AGENT_GUID: UUID =
            UUID.fromString("11111111-1111-1111-1111-111111111111")

        val CONTROL_GUID: UUID =
            UUID.fromString("22222222-2222-2222-2222-222222222222")

        val RECEIVED_AT: OffsetDateTime =
            OffsetDateTime.parse("2026-12-17T07:30:00Z")

        val INCOMING_VERSION: OffsetDateTime =
            OffsetDateTime.parse("2026-12-16T10:15:30.123Z")

        val STORED_VERSION: OffsetDateTime =
            OffsetDateTime.parse("2026-12-15T10:15:30.123Z")

        val AFFECTED_INITIATIVES = setOf(10L, 20L)
    }
}








package ru.sber.prm.service.meta

import io.mockk.every
import io.mockk.mockk
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.synchronization.MetaAiObjectRelationService
import ru.sber.prm.service.meta.synchronization.MetaInitiativeLookupService
import ru.sber.prm.service.meta.synchronization.MetaLocalObjectReconciliationService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import tools.jackson.module.kotlin.jacksonObjectMapper
import java.time.OffsetDateTime
import java.util.Optional
import java.util.UUID

/**
 * Проверяет синхронизацию связей инициатив с агентами META.
 *
 * Покрывает сопоставление локальных КЭ, неоднозначные соответствия,
 * изменение CROSSGOAL, обновление EDAS, перенос агента,
 * освобождение ручных связей и статусы синхронизации.
 */
internal class MetaAiObjectSynchronizationServiceTest {

    private val metaAiAgentStateRepository =
        mockk<MetaAiAgentStateRepository>()

    private val metaControlObjectStateRepository =
        mockk<MetaControlObjectStateRepository>()

    private val initiativeMetaAiObjectRepository =
        mockk<InitiativeMetaAiObjectRepository>(relaxUnitFun = true)

    private val aiAgentRepository =
        mockk<AIAgentRepository>()

    private val metaSnapshotLockService =
        mockk<MetaSnapshotLockService>(relaxUnitFun = true)

    private val initiativeLookup =
        mockk<MetaInitiativeLookupService>()

    private val affectedInitiatives =
        mockk<MetaAffectedInitiativesService>()

    private val metaAiObjectsHistoryService =
        mockk<MetaAiObjectsHistoryService>()

    private val localSyncStatusResolver =
        mockk<MetaLocalSyncStatusResolver>()

    private val relations = mutableListOf<InitiativeMetaAiObjectEntity>()
    private val agentSnapshots = mutableMapOf<UUID, MetaAiAgentStateEntity>()

    private val objectMapper = jacksonObjectMapper()

    private val initiative = AIAgentEntity().apply {
        id = INITIATIVE_ID
        disabled = false
    }

    private val targetInitiative = AIAgentEntity().apply {
        id = TARGET_INITIATIVE_ID
        disabled = false
    }

    private val moduleGuid = UUID.randomUUID()

    private var initiativeCrossgoal = INITIAL_CROSSGOAL

    private var serviceDeskId: String? = INITIAL_CI

    private var nextRelationId = 1L

    private val relationService = MetaAiObjectRelationService(
        initiativeMetaAiObjectRepository = initiativeMetaAiObjectRepository,
        metaControlObjectStateRepository = metaControlObjectStateRepository,
        localSyncStatusResolver = localSyncStatusResolver
    )

    private val reconciliationService = MetaLocalObjectReconciliationService(
        initiativeMetaAiObjectRepository = initiativeMetaAiObjectRepository,
        metaAiAgentStateRepository = metaAiAgentStateRepository,
        aiAgentRepository = aiAgentRepository,
        relationService = relationService
    )

    private val service = MetaAiObjectSynchronizationService(
        metaAiAgentStateRepository = metaAiAgentStateRepository,
        initiativeMetaAiObjectRepository = initiativeMetaAiObjectRepository,
        aiAgentRepository = aiAgentRepository,
        metaSnapshotLockService = metaSnapshotLockService,
        initiativeLookup = initiativeLookup,
        affectedInitiatives = affectedInitiatives,
        relationService = relationService,
        reconciliationService = reconciliationService,
        metaAiObjectsHistoryService = metaAiObjectsHistoryService
    )

    @BeforeEach
    fun setUp() {
        relations.clear()
        agentSnapshots.clear()

        nextRelationId = 1L
        initiativeCrossgoal = INITIAL_CROSSGOAL
        serviceDeskId = INITIAL_CI

        initiative.disabled = false
        targetInitiative.disabled = false

        every {
            localSyncStatusResolver.resolve()
        } returns InitiativeMetaAiObjectSyncStatus.PENDING_SYNC

        mockAgentRepository()
        mockControlObjectRepository()
        mockRelationRepository()
        mockInitiativeLookup()
    }

    /** При единственном соответствии агент связывается с ручной строкой КЭ. */
    @Test
    fun `binds single agent to matching manual CI`() {
        val localObject = createManualObject()

        val agentGuid = acceptAgentSnapshot()

        assertEquals(1, findActiveRelations().size)

        assertEquals(agentGuid, localObject.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, localObject.crossgoal)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)

        assertEquals(
            InitiativeMetaAiObjectSource.MANUAL,
            localObject.source
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            localObject.syncStatus
        )

        assertNotNull(localObject.lastSyncAt)
    }

    /**
     * При появлении второго агента ручная строка освобождается.
     * После устранения неоднозначности связь восстанавливается.
     */
    @Test
    fun `second agent preserves both GUIDs and releases manual row then rebinds`() {
        val localObject = createManualObject()

        val firstAgentGuid = acceptAgentSnapshot()

        assertEquals(firstAgentGuid, localObject.metaAgentGuid)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)
        assertEquals(1, findActiveRelations().size)

        val secondAgentGuid = acceptAgentSnapshot()

        val activeRelations = findActiveRelations()

        assertEquals(3, activeRelations.size)

        assertEquals(
            setOf(firstAgentGuid, secondAgentGuid),
            activeRelations.mapNotNull { it.metaAgentGuid }.toSet()
        )

        assertReleasedLocalObject(localObject)

        val automaticRelations = activeRelations.filter {
            it.source == InitiativeMetaAiObjectSource.META_SYNC
        }

        assertEquals(2, automaticRelations.size)

        assertTrue(
            automaticRelations.all {
                it.ciSolution == INITIAL_CI &&
                    it.syncStatus == InitiativeMetaAiObjectSyncStatus.SYNCED
            }
        )

        acceptAgentSnapshot(
            guid = secondAgentGuid,
            crossgoal = null
        )

        assertEquals(1, findActiveRelations().size)
        assertEquals(firstAgentGuid, localObject.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, localObject.crossgoal)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)

        assertEquals(
            InitiativeMetaAiObjectSource.MANUAL,
            localObject.source
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            localObject.syncStatus
        )

        assertNotNull(localObject.lastSyncAt)

        assertFalse(
            findActiveRelations().any {
                it.metaAgentGuid == secondAgentGuid
            }
        )
    }

    /** Изменение ключа Jira не должно разрывать действующую связь. */
    @Test
    fun `Jira key changes do not detach bound agent`() {
        val agentGuid = acceptAgentSnapshot()

        val originalRelation = findActiveRelations().single()

        assertEquals(agentGuid, originalRelation.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, originalRelation.crossgoal)

        initiativeCrossgoal = UPDATED_CROSSGOAL

        service.synchronizeByInitiative(
            initiativeId = INITIATIVE_ID,
            crossgoals = setOf(INITIAL_CROSSGOAL, UPDATED_CROSSGOAL)
        )

        val relationAfterJiraUpdate = findActiveRelations().single()

        assertSame(originalRelation, relationAfterJiraUpdate)
        assertTrue(relationAfterJiraUpdate.isActive)
        assertEquals(agentGuid, relationAfterJiraUpdate.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, relationAfterJiraUpdate.crossgoal)

        service.synchronizeByControlObjectGuid(moduleGuid)

        val relationAfterEdasUpdate = findActiveRelations().single()

        assertSame(originalRelation, relationAfterEdasUpdate)
        assertTrue(relationAfterEdasUpdate.isActive)

        assertEquals(
            agentGuid,
            relationAfterEdasUpdate.metaAgentGuid
        )

        assertEquals(
            INITIAL_CROSSGOAL,
            relationAfterEdasUpdate.crossgoal
        )

        assertEquals(
            INITIAL_CI,
            relationAfterEdasUpdate.ciSolution
        )

        assertEquals(
            INITIATIVE_ID,
            relationAfterEdasUpdate.initiative?.id
        )

        assertEquals(
            InitiativeMetaAiObjectSource.META_SYNC,
            relationAfterEdasUpdate.source
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            relationAfterEdasUpdate.syncStatus
        )
    }

    /** Изменение КЭ в EDAS сохраняет исходную ручную строку. */
    @Test
    fun `changing EDAS CI keeps original manual CI and preserves agent separately`() {
        val localObject = createManualObject()

        val agentGuid = acceptAgentSnapshot()

        assertEquals(1, findActiveRelations().size)
        assertEquals(agentGuid, localObject.metaAgentGuid)

        serviceDeskId = UPDATED_CI

        service.synchronizeByControlObjectGuid(moduleGuid)

        val activeRelations = findActiveRelations()

        assertEquals(2, activeRelations.size)

        assertReleasedLocalObject(localObject)

        val automaticRelation = activeRelations.single {
            it.metaAgentGuid == agentGuid
        }

        assertTrue(automaticRelation.isActive)
        assertEquals(UPDATED_CI, automaticRelation.ciSolution)
        assertNull(automaticRelation.manualCiSolution)
        assertEquals(INITIAL_CROSSGOAL, automaticRelation.crossgoal)
        assertEquals(INITIATIVE_ID, automaticRelation.initiative?.id)

        assertEquals(
            InitiativeMetaAiObjectSource.META_SYNC,
            automaticRelation.source
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            automaticRelation.syncStatus
        )

        assertNotNull(automaticRelation.lastSyncAt)
    }

    /** После первоначальной загрузки освобождённая строка не возвращается в ожидание. */
    @Test
    fun `released manual row becomes NOT FOUND IN META after initial load`() {
        val localObject = createManualObject()

        acceptAgentSnapshot()

        every {
            localSyncStatusResolver.resolve()
        } returns InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META

        serviceDeskId = UPDATED_CI

        service.synchronizeByControlObjectGuid(moduleGuid)

        assertReleasedLocalObject(
            localObject,
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        )

        assertEquals(2, findActiveRelations().size)
    }

    /** При отсутствии КЭ связь создаётся со статусом PARTIAL. */
    @Test
    fun `creates partial relation when EDAS CI is absent`() {
        serviceDeskId = null

        val agentGuid = acceptAgentSnapshot()

        val relation = findActiveRelations().single()

        assertEquals(agentGuid, relation.metaAgentGuid)
        assertNull(relation.ciSolution)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PARTIAL,
            relation.syncStatus
        )

        assertEquals(
            InitiativeMetaAiObjectSource.META_SYNC,
            relation.source
        )
    }

    /** При поступлении КЭ частичная связь становится синхронизированной. */
    @Test
    fun `updates partial relation to synced after EDAS message`() {
        serviceDeskId = null

        val agentGuid = acceptAgentSnapshot()

        val relation = findActiveRelations().single()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PARTIAL,
            relation.syncStatus
        )

        serviceDeskId = INITIAL_CI

        service.synchronizeByControlObjectGuid(moduleGuid)

        val updated = findActiveRelations().single()

        assertSame(relation, updated)
        assertEquals(agentGuid, updated.metaAgentGuid)
        assertEquals(INITIAL_CI, updated.ciSolution)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            updated.syncStatus
        )
    }

    /** Новый снимок AI без CROSSGOAL освобождает ручную связь. */
    @Test
    fun `removing CROSSGOAL from agent releases manual relation`() {
        val localObject = createManualObject()

        val agentGuid = acceptAgentSnapshot()

        assertEquals(agentGuid, localObject.metaAgentGuid)

        acceptAgentSnapshot(
            guid = agentGuid,
            crossgoal = null
        )

        assertEquals(1, findActiveRelations().size)

        assertReleasedLocalObject(localObject)
    }

    /** Новый снимок AI без CROSSGOAL деактивирует автоматическую строку. */
    @Test
    fun `removing CROSSGOAL deactivates automatic relation`() {
        val agentGuid = acceptAgentSnapshot()

        val relation = findActiveRelations().single()

        acceptAgentSnapshot(
            guid = agentGuid,
            crossgoal = null
        )

        assertTrue(findActiveRelations().isEmpty())
        assertFalse(relation.isActive)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            relation.syncStatus
        )
    }

    /** Изменение CROSSGOAL в новом снимке AI переносит агента между инициативами. */
    @Test
    fun `new agent CROSSGOAL moves relation to another initiative`() {
        val agentGuid = acceptAgentSnapshot()

        val previousRelation = findActiveRelations().single()

        acceptAgentSnapshot(
            guid = agentGuid,
            crossgoal = TARGET_CROSSGOAL
        )

        assertTrue(findActiveRelations().isEmpty())
        assertFalse(previousRelation.isActive)

        val targetRelation = findActiveRelations(TARGET_INITIATIVE_ID).single()

        assertEquals(agentGuid, targetRelation.metaAgentGuid)
        assertEquals(TARGET_CROSSGOAL, targetRelation.crossgoal)
        assertEquals(TARGET_INITIATIVE_ID, targetRelation.initiative?.id)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.SYNCED,
            targetRelation.syncStatus
        )
    }

    /** При отсутствии подходящей инициативы автоматическая связь не создаётся. */
    @Test
    fun `does not create relation when initiative is not found`() {
        acceptAgentSnapshot(crossgoal = "CROSSGOAL-999")

        assertTrue(relations.isEmpty())
    }

    /** Для отключённой инициативы новая связь не создаётся. */
    @Test
    fun `does not create relation for disabled initiative`() {
        initiative.disabled = true

        acceptAgentSnapshot()

        assertTrue(relations.isEmpty())
    }

    /** Повторный пересчёт без изменения данных не создаёт дубликаты связей. */
    @Test
    fun `repeated synchronization does not create duplicated relations`() {
        val agentGuid = acceptAgentSnapshot()

        val original = findActiveRelations().single()
        val lastSyncAt = original.lastSyncAt

        acceptAgentSnapshot(guid = agentGuid)

        service.synchronizeByControlObjectGuid(moduleGuid)

        service.synchronizeByInitiative(
            INITIATIVE_ID,
            setOf(INITIAL_CROSSGOAL)
        )

        assertEquals(1, findActiveRelations().size)

        val updated = findActiveRelations().single()

        assertSame(original, updated)
        assertEquals(lastSyncAt, updated.lastSyncAt)
        assertEquals(agentGuid, updated.metaAgentGuid)
    }

    /** Проверяет, что EDAS может инициировать пересчёт локальных строк без агентов. */
    @Test
    fun `includes affected initiatives even when EDAS has no agents`() {
        createManualObject()

        val affected = service.synchronizeByControlObjectGuid(
            moduleGuid,
            setOf(INITIATIVE_ID)
        )

        assertEquals(setOf(INITIATIVE_ID), affected)
        assertEquals(1, findActiveRelations().size)
        assertNull(findActiveRelations().single().metaAgentGuid)
    }

    /** Настраивает получение сохранённых снимков AI. */
    private fun mockAgentRepository() {
        every {
            metaAiAgentStateRepository.findById(any())
        } answers {
            Optional.ofNullable(agentSnapshots[firstArg<UUID>()])
        }

        every {
            metaAiAgentStateRepository.findAllByModuleControlObjectId(any())
        } answers {
            val guid = firstArg<UUID>()

            agentSnapshots.values.filter {
                it.moduleControlObjectId == guid
            }
        }
    }

    /** Настраивает получение объекта управления EDAS. */
    private fun mockControlObjectRepository() {
        val controlObject = mockk<MetaControlObjectStateEntity>()

        every {
            controlObject.serviceDeskId
        } answers {
            serviceDeskId
        }

        every {
            metaControlObjectStateRepository.findById(moduleGuid)
        } returns Optional.of(controlObject)
    }

    /** Имитирует работу репозитория связей инициатив. */
    private fun mockRelationRepository() {
        every {
            initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(any())
        } answers {
            val guid = firstArg<UUID>()

            relations.filter {
                it.metaAgentGuid == guid
            }
        }

        every {
            initiativeMetaAiObjectRepository.findActiveByInitiativeId(any())
        } answers {
            findActiveRelations(firstArg<Long>())
        }

        every {
            initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(any())
        } answers {
            findActiveRelations(firstArg<Long>())
                .mapNotNull { it.metaAgentGuid }
                .distinct()
        }

        every {
            initiativeMetaAiObjectRepository.save(any<InitiativeMetaAiObjectEntity>())
        } answers {
            val relation = firstArg<InitiativeMetaAiObjectEntity>()

            if (relations.none { it === relation }) {
                relation.id = nextRelationId++
                relations.add(relation)
            }

            relation
        }

        every {
            aiAgentRepository.findByIdForUpdate(any())
        } answers {
            when (firstArg<Long>()) {
                INITIATIVE_ID -> initiative
                TARGET_INITIATIVE_ID -> targetInitiative
                else -> null
            }
        }
    }

    /** Настраивает поиск инициатив и снимков агентов по CROSSGOAL. */
    private fun mockInitiativeLookup() {
        every {
            initiativeLookup.findInitiativeId(any())
        } answers {
            when (firstArg<String?>()) {
                initiativeCrossgoal -> INITIATIVE_ID
                TARGET_CROSSGOAL -> TARGET_INITIATIVE_ID
                else -> null
            }
        }

        every {
            initiativeLookup.findInitiativeId(null)
        } returns null

        every {
            initiativeLookup.resolveEffectiveCrossgoal(any())
        } answers {
            when (firstArg<Long>()) {
                INITIATIVE_ID -> initiativeCrossgoal
                TARGET_INITIATIVE_ID -> TARGET_CROSSGOAL
                else -> null
            }
        }

        every {
            initiativeLookup.findAgentsByKeys(any())
        } answers {
            val crossgoals = firstArg<Set<String>>()

            agentSnapshots.values
                .filter { it.crossgoal in crossgoals }
                .map { it.metaAgentGuid }
                .distinct()
                .sorted()
        }
    }

    /**
     * Имитирует принятие нового снимка AI.
     *
     * Предыдущее состояние фиксируется до замены снимка,
     * после чего запускается синхронизация связей.
     */
    private fun acceptAgentSnapshot(
        guid: UUID = UUID.randomUUID(),
        crossgoal: String? = INITIAL_CROSSGOAL,
        controlObjectGuid: UUID? = moduleGuid
    ): UUID {
        val existing = agentSnapshots[guid]

        val previous = service.capturePreviousState(
            guid = guid,
            crossgoal = existing?.crossgoal,
            moduleGuid = existing?.moduleControlObjectId
        )

        agentSnapshots[guid] = MetaAiAgentStateEntity(
            metaAgentGuid = guid,
            sourceChangedAt = OffsetDateTime.now(),
            receivedAt = OffsetDateTime.now(),
            rawPayload = objectMapper.createObjectNode(),
            crossgoal = crossgoal,
            moduleControlObjectId = controlObjectGuid,
            name = "agent-$guid",
            isAgent = true,
            gigausage = "GIGA"
        )

        service.synchronizeByMetaAgentId(
            metaAgentGuid = guid,
            previous = previous,
            reason = MetaRecalculationReason.AGENT_SNAPSHOT
        )

        return guid
    }

    /** Создаёт самостоятельную локальную строку КЭ. */
    private fun createManualObject(): InitiativeMetaAiObjectEntity {
        val relation = InitiativeMetaAiObjectEntity(
            initiative = initiative,
            crossgoal = null,
            ciSolution = INITIAL_CI,
            manualCiSolution = INITIAL_CI,
            source = InitiativeMetaAiObjectSource.MANUAL,
            isActive = true,
            syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        ).apply {
            id = nextRelationId++
        }

        relations.add(relation)

        return relation
    }

    /** Возвращает действующие связи инициативы. */
    private fun findActiveRelations(
        initiativeId: Long = INITIATIVE_ID
    ): List<InitiativeMetaAiObjectEntity> =
        relations.filter {
            it.isActive && it.initiative?.id == initiativeId
        }

    /** Проверяет восстановление исходного состояния ручной строки. */
    private fun assertReleasedLocalObject(
        relation: InitiativeMetaAiObjectEntity,
        expectedStatus: InitiativeMetaAiObjectSyncStatus =
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
    ) {
        assertTrue(relation.isActive)

        assertNull(relation.metaAgentGuid)
        assertNull(relation.crossgoal)
        assertNull(relation.name)
        assertNull(relation.isAgent)
        assertNull(relation.gigausage)
        assertNull(relation.metaLink)
        assertNull(relation.lastSyncAt)

        assertEquals(INITIAL_CI, relation.ciSolution)
        assertEquals(INITIAL_CI, relation.manualCiSolution)

        assertEquals(
            InitiativeMetaAiObjectSource.MANUAL,
            relation.source
        )

        assertEquals(
            expectedStatus,
            relation.syncStatus
        )
    }

    private companion object {

        const val INITIATIVE_ID = 42L
        const val TARGET_INITIATIVE_ID = 43L

        const val INITIAL_CROSSGOAL = "CROSSGOAL-1"
        const val UPDATED_CROSSGOAL = "CROSSGOAL-2"
        const val TARGET_CROSSGOAL = "CROSSGOAL-3"

        const val INITIAL_CI = "CI100"
        const val UPDATED_CI = "CI200"
    }
}









package ru.sber.prm.service.meta

import io.mockk.every
import io.mockk.impl.annotations.MockK
import io.mockk.junit5.MockKExtension
import io.mockk.just
import io.mockk.mockk
import io.mockk.runs
import io.mockk.slot
import io.mockk.verify
import io.mockk.verifyOrder
import org.junit.jupiter.api.AfterEach
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.api.extension.ExtendWith
import org.springframework.transaction.support.TransactionSynchronization
import org.springframework.transaction.support.TransactionSynchronizationManager
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository.InitialLoadChange
import java.time.LocalDateTime

/**
 * Проверяет завершение первоначальной загрузки META.
 *
 * Покрывает массовое изменение статусов локальных объектов,
 * формирование истории, повторное выполнение операции
 * и подтверждение завершения только после фиксации транзакции.
 */
@ExtendWith(MockKExtension::class)
internal class MetaInitialLoadCompletionServiceTest {

    @MockK
    private lateinit var lockService: MetaSnapshotLockService

    @MockK
    private lateinit var localSyncStatusResolver: MetaLocalSyncStatusResolver

    @MockK
    private lateinit var initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository

    @MockK
    private lateinit var aiAgentRepository: AIAgentRepository

    @MockK
    private lateinit var historyRepository: InitiativeAiObjectHistoryRepository

    private lateinit var service: MetaInitialLoadCompletionService

    @BeforeEach
    fun setUp() {
        service = MetaInitialLoadCompletionService(
            lockService,
            localSyncStatusResolver,
            initiativeMetaAiObjectRepository,
            aiAgentRepository,
            historyRepository
        )

        every {
            lockService.lockSynchronization()
        } just runs

        every {
            localSyncStatusResolver.confirmCompletion()
        } just runs

        TransactionSynchronizationManager.setActualTransactionActive(true)
        TransactionSynchronizationManager.initSynchronization()
    }

    @AfterEach
    fun tearDown() {
        if (TransactionSynchronizationManager.isSynchronizationActive()) {
            TransactionSynchronizationManager.clearSynchronization()
        }

        TransactionSynchronizationManager.setActualTransactionActive(false)
    }

    /** Формирует по одному событию META_SYNC на каждую изменённую инициативу. */
    @Test
    fun `completeInitialLoad updates pending records and writes one event per initiative`() {
        val changes = listOf(
            change(INITIATIVE_ID_1, 2),
            change(INITIATIVE_ID_2, 1)
        )

        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returns changes

        givenInitiative(INITIATIVE_ID_1)
        givenInitiative(INITIATIVE_ID_2)

        val saved = slot<Iterable<InitiativeAiObjectHistoryEntity>>()

        every {
            historyRepository.saveAll(capture(saved))
        } answers {
            saved.captured.toList()
        }

        service.completeInitialLoad()

        verifyOrder {
            lockService.lockSynchronization()
            initiativeMetaAiObjectRepository.completePendingSync(any())
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        }

        val events = saved.captured.toList()

        assertEquals(2, events.size)

        val eventsByInitiative = events.associateBy {
            it.initiative?.id
        }

        assertEquals(
            2,
            eventsByInitiative.getValue(INITIATIVE_ID_1).changedObjectsCount
        )

        assertEquals(
            1,
            eventsByInitiative.getValue(INITIATIVE_ID_2).changedObjectsCount
        )

        events.forEach { event ->
            assertEquals(
                InitiativeAiObjectEventType.META_SYNC,
                event.eventType
            )

            assertNotNull(event.createdAt)
            assertNull(event.fileUploadId)
            assertNull(event.createdBy)
            assertNull(event.createdByName)
        }

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }
    }

    /** При отсутствии изменённых строк история не создаётся. */
    @Test
    fun `completeInitialLoad does not write events when no pending records exist`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returns emptyList()

        service.completeInitialLoad()

        verify(exactly = 1) {
            lockService.lockSynchronization()
        }

        verify(exactly = 1) {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        }

        verify(exactly = 0) {
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        }

        verify(exactly = 0) {
            aiAgentRepository.getReferenceById(any())
        }

        assertEquals(
            1,
            TransactionSynchronizationManager.getSynchronizations().size
        )
    }

    /** Проверяет идемпотентность повторного уведомления от prm-integr. */
    @Test
    fun `repeated completion does not duplicate history`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returnsMany listOf(
            listOf(change(INITIATIVE_ID_1, 2)),
            emptyList()
        )

        givenInitiative(INITIATIVE_ID_1)

        every {
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        } answers {
            firstArg<Iterable<InitiativeAiObjectHistoryEntity>>().toList()
        }

        service.completeInitialLoad()

        commitTransaction()
        beginTransaction()

        service.completeInitialLoad()

        commitTransaction()

        verify(exactly = 2) {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        }

        verify(exactly = 1) {
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        }

        verify(exactly = 2) {
            localSyncStatusResolver.confirmCompletion()
        }
    }

    /** Подтверждение завершения выполняется только после commit. */
    @Test
    fun `completeInitialLoad confirms completion after transaction commit`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returns emptyList()

        service.completeInitialLoad()

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }

        assertEquals(
            1,
            TransactionSynchronizationManager.getSynchronizations().size
        )

        commitTransaction()

        verify(exactly = 1) {
            localSyncStatusResolver.confirmCompletion()
        }
    }

    /** При rollback положительный результат не подтверждается. */
    @Test
    fun `completeInitialLoad does not confirm completion on rollback`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returns emptyList()

        service.completeInitialLoad()

        val synchronizations =
            TransactionSynchronizationManager.getSynchronizations()

        assertEquals(1, synchronizations.size)

        synchronizations.forEach {
            it.afterCompletion(
                TransactionSynchronization.STATUS_ROLLED_BACK
            )
        }

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }
    }

    /** История и обновлённые строки используют одно время операции. */
    @Test
    fun `completeInitialLoad passes same time to repository and history`() {
        val updatedAt = slot<LocalDateTime>()

        every {
            initiativeMetaAiObjectRepository.completePendingSync(
                capture(updatedAt)
            )
        } returns listOf(change(INITIATIVE_ID_1, 1))

        givenInitiative(INITIATIVE_ID_1)

        val saved = slot<Iterable<InitiativeAiObjectHistoryEntity>>()

        every {
            historyRepository.saveAll(capture(saved))
        } answers {
            saved.captured.toList()
        }

        val startedAt = LocalDateTime.now()

        service.completeInitialLoad()

        val finishedAt = LocalDateTime.now()

        assertEquals(
            updatedAt.captured,
            saved.captured.single().createdAt
        )

        assertFalse(updatedAt.captured.isBefore(startedAt))
        assertFalse(updatedAt.captured.isAfter(finishedAt))
    }

    /** Ошибка блокировки препятствует дальнейшей обработке. */
    @Test
    fun `does not update records when lock acquisition fails`() {
        every {
            lockService.lockSynchronization()
        } throws IllegalStateException("Lock error")

        assertThrows<IllegalStateException> {
            service.completeInitialLoad()
        }

        verify(exactly = 0) {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        }

        verify(exactly = 0) {
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        }

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }

        assertTrue(
            TransactionSynchronizationManager.getSynchronizations().isEmpty()
        )
    }

    /** Ошибка обновления статусов не должна приводить к созданию истории. */
    @Test
    fun `does not write history when updating records fails`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } throws IllegalStateException("Database error")

        assertThrows<IllegalStateException> {
            service.completeInitialLoad()
        }

        verify(exactly = 0) {
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        }

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }

        assertTrue(
            TransactionSynchronizationManager.getSynchronizations().isEmpty()
        )
    }

    /** Ошибка сохранения истории не должна подтверждать завершение загрузки. */
    @Test
    fun `does not register completion when saving history fails`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returns listOf(change(INITIATIVE_ID_1, 1))

        givenInitiative(INITIATIVE_ID_1)

        every {
            historyRepository.saveAll(any<Iterable<InitiativeAiObjectHistoryEntity>>())
        } throws IllegalStateException("History saving error")

        assertThrows<IllegalStateException> {
            service.completeInitialLoad()
        }

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }

        assertTrue(
            TransactionSynchronizationManager.getSynchronizations().isEmpty()
        )
    }

    /** Проверяет повторную обработку ожидающих строк через событие восстановления. */
    @Test
    fun `recoverPending completes pending synchronization`() {
        every {
            initiativeMetaAiObjectRepository.completePendingSync(any())
        } returns emptyList()

        service.recoverPending()

        verifyOrder {
            lockService.lockSynchronization()
            initiativeMetaAiObjectRepository.completePendingSync(any())
        }

        verify(exactly = 0) {
            localSyncStatusResolver.confirmCompletion()
        }

        commitTransaction()

        verify(exactly = 1) {
            localSyncStatusResolver.confirmCompletion()
        }
    }

    /** Формирует результат массового обновления записей. */
    private fun change(
        initiativeId: Long,
        changedCount: Int
    ): InitialLoadChange {
        val projection = mockk<InitialLoadChange>()

        every {
            projection.initiativeId
        } returns initiativeId

        every {
            projection.changedCount
        } returns changedCount

        return projection
    }

    /** Настраивает ссылку на инициативу для события истории. */
    private fun givenInitiative(id: Long) {
        every {
            aiAgentRepository.getReferenceById(id)
        } returns AIAgentEntity().apply {
            this.id = id
        }
    }

    /** Имитирует начало новой транзакции. */
    private fun beginTransaction() {
        TransactionSynchronizationManager.setActualTransactionActive(true)
        TransactionSynchronizationManager.initSynchronization()
    }

    /** Имитирует выполнение обработчиков после успешного commit. */
    private fun commitTransaction() {
        val synchronizations =
            TransactionSynchronizationManager.getSynchronizations()

        TransactionSynchronizationManager.clearSynchronization()

        synchronizations.forEach {
            it.afterCommit()
        }

        synchronizations.forEach {
            it.afterCompletion(
                TransactionSynchronization.STATUS_COMMITTED
            )
        }

        TransactionSynchronizationManager.setActualTransactionActive(false)
    }

    private companion object {

        const val INITIATIVE_ID_1 = 10L
        const val INITIATIVE_ID_2 = 20L
    }
}








package ru.sber.prm.service.meta

import io.mockk.every
import io.mockk.impl.annotations.MockK
import io.mockk.junit5.MockKExtension
import io.mockk.just
import io.mockk.runs
import io.mockk.verify
import org.junit.jupiter.api.AfterEach
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.extension.ExtendWith
import org.springframework.context.ApplicationEventPublisher
import org.springframework.transaction.support.TransactionSynchronizationManager
import ru.sber.prm.client.feign.InternalMetaFeignClient
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus

/**
 * Проверяет определение статуса локальных AI-объектов
 * на основании состояния первоначальной загрузки META.
 *
 * Покрывает взаимодействие с prm-integr, обработку недоступности
 * внешнего сервиса, публикацию событий, восстановление после
 * перезапуска и кэширование результата в рамках транзакции.
 */
@ExtendWith(MockKExtension::class)
internal class MetaLocalSyncStatusResolverTest {

    @MockK
    private lateinit var integr: InternalMetaFeignClient

    @MockK
    private lateinit var publisher: ApplicationEventPublisher

    private lateinit var resolver: MetaLocalSyncStatusResolver

    @BeforeEach
    fun setUp() {
        resolver = MetaLocalSyncStatusResolver(
            integr,
            publisher
        )

        every {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        } just runs
    }

    @AfterEach
    fun tearDown() {
        if (TransactionSynchronizationManager.isSynchronizationActive()) {
            TransactionSynchronizationManager.clearSynchronization()
        }

        TransactionSynchronizationManager.setActualTransactionActive(false)
    }

    /** До завершения загрузки используется статус PENDING_SYNC. */
    @Test
    fun `resolve returns pending when initial load is not complete`() {
        every {
            integr.isInitialLoadComplete()
        } returns false

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            resolver.resolve()
        )

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Положительный ответ prm-integr инициирует завершение ожидающих строк. */
    @Test
    fun `resolve publishes event when integr reports completion`() {
        every {
            integr.isInitialLoadComplete()
        } returns true

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** После подтверждения завершения повторные Feign-вызовы не выполняются. */
    @Test
    fun `resolve caches confirmed completion`() {
        every {
            integr.isInitialLoadComplete()
        } returns true

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        // Имитирует подтверждение после commit обработчика события.
        resolver.confirmCompletion()

        repeat(3) {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                resolver.resolve()
            )
        }

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Недоступность prm-integr не приводит к ошибке определения статуса. */
    @Test
    fun `resolve returns pending when integr is unavailable`() {
        every {
            integr.isInitialLoadComplete()
        } throws IllegalStateException("Integr unavailable")

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            resolver.resolve()
        )

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Отрицательный ответ не кэшируется между независимыми вызовами. */
    @Test
    fun `resolve checks integr again after negative response`() {
        every {
            integr.isInitialLoadComplete()
        } returnsMany listOf(false, true)

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            resolver.resolve()
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        verify(exactly = 2) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** После восстановления prm-integr состояние может быть подтверждено. */
    @Test
    fun `resolve checks integr again after temporary failure`() {
        every {
            integr.isInitialLoadComplete()
        } throws IllegalStateException("Integr unavailable") andThen true

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            resolver.resolve()
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        verify(exactly = 2) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Подтверждённое завершение сохраняется при последующей недоступности integr. */
    @Test
    fun `resolve keeps confirmed completion when integr becomes unavailable`() {
        resolver.confirmCompletion()

        every {
            integr.isInitialLoadComplete()
        } throws IllegalStateException("Integr unavailable")

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        verify(exactly = 0) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Уведомление о завершении позволяет не выполнять дополнительный GET. */
    @Test
    fun `confirmCompletion switches status without calling integr`() {
        resolver.confirmCompletion()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        verify(exactly = 0) {
            integr.isInitialLoadComplete()
        }
    }

    /** После перезапуска состояние повторно запрашивается у prm-integr. */
    @Test
    fun `new resolver checks initial load status after restart`() {
        resolver.confirmCompletion()

        every {
            integr.isInitialLoadComplete()
        } returns true

        val restartedResolver = MetaLocalSyncStatusResolver(
            integr,
            publisher
        )

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            restartedResolver.resolve()
        )

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** В одной транзакции отрицательное состояние запрашивается только один раз. */
    @Test
    fun `resolve caches negative result within transaction`() {
        beginTransaction()

        every {
            integr.isInitialLoadComplete()
        } returns false

        repeat(3) {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                resolver.resolve()
            )
        }

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** В одной транзакции положительное состояние запрашивается только один раз. */
    @Test
    fun `resolve caches positive result within transaction`() {
        beginTransaction()

        every {
            integr.isInitialLoadComplete()
        } returns true

        repeat(3) {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
                resolver.resolve()
            )
        }

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Ошибка Feign не должна инициировать повторные вызовы в той же транзакции. */
    @Test
    fun `resolve does not repeat failed request within transaction`() {
        beginTransaction()

        every {
            integr.isInitialLoadComplete()
        } throws IllegalStateException("Integr unavailable")

        repeat(3) {
            assertEquals(
                InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                resolver.resolve()
            )
        }

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** После завершения транзакции отрицательный результат сбрасывается. */
    @Test
    fun `resolve checks integr again in new transaction`() {
        every {
            integr.isInitialLoadComplete()
        } returnsMany listOf(false, true)

        beginTransaction()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
            resolver.resolve()
        )

        endTransaction()

        beginTransaction()

        assertEquals(
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META,
            resolver.resolve()
        )

        verify(exactly = 2) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** При старте приложения выполняется восстановление пропущенного уведомления. */
    @Test
    fun `onReady publishes recovery event when initial load completed`() {
        every {
            integr.isInitialLoadComplete()
        } returns true

        resolver.onReady()

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** При незавершённой загрузке событие восстановления не публикуется. */
    @Test
    fun `onReady does not publish event when initial load is not complete`() {
        every {
            integr.isInitialLoadComplete()
        } returns false

        resolver.onReady()

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Недоступность интеграционного сервиса не препятствует запуску приложения. */
    @Test
    fun `onReady handles integr unavailability`() {
        every {
            integr.isInitialLoadComplete()
        } throws IllegalStateException("Integr unavailable")

        resolver.onReady()

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Ошибка обработки события восстановления не препятствует запуску приложения. */
    @Test
    fun `onReady handles event processing failure`() {
        every {
            integr.isInitialLoadComplete()
        } returns true

        every {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        } throws IllegalStateException("Recovery error")

        resolver.onReady()

        verify(exactly = 1) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 1) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** При подтверждённом завершении проверка на старте не требуется. */
    @Test
    fun `onReady skips request when completion already confirmed`() {
        resolver.confirmCompletion()

        resolver.onReady()

        verify(exactly = 0) {
            integr.isInitialLoadComplete()
        }

        verify(exactly = 0) {
            publisher.publishEvent(any<MetaLoadConfirmed>())
        }
    }

    /** Имитирует начало транзакции Spring. */
    private fun beginTransaction() {
        TransactionSynchronizationManager.setActualTransactionActive(true)
        TransactionSynchronizationManager.initSynchronization()
    }

    /** Сбрасывает состояние завершённой транзакции. */
    private fun endTransaction() {
        TransactionSynchronizationManager.clearSynchronization()
        TransactionSynchronizationManager.setActualTransactionActive(false)
    }
}









```
