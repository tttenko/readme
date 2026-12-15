```java

private fun prepareInitiative() {
    val analysisStatus = requireNotNull(
        statusRepository.findAll()
            .firstOrNull { it.code == ANALYSIS_STATUS_CODE }
    ) {
        "В справочнике отсутствует статус $ANALYSIS_STATUS_CODE"
    }

    val initiative = aiAgentRepository.saveAndFlush(
        AIAgentEntity(
            agentId = CROSSGOAL_KEY,
            agentName = MANUAL_INITIATIVE_NAME,
            agentJiraUrl = CROSSGOAL_KEY,
            agentStatus = analysisStatus,
        ).apply {
            disabled = false
            created = LocalDateTime.now()
        }
    )

    initiativeId = initiative.id



    private const val ANALYSIS_STATUS_CODE = "analysis"







package ru.sber.prm.service.metaaiobjects

import MetaAiObjectsHistoryService
import MetaAiObjectsHistoryService.VisibleData
import io.mockk.every
import io.mockk.impl.annotations.MockK
import io.mockk.junit5.MockKExtension
import io.mockk.just
import io.mockk.runs
import io.mockk.slot
import io.mockk.verify
import io.mockk.verifyOrder
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.api.extension.ExtendWith
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.Arguments
import org.junit.jupiter.params.provider.CsvSource
import org.junit.jupiter.params.provider.MethodSource
import org.springframework.data.domain.PageImpl
import org.springframework.data.domain.PageRequest
import org.springframework.data.domain.Pageable
import org.springframework.data.domain.Sort
import org.springframework.http.HttpStatus
import ru.sber.prm.dto.auth.UserAccountDto
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.auth.UserAccountService
import ru.sber.prm.utils.Metadata.ErrorMessages.INITIATIVE_NOT_FOUND
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import tools.jackson.databind.JsonNode
import tools.jackson.module.kotlin.jacksonObjectMapper
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.Optional
import java.util.UUID
import java.util.stream.Stream

/**
 * Юнит-тесты [MetaAiObjectsHistoryService].
 *
 * Проверяют:
 * - чтение истории: маппинг событий, сортировку, пагинацию, пакетное получение ФИО,
 *   формулировку сообщения, валидацию параметров и доступность инициативы;
 * - запись событий: определение фактически изменившихся объектов инициатив,
 *   время последней синхронизации и ручные изменения КЭ;
 * - построение снимка отображаемых данных из META, EDAS и справочников НСИ.
 */
@ExtendWith(MockKExtension::class)
internal class MetaAiObjectsHistoryServiceTest {

    private companion object {
        const val INITIATIVE_ID = 10L
        const val PAGE = 0
        const val SIZE = 20

        const val AI_AGENT_STATUS_DIRECTORY = "ai_agent_status"
        const val CRITICALITY_DIRECTORY = "as_criticality_type"
        const val CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"

        val EVENT_AT: LocalDateTime = LocalDateTime.of(2026, 11, 20, 12, 30)

        val SORT: Sort = Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id"))

        val AGENT_GUID: UUID = UUID.fromString("11111111-1111-1111-1111-111111111111")
        val CONTROL_GUID: UUID = UUID.fromString("22222222-2222-2222-2222-222222222222")
        val CAFO_GUID: UUID = UUID.fromString("33333333-3333-3333-3333-333333333333")

        val PILOT_DATE: OffsetDateTime = OffsetDateTime.of(2026, 5, 1, 0, 0, 0, 0, ZoneOffset.UTC)
        val PRODUCTION_DATE: OffsetDateTime = OffsetDateTime.of(2026, 9, 1, 0, 0, 0, 0, ZoneOffset.UTC)

        val SECOND_AGENT_GUID: UUID = UUID.fromString("44444444-4444-4444-4444-444444444444")
        val PROCESS_GUID: UUID = UUID.fromString("55555555-5555-5555-5555-555555555555")
        val PREVIOUS_SYNC_AT: OffsetDateTime = OffsetDateTime.of(2026, 11, 19, 12, 0, 0, 0, ZoneOffset.UTC)

        const val OBJECT_ID = 512L
        const val CI_SOLUTION = "CI12345678"

        @JvmStatic
        fun invalidParameters(): Stream<Arguments> = Stream.of(
            Arguments.of(0L, 0, 20),
            Arguments.of(-1L, 0, 20),
            Arguments.of(INITIATIVE_ID, -1, 20),
            Arguments.of(INITIATIVE_ID, 0, 0),
            Arguments.of(INITIATIVE_ID, 0, 101)
        )
    }

    @MockK
    private lateinit var aiAgentRepository: AIAgentRepository

    @MockK
    private lateinit var historyRepository: InitiativeAiObjectHistoryRepository

    @MockK
    private lateinit var userAccountService: UserAccountService

    @MockK
    private lateinit var messageProvider: MessageProvider

    @MockK
    private lateinit var initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository

    @MockK
    private lateinit var metaAiAgentStateRepository: MetaAiAgentStateRepository

    @MockK
    private lateinit var metaControlObjectStateRepository: MetaControlObjectStateRepository

    @MockK
    private lateinit var metaNsiValueRepository: MetaNsiValueRepository

    private lateinit var service: MetaAiObjectsHistoryService

    private val mapper = jacksonObjectMapper()

    @BeforeEach
    fun setUp() {
        every { messageProvider[any()] } returns "Сообщение"
        every { userAccountService.getUsersByIds(any()) } returns emptyMap()
        givenInitiatives(INITIATIVE_ID)
        every { initiativeMetaAiObjectRepository.flush() } just runs
        givenRelations()
        givenMetaAgents()
        givenControlObjectsByGuid()
        givenLocalControlObjects()
        givenNsiValues()

        service = MetaAiObjectsHistoryService(
            aiAgentRepository = aiAgentRepository,
            historyRepository = historyRepository,
            userAccountService = userAccountService,
            messageProvider = messageProvider,
            initiativeMetaAiObjectRepository = initiativeMetaAiObjectRepository,
            metaAiAgentStateRepository = metaAiAgentStateRepository,
            metaControlObjectStateRepository = metaControlObjectStateRepository,
            metaNsiValueRepository = metaNsiValueRepository
        )
    }

    // ==================== маппинг истории ====================

    @Test
    fun `should map history events to response`() {
        givenHistory(
            history(id = 100L, changedObjectsCount = 3, createdBy = null, createdByName = null),
            history(id = 101L, changedObjectsCount = 1, createdAt = EVENT_AT, createdBy = null)
        )
        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content).hasSize(2)
        val first = result.content[0]
        assertThat(first.id).isEqualTo(100L)
        assertThat(first.eventAt).isEqualTo(EVENT_AT)
        assertThat(first.eventType).isEqualTo(InitiativeAiObjectEventType.FILE_IMPORT)
        assertThat(first.changedObjectsCount).isEqualTo(3)
        assertThat(first.message).isEqualTo("Получены новые сведения по 3 объектам инициативы")
        assertThat(first.editor).isEmpty()

        assertThat(result.content[1].id).isEqualTo(101L)
        assertThat(result.content[1].changedObjectsCount).isEqualTo(1)
    }

    // ==================== формулировка сообщения ====================

    @ParameterizedTest(name = "FILE_IMPORT changedObjectsCount = {0} -> {1}")
    @CsvSource(
        "0, 'Получены новые сведения по 0 объектам инициативы'",
        "1, 'Получены новые сведения по 1 объекту инициативы'",
        "2, 'Получены новые сведения по 2 объектам инициативы'",
        "3, 'Получены новые сведения по 3 объектам инициативы'",
        "11, 'Получены новые сведения по 11 объектам инициативы'",
        "21, 'Получены новые сведения по 21 объекту инициативы'",
        "22, 'Получены новые сведения по 22 объектам инициативы'"
    )
    fun `should build file import message from changed objects count`(
        changedObjectsCount: Int,
        expectedMessage: String
    ) {
        givenHistory(history(id = 1L, changedObjectsCount = changedObjectsCount))

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().message).isEqualTo(expectedMessage)
    }

    @ParameterizedTest(name = "META_SYNC changedObjectsCount = {0} -> {1}")
    @CsvSource(
        "1, 'Получены новые сведения по 1 объекту инициативы'",
        "3, 'Получены новые сведения по 3 объектам инициативы'",
        "11, 'Получены новые сведения по 11 объектам инициативы'"
    )
    fun `should build meta sync message from changed objects count`(
        changedObjectsCount: Int,
        expectedMessage: String
    ) {
        givenHistory(
            history(
                id = 1L,
                changedObjectsCount = changedObjectsCount,
                eventType = InitiativeAiObjectEventType.META_SYNC
            )
        )

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().message).isEqualTo(expectedMessage)
    }

    @Test
    fun `should build manual message with changed objects count`() {
        givenHistory(
            history(
                id = 1L,
                changedObjectsCount = 2,
                eventType = InitiativeAiObjectEventType.MANUAL
            )
        )

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().message)
            .isEqualTo("Изменены КЭ связанных объектов инициативы: 2")
    }

    // ==================== сортировка и пагинация ====================

    @Test
    fun `should request history sorted by createdAt and id descending`() {
        val pageableSlot = slot<Pageable>()
        every {
            historyRepository.findByInitiativeId(INITIATIVE_ID, capture(pageableSlot))
        } returns PageImpl(emptyList())

        service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(pageableSlot.captured.pageNumber).isEqualTo(PAGE)
        assertThat(pageableSlot.captured.pageSize).isEqualTo(SIZE)
        assertThat(pageableSlot.captured.sort).isEqualTo(SORT)
        assertThat(pageableSlot.captured.sort.toList().map { it.property to it.direction })
            .containsExactly(
                "createdAt" to Sort.Direction.DESC,
                "id" to Sort.Direction.DESC
            )
    }

    @ParameterizedTest(name = "page = {0}, size = {1}")
    @CsvSource(
        "0, 1",
        "0, 100",
        "3, 20"
    )
    fun `should pass page and size to repository`(page: Int, size: Int) {
        val pageableSlot = slot<Pageable>()
        every {
            historyRepository.findByInitiativeId(INITIATIVE_ID, capture(pageableSlot))
        } returns PageImpl(emptyList())

        service.getHistory(INITIATIVE_ID, page, size)

        assertThat(pageableSlot.captured).isEqualTo(
            PageRequest.of(page, size, Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id")))
        )
    }

    @Test
    fun `should keep page metadata in response`() {
        val pageable = PageRequest.of(1, 2, Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id")))
        every { historyRepository.findByInitiativeId(INITIATIVE_ID, pageable) } returns PageImpl(
            listOf(history(id = 1L), history(id = 2L)),
            pageable,
            5L
        )

        val result = service.getHistory(INITIATIVE_ID, 1, 2)

        assertThat(result.totalElements).isEqualTo(5L)
        assertThat(result.totalPages).isEqualTo(3)
        assertThat(result.number).isEqualTo(1)
        assertThat(result.size).isEqualTo(2)
        assertThat(result.content).hasSize(2)
    }

    // ==================== пустая история ====================

    @Test
    fun `should return empty page without user lookup when history is absent`() {
        givenHistory()

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content).isEmpty()
        assertThat(result.totalElements).isZero()
        // При пустой истории запрос пользователей не выполняется,
        // внешнее обращение в prm-auth отсутствует.
        verify(exactly = 0) { userAccountService.getUsersByIds(any()) }
    }

    @Test
    fun `should not request users when createdBy is not numeric`() {
        givenHistory(
            history(id = 1L, createdBy = "ivanov"),
            history(id = 2L, createdBy = "user-42")
        )

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.map { it.editor }).containsExactly("ivanov", "user-42")
        verify(exactly = 0) { userAccountService.getUsersByIds(any()) }
        verify(exactly = 0) { userAccountService.getFullName(any()) }
    }

    // ==================== ФИО редакторов ====================

    @Test
    fun `should load unique user ids in one batch call and format full names`() {
        givenHistory(
            history(id = 1L, createdBy = "42"),
            history(id = 2L, createdBy = "42"),
            history(id = 3L, createdBy = "7")
        )
        val idsSlot = slot<Set<Long>>()
        every { userAccountService.getUsersByIds(capture(idsSlot)) } returns mapOf(
            42L to user(42L, lastName = "Иванов", firstName = "Иван", patronymic = "Иванович"),
            7L to user(7L, lastName = "Петров", firstName = "Пётр", patronymic = null)
        )
        every { userAccountService.getFullName(any()) } answers {
            val user = firstArg<UserAccountDto>()
            listOfNotNull(user.lastName, user.firstName, user.patronymic).joinToString(" ")
        }

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(idsSlot.captured).containsExactlyInAnyOrder(42L, 7L)
        assertThat(result.content.map { it.editor })
            .containsExactly("Иванов Иван Иванович", "Иванов Иван Иванович", "Петров Пётр")
        verify(exactly = 1) { userAccountService.getUsersByIds(any()) }
        verify(exactly = 3) { userAccountService.getFullName(any()) }
    }

    @Test
    fun `should fall back to saved name when user is absent in prm-auth`() {
        givenHistory(history(id = 1L, createdBy = "42", createdByName = "Сидоров Сидор"))
        every { userAccountService.getUsersByIds(any()) } returns emptyMap()

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().editor).isEqualTo("Сидоров Сидор")
        verify(exactly = 0) { userAccountService.getFullName(any()) }
    }

    @Test
    fun `should fall back to createdBy when user is absent and saved name is blank`() {
        givenHistory(history(id = 1L, createdBy = "42", createdByName = "   "))
        every { userAccountService.getUsersByIds(any()) } returns emptyMap()

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().editor).isEqualTo("42")
    }

    @Test
    fun `should return empty editor when all editor data is absent`() {
        givenHistory(history(id = 1L, createdBy = null, createdByName = null))

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().editor).isEmpty()
    }

    @Test
    fun `should prefer prm-auth full name over saved name`() {
        givenHistory(history(id = 1L, createdBy = "42", createdByName = "Сохранённое имя"))
        every { userAccountService.getUsersByIds(any()) } returns
                mapOf(42L to user(42L, lastName = "Иванов", firstName = "Иван"))
        every { userAccountService.getFullName(any()) } returns "Иванов Иван"

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().editor).isEqualTo("Иванов Иван")
    }

    // ==================== редактор события META_SYNC ====================

    @Test
    fun `should use META as editor of meta sync event`() {
        givenHistory(
            history(id = 1L, createdBy = "42", eventType = InitiativeAiObjectEventType.META_SYNC)
        )
        every { userAccountService.getUsersByIds(any()) } returns
                mapOf(42L to user(42L, lastName = "Иванов", firstName = "Иван"))

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content.single().editor).isEqualTo("META")
        verify(exactly = 0) { userAccountService.getFullName(any()) }
    }

    // ==================== проверка параметров запроса ====================

    @ParameterizedTest(name = "initiativeId = {0}, page = {1}, size = {2} -> 400")
    @MethodSource("invalidParameters")
    fun `should reject invalid request parameters`(initiativeId: Long, page: Int, size: Int) {
        val exception = assertThrows<AiBadRequestException> {
            service.getHistory(initiativeId, page, size)
        }

        assertThat(exception.status).isEqualTo(HttpStatus.BAD_REQUEST)
        assertThat(exception.errorCode).isEqualTo(IncorrectInputValue)
        verify(exactly = 0) { aiAgentRepository.findById(any()) }
        verify(exactly = 0) { historyRepository.findByInitiativeId(any(), any()) }
    }

    @ParameterizedTest(name = "initiativeId = 10, page = {0}, size = {1} -> допустимо")
    @CsvSource(
        "0, 1",
        "0, 100",
        "5, 50"
    )
    fun `should accept boundary pagination values`(page: Int, size: Int) {
        val pageableSlot = slot<Pageable>()
        every {
            historyRepository.findByInitiativeId(INITIATIVE_ID, capture(pageableSlot))
        } returns PageImpl(emptyList())

        service.getHistory(INITIATIVE_ID, page, size)

        assertThat(pageableSlot.captured.pageNumber).isEqualTo(page)
        assertThat(pageableSlot.captured.pageSize).isEqualTo(size)
    }

    // ==================== проверка существования инициативы ====================

    @Test
    fun `should throw not found when initiative does not exist`() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.empty()

        val exception = assertThrows<AiNotFoundException> {
            service.getHistory(INITIATIVE_ID, PAGE, SIZE)
        }

        assertThat(exception.errorCode).isEqualTo(INITIATIVE_NOT_FOUND)
        assertThat(exception.status).isEqualTo(HttpStatus.NOT_FOUND)
        verify(exactly = 0) { historyRepository.findByInitiativeId(any(), any()) }
    }

    @Test
    fun `should throw not found when initiative is disabled`() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns
                Optional.of(AIAgentEntity(disabled = true).apply { id = INITIATIVE_ID })

        val exception = assertThrows<AiNotFoundException> {
            service.getHistory(INITIATIVE_ID, PAGE, SIZE)
        }

        assertThat(exception.errorCode).isEqualTo(INITIATIVE_NOT_FOUND)
        verify(exactly = 0) { historyRepository.findByInitiativeId(any(), any()) }
    }

    @Test
    fun `should treat null disabled flag as available initiative`() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns
                Optional.of(AIAgentEntity(disabled = null).apply { id = INITIATIVE_ID })
        givenHistory()

        val result = service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        assertThat(result.content).isEmpty()
    }

    // ==================== изоляция истории ====================

    @Test
    fun `should request history of the concrete initiative only`() {
        val pageableSlot = slot<Pageable>()
        every {
            historyRepository.findByInitiativeId(INITIATIVE_ID, capture(pageableSlot))
        } returns PageImpl(emptyList())

        service.getHistory(INITIATIVE_ID, PAGE, SIZE)

        verify(exactly = 1) { historyRepository.findByInitiativeId(eq(INITIATIVE_ID), any()) }
        verify(exactly = 0) { historyRepository.findByInitiativeId(neq(INITIATIVE_ID), any()) }
    }

    // ==================== снимок отображаемых данных ====================

    @Test
    fun `should return empty snapshot when initiative ids are empty`() {
        val snapshot = service.captureVisibleState(emptySet())

        assertThat(snapshot).isEmpty()
        verify(exactly = 0) { initiativeMetaAiObjectRepository.flush() }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findActiveByInitiativeIds(any()) }
        verify(exactly = 0) { metaAiAgentStateRepository.findAllById(any()) }
        verify(exactly = 0) { metaControlObjectStateRepository.findAllById(any()) }
        verify(exactly = 0) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) }
        verify(exactly = 0) { metaNsiValueRepository.findAllById(any()) }
    }

    @Test
    fun `should return empty snapshot when initiative has no active relations`() {
        givenRelations()

        val snapshot = service.captureVisibleState(setOf(INITIATIVE_ID))

        assertThat(snapshot).isEmpty()
        verify(exactly = 0) { metaAiAgentStateRepository.findAllById(any()) }
        verify(exactly = 0) { metaControlObjectStateRepository.findAllById(any()) }
        verify(exactly = 0) { metaNsiValueRepository.findAllById(any()) }
    }

    @Test
    fun `should flush repository before building snapshot`() {
        givenRelations()

        service.captureVisibleState(setOf(INITIATIVE_ID))

        verify(exactly = 1) { initiativeMetaAiObjectRepository.flush() }
        verifyOrder {
            initiativeMetaAiObjectRepository.flush()
            initiativeMetaAiObjectRepository.findActiveByInitiativeIds(setOf(INITIATIVE_ID))
        }
    }

    @Test
    fun `should build snapshot of meta bound agent with edas control object and nsi names`() {
        givenMetaBoundSnapshot()

        val snapshot = service.captureVisibleState(setOf(INITIATIVE_ID))

        assertThat(snapshot.keys).containsExactly(OBJECT_ID)
        assertThat(snapshot[OBJECT_ID]!!.initiativeId).isEqualTo(INITIATIVE_ID)
        assertThat(snapshot[OBJECT_ID]!!.objectId).isEqualTo(OBJECT_ID)
        assertThat(snapshot[OBJECT_ID]!!.data).isEqualTo(
            VisibleData(
                guid = AGENT_GUID,
                ci = CI_SOLUTION,
                name = "Ассистент кассовых операций",
                isAgent = true,
                gigausage = "GIGAUSAGE-1",
                syncStatus = InitiativeMetaAiObjectSyncStatus.SYNCED.name,
                metaLink = "https://meta.sber.ru/objects/512",
                agentCi = "AGENT-CI-1",
                description = "Описание агента",
                crossgoal = "CROSSGOAL-1",
                agentStatus = "ACTIVE",
                agentStatusName = "Действует",
                criticality = "HIGH",
                criticalityName = "Высокая",
                maturity = 4,
                processAbsent = false,
                process = "[\"$PROCESS_GUID\"]",
                cafo = CAFO_GUID,
                controlGuid = CONTROL_GUID,
                controlName = "EDAS-система",
                controlStatus = "OPERATION",
                controlStatusName = "В эксплуатации",
                pilotDate = PILOT_DATE.toInstant(),
                productionDate = PRODUCTION_DATE.toInstant(),
                releaseName = "Release 2.0",
                releaseUrl = "https://release/2.0"
            )
        )

        verify(exactly = 1) { metaAiAgentStateRepository.findAllById(setOf(AGENT_GUID)) }
        verify(exactly = 1) { metaControlObjectStateRepository.findAllById(setOf(CONTROL_GUID)) }
        verify(exactly = 0) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) }
        verify(exactly = 1) {
            metaNsiValueRepository.findAllById(
                setOf(
                    MetaNsiValueId(AI_AGENT_STATUS_DIRECTORY, "ACTIVE"),
                    MetaNsiValueId(CRITICALITY_DIRECTORY, "HIGH"),
                    MetaNsiValueId(CONTROL_OBJECT_STATUS_DIRECTORY, "OPERATION")
                )
            )
        }
    }

    @Test
    fun `should return empty release when both release names are absent`() {
        val agent = agent()
        val controlObject = controlObject(
            releaseNameProduction = null,
            releaseUrlProduction = null,
            releaseNameTrial = "",
            releaseUrlTrial = null
        )
        givenRelations(relation())
        givenMetaAgents(agent)
        givenControlObjectsByGuid(controlObject)

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.releaseName).isNull()
        assertThat(data.releaseUrl).isNull()
    }

    @Test
    fun `should use trial release when production release name is empty`() {
        val controlObject = controlObject(
            releaseNameProduction = "",
            releaseUrlProduction = "https://release/production",
            releaseNameTrial = "Trial 1.0",
            releaseUrlTrial = "https://release/trial"
        )
        givenRelations(relation())
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject)

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.releaseName).isEqualTo("Trial 1.0")
        assertThat(data.releaseUrl).isEqualTo("https://release/trial")
    }

    @Test
    fun `should fall back to full name when control object has no short name`() {
        val controlObject = controlObject(
            shortName = "",
            fullName = "Полное наименование системы"
        )
        givenRelations(relation())
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject)

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlName).isEqualTo("Полное наименование системы")
    }

    @Test
    fun `should ignore inactive nsi values`() {
        val agent = agent()
        givenRelations(relation())
        givenMetaAgents(agent)
        givenControlObjectsByGuid()
        givenNsiValues(
            nsiValue(AI_AGENT_STATUS_DIRECTORY, "ACTIVE", name = "Действует", isActive = false),
            nsiValue(CRITICALITY_DIRECTORY, "HIGH", name = "Высокая", isActive = true)
        )

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.agentStatusName).isNull()
        assertThat(data.criticalityName).isEqualTo("Высокая")
        assertThat(data.controlStatusName).isNull()
    }

    @Test
    fun `should not request nsi values when agent has no coded attributes`() {
        val agent = agent(status = null, criticality = null)
        givenRelations(relation())
        givenMetaAgents(agent)
        givenControlObjectsByGuid(controlObject(status = null))

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isEqualTo(CONTROL_GUID)
        assertThat(data.agentStatusName).isNull()
        assertThat(data.criticalityName).isNull()
        assertThat(data.controlStatusName).isNull()
        verify(exactly = 0) { metaNsiValueRepository.findAllById(any()) }
    }

    @Test
    fun `should treat json null process as empty`() {
        val agent = agent(process = mapper.readTree("null"))
        givenRelations(relation())
        givenMetaAgents(agent)
        givenControlObjectsByGuid(controlObject())

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.process).isNull()
    }

    @Test
    fun `should keep local ci when neither agent nor control object exists`() {
        givenRelations(relation(metaAgentGuid = null, ciSolution = CI_SOLUTION))
        givenControlObjectsByGuid()
        givenLocalControlObjects()

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.guid).isNull()
        assertThat(data.ci).isEqualTo(CI_SOLUTION)
        assertThat(data.agentCi).isNull()
        assertThat(data.agentStatus).isNull()
        assertThat(data.controlGuid).isNull()
    }

    @Test
    fun `should resolve control object by unique service desk id for local relation`() {
        val controlObject = controlObject()
        givenRelations(relation(metaAgentGuid = null, ciSolution = CI_SOLUTION))
        givenControlObjectsByGuid()
        givenLocalControlObjects(controlObject)

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isEqualTo(CONTROL_GUID)
        assertThat(data.controlName).isEqualTo("EDAS-система")
        verify(exactly = 1) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(setOf(CI_SOLUTION)) }
    }

    @Test
    fun `should not resolve control object when service desk id is ambiguous`() {
        givenRelations(relation(metaAgentGuid = null, ciSolution = CI_SOLUTION))
        givenControlObjectsByGuid()
        givenLocalControlObjects(
            controlObject(guid = CONTROL_GUID),
            controlObject(guid = SECOND_AGENT_GUID)
        )

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isNull()
        assertThat(data.controlName).isNull()
    }

    @Test
    fun `should not resolve control object by service desk id for meta bound relation`() {
        givenRelations(relation(syncStatus = InitiativeMetaAiObjectSyncStatus.PARTIAL))
        givenMetaAgents(agent(moduleControlObjectId = null))
        givenLocalControlObjects(controlObject())

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isNull()
        verify(exactly = 0) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) }
    }

    @Test
    fun `should not resolve control object when meta agent is missing`() {
        givenRelations(relation())
        givenMetaAgents()

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.agentCi).isNull()
        assertThat(data.controlGuid).isNull()
        verify(exactly = 0) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) }
    }

    @Test
    fun `should load meta agents and control objects in batches for requested active relations only`() {
        val otherInitiativeId = 20L
        givenRelations(
            relation(),
            relation(id = 513L, metaAgentGuid = SECOND_AGENT_GUID),
            relation(id = 514L, initiative = initiative(otherInitiativeId), metaAgentGuid = null),
            relation(id = 515L, metaAgentGuid = null).apply { isActive = false }
        )
        givenMetaAgents(agent(), agent(guid = SECOND_AGENT_GUID))
        givenControlObjectsByGuid(controlObject())

        val snapshot = service.captureVisibleState(setOf(INITIATIVE_ID))

        assertThat(snapshot.keys).containsExactlyInAnyOrder(OBJECT_ID, 513L)
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findActiveByInitiativeIds(setOf(INITIATIVE_ID)) }
        verify(exactly = 1) { metaAiAgentStateRepository.findAllById(setOf(AGENT_GUID, SECOND_AGENT_GUID)) }
        verify(exactly = 1) { metaControlObjectStateRepository.findAllById(setOf(CONTROL_GUID)) }
        verify(exactly = 0) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) }
        verify(exactly = 1) {
            metaNsiValueRepository.findAllById(setOf(
                MetaNsiValueId(AI_AGENT_STATUS_DIRECTORY, "ACTIVE"),
                MetaNsiValueId(CRITICALITY_DIRECTORY, "HIGH"),
                MetaNsiValueId(CONTROL_OBJECT_STATUS_DIRECTORY, "OPERATION")
            ))
        }
    }

    @Test
    fun `should resolve same nsi value independently in different directories`() {
        givenRelations(relation())
        givenMetaAgents(agent(status = "SHARED", criticality = "SHARED"))
        givenControlObjectsByGuid(controlObject(status = "SHARED"))
        givenNsiValues(
            nsiValue(AI_AGENT_STATUS_DIRECTORY, "SHARED", "Статус агента"),
            nsiValue(CRITICALITY_DIRECTORY, "SHARED", "Критичность"),
            nsiValue(CONTROL_OBJECT_STATUS_DIRECTORY, "SHARED", "Статус ОУ")
        )

        val data = service.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.agentStatusName).isEqualTo("Статус агента")
        assertThat(data.criticalityName).isEqualTo("Критичность")
        assertThat(data.controlStatusName).isEqualTo("Статус ОУ")
    }

    // ==================== запись событий синхронизации META ====================

    @Test
    fun `should not write history when visible state is not changed`() {
        val linkedObject = relation().apply { lastSyncAt = PREVIOUS_SYNC_AT }
        givenRelations(linkedObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        assertThat(before.keys).containsExactly(OBJECT_ID)

        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isZero()
        assertThat(linkedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        verify(exactly = 0) { historyRepository.save(any()) }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
        verify(exactly = 0) { aiAgentRepository.findById(any()) }
    }

    @Test
    fun `should ignore technical changes to source version timestamps and raw payload`() {
        val linkedObject = relation().apply { lastSyncAt = PREVIOUS_SYNC_AT }
        val metaAgent = agent()
        val controlObject = controlObject()
        val nsi = nsiValue(AI_AGENT_STATUS_DIRECTORY, "ACTIVE", "Действует")
        givenRelations(linkedObject)
        givenMetaAgents(metaAgent)
        givenControlObjectsByGuid(controlObject)
        givenNsiValues(nsi)
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))

        metaAgent.sourceChangedAt = PILOT_DATE.plusDays(1)
        metaAgent.receivedAt = PILOT_DATE.plusDays(2)
        metaAgent.rawPayload = mapper.readTree("{\"technical\":true}")
        controlObject.dateLastChange = PILOT_DATE.plusDays(1)
        controlObject.receivedAt = PILOT_DATE.plusDays(2)
        controlObject.rawPayload = mapper.readTree("{\"technical\":true}")
        nsi.sourceChangedAt = PILOT_DATE.plusDays(1)
        nsi.updatedAt = PILOT_DATE.plusDays(2)

        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isZero()
        assertThat(linkedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        verify(exactly = 0) { historyRepository.save(any()) }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
    }

    @Test
    fun `should write one meta sync event for changed initiative`() {
        val linkedObject = relation(name = "Старое имя")
        givenRelations(linkedObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        linkedObject.name = "Новое имя"
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        // Исходный снимок не должен измениться вместе с JPA-сущностью.
        assertThat(before.getValue(OBJECT_ID).data.name).isEqualTo("Старое имя")
        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        assertThat(linkedObject.lastSyncAt).isNotNull()
        verify(exactly = 1) { historyRepository.save(any()) }
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID)) }
    }

    @Test
    fun `should count created and disappeared objects as changed`() {
        val removedObject = relation(id = 777L)
        givenRelations(removedObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        val newObject = relation()
        removedObject.isActive = false
        givenRelations(removedObject, newObject)
        val events = captureHistoryEvents()

        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 2)
        assertThat(newObject.lastSyncAt).isNotNull()
        assertThat(removedObject.lastSyncAt).isNull()
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID)) }
    }

    @Test
    fun `should register changed object under previous and current initiative on transfer`() {
        val previousInitiativeId = 20L
        val affectedInitiativeIds = setOf(previousInitiativeId, INITIATIVE_ID)
        givenInitiatives(previousInitiativeId, INITIATIVE_ID)
        givenRelations(relation(initiative = initiative(previousInitiativeId)))
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(affectedInitiativeIds)
        givenRelations(relation(initiative = initiative(INITIATIVE_ID)))
        val events = captureHistoryEvents()

        val created = service.writeMetaSyncEvents(before, affectedInitiativeIds)

        assertThat(created).isEqualTo(2)
        assertThat(events).hasSize(2)
        assertMetaSyncEvent(events.single { it.initiative?.id == previousInitiativeId }, previousInitiativeId, 1)
        assertMetaSyncEvent(events.single { it.initiative?.id == INITIATIVE_ID }, INITIATIVE_ID, 1)
        verify(exactly = 2) { historyRepository.save(any()) }
    }

    @Test
    fun `should write history in both initiatives when transfer creates a new relation id`() {
        val previousInitiativeId = 20L
        val affectedInitiativeIds = setOf(previousInitiativeId, INITIATIVE_ID)
        val previousObject = relation(id = 777L, initiative = initiative(previousInitiativeId))
        givenInitiatives(previousInitiativeId, INITIATIVE_ID)
        givenRelations(previousObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(affectedInitiativeIds)
        previousObject.isActive = false
        givenRelations(previousObject, relation())
        val events = captureHistoryEvents()

        val created = service.writeMetaSyncEvents(before, affectedInitiativeIds)

        assertThat(created).isEqualTo(2)
        assertThat(events).hasSize(2)
        assertMetaSyncEvent(events.single { it.initiative?.id == previousInitiativeId }, previousInitiativeId, 1)
        assertMetaSyncEvent(events.single { it.initiative?.id == INITIATIVE_ID }, INITIATIVE_ID, 1)
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID)) }
    }

    @Test
    fun `should count each changed object only once and exclude unchanged objects`() {
        val changedObject = relation(name = "Старое имя")
        val untouchedObject = relation(id = 513L, metaAgentGuid = SECOND_AGENT_GUID)
        val metaAgent = agent()
        givenRelations(changedObject, untouchedObject)
        givenMetaAgents(metaAgent, agent(guid = SECOND_AGENT_GUID))
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        changedObject.name = "Новое имя"
        changedObject.gigausage = "GIGAUSAGE-2"
        metaAgent.description = "Новое описание"
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID)) }
        assertThat(untouchedObject.lastSyncAt).isNull()
    }

    @Test
    fun `should aggregate multiple changed objects into one event per initiative`() {
        val firstObject = relation()
        val secondObject = relation(id = 513L, metaAgentGuid = SECOND_AGENT_GUID)
        val controlObject = controlObject()
        givenRelations(firstObject, secondObject)
        givenMetaAgents(agent(), agent(guid = SECOND_AGENT_GUID))
        givenControlObjectsByGuid(controlObject)
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        controlObject.releaseNameProduction = "Release 3.0"
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 2)
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID, 513L)) }
        assertThat(firstObject.lastSyncAt).isNotNull()
        assertThat(secondObject.lastSyncAt).isNotNull()
    }

    @Test
    fun `should update last sync time only for changed active meta bound objects`() {
        val changedObject = relation(name = "Старое имя").apply { lastSyncAt = PREVIOUS_SYNC_AT }
        val untouchedObject = relation(id = 513L, metaAgentGuid = SECOND_AGENT_GUID)
            .apply { lastSyncAt = PREVIOUS_SYNC_AT }
        val localObject = relation(id = 514L, metaAgentGuid = null, ciSolution = "CI-LOCAL")
        val inactiveObject = relation(id = 515L, metaAgentGuid = null, ciSolution = "CI-INACTIVE")
            .apply { isActive = false }
        givenRelations(changedObject, untouchedObject, localObject, inactiveObject)
        givenMetaAgents(agent(), agent(guid = SECOND_AGENT_GUID))
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        changedObject.name = "Новое имя"
        localObject.name = "Новое имя локального объекта"
        inactiveObject.name = "Изменение неактивной строки"
        val startedAt = OffsetDateTime.now(ZoneOffset.UTC).toInstant()
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))
        val finishedAt = OffsetDateTime.now(ZoneOffset.UTC).toInstant()

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 2)
        assertThat(requireNotNull(changedObject.lastSyncAt).toInstant())
            .isAfterOrEqualTo(startedAt)
            .isBeforeOrEqualTo(finishedAt)
        assertThat(untouchedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        assertThat(localObject.lastSyncAt).isNull()
        assertThat(inactiveObject.lastSyncAt).isNull()
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID, 514L)) }
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(any()) }
    }

    @Test
    fun `should not touch last sync time of unchanged object when another relation disappears`() {
        val retainedObject = relation().apply { lastSyncAt = PREVIOUS_SYNC_AT }
        val removedObject = relation(id = 777L, metaAgentGuid = SECOND_AGENT_GUID)
            .apply { lastSyncAt = PREVIOUS_SYNC_AT }
        givenRelations(retainedObject, removedObject)
        givenMetaAgents(agent(), agent(guid = SECOND_AGENT_GUID))
        givenControlObjectsByGuid(controlObject())
        val before = service.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        removedObject.isActive = false
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        assertThat(retainedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        assertThat(removedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
        verify(exactly = 1) { historyRepository.save(any()) }
    }

    @Test
    fun `should write history when only nsi display name appears changes or disappears`() {
        val linkedObject = relation()
        val metaAgent = agent()
        givenRelations(linkedObject)
        givenMetaAgents(metaAgent)
        givenControlObjectsByGuid(controlObject())
        val initiativeIds = setOf(INITIATIVE_ID)
        val events = captureHistoryEvents()

        val beforeArrival = service.captureVisibleState(initiativeIds)
        assertThat(beforeArrival.getValue(OBJECT_ID).data.agentStatusName).isNull()
        val status = nsiValue(AI_AGENT_STATUS_DIRECTORY, "ACTIVE", "Действует")
        givenNsiValues(status)
        assertThat(service.writeMetaSyncEvents(beforeArrival, initiativeIds)).isEqualTo(1)

        val beforeRename = service.captureVisibleState(initiativeIds)
        assertThat(beforeRename.getValue(OBJECT_ID).data.agentStatusName).isEqualTo("Действует")
        status.name = "Активен"
        assertThat(service.writeMetaSyncEvents(beforeRename, initiativeIds)).isEqualTo(1)
        assertThat(beforeRename.getValue(OBJECT_ID).data.agentStatusName).isEqualTo("Действует")

        val beforeDeletion = service.captureVisibleState(initiativeIds)
        assertThat(beforeDeletion.getValue(OBJECT_ID).data.agentStatusName).isEqualTo("Активен")
        status.isActive = false
        assertThat(service.writeMetaSyncEvents(beforeDeletion, initiativeIds)).isEqualTo(1)

        val afterDeletion = service.captureVisibleState(initiativeIds).getValue(OBJECT_ID).data
        assertThat(afterDeletion.agentStatus).isEqualTo("ACTIVE")
        assertThat(afterDeletion.agentStatusName).isNull()
        assertThat(events).hasSize(3)
        events.forEach { assertMetaSyncEvent(it, INITIATIVE_ID, 1) }
        assertThat(linkedObject.lastSyncAt).isNotNull()
    }

    @Test
    fun `should write history when edas data appears for standalone local ci`() {
        val localObject = relation(metaAgentGuid = null)
        givenRelations(localObject)
        val initiativeIds = setOf(INITIATIVE_ID)
        val before = service.captureVisibleState(initiativeIds)
        assertThat(before.getValue(OBJECT_ID).data.controlGuid).isNull()
        givenLocalControlObjects(controlObject())
        val events = captureHistoryEvents()

        val created = service.writeMetaSyncEvents(before, initiativeIds)

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        assertThat(localObject.lastSyncAt).isNull()
        assertThat(service.captureVisibleState(initiativeIds).getValue(OBJECT_ID).data.controlGuid)
            .isEqualTo(CONTROL_GUID)
    }

    @Test
    fun `should not write history for equivalent edas dates with another offset`() {
        val controlObject = controlObject()
        givenRelations(relation())
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject)
        val initiativeIds = setOf(INITIATIVE_ID)
        val before = service.captureVisibleState(initiativeIds)

        controlObject.releasedInPilotOperationDate = PILOT_DATE.withOffsetSameInstant(ZoneOffset.ofHours(3))
        controlObject.releasedInProductionOperationDate = PRODUCTION_DATE.withOffsetSameInstant(ZoneOffset.ofHours(-4))
        val created = service.writeMetaSyncEvents(before, initiativeIds)

        assertThat(created).isZero()
        verify(exactly = 0) { historyRepository.save(any()) }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
    }

    @Test
    fun `should write events for every changed initiative`() {
        val secondInitiativeId = 20L
        val unaffectedInitiativeId = 30L
        val firstObject = relation()
        val secondObject = relation(id = 513L, initiative = initiative(secondInitiativeId), metaAgentGuid = SECOND_AGENT_GUID)
        val unaffectedObject = relation(id = 514L, initiative = initiative(unaffectedInitiativeId), metaAgentGuid = null)
        givenInitiatives(INITIATIVE_ID, secondInitiativeId, unaffectedInitiativeId)
        givenRelations(firstObject, secondObject, unaffectedObject)
        givenMetaAgents(agent(), agent(guid = SECOND_AGENT_GUID))
        givenControlObjectsByGuid(controlObject())
        val initiativeIds = setOf(INITIATIVE_ID, secondInitiativeId, unaffectedInitiativeId)
        val before = service.captureVisibleState(initiativeIds)
        val events = captureHistoryEvents()

        firstObject.name = "Новое имя первого объекта"
        secondObject.name = "Новое имя второго объекта"
        val created = service.writeMetaSyncEvents(before, initiativeIds)

        assertThat(created).isEqualTo(2)
        assertThat(events).hasSize(2)
        assertMetaSyncEvent(events.single { it.initiative?.id == INITIATIVE_ID }, INITIATIVE_ID, 1)
        assertMetaSyncEvent(events.single { it.initiative?.id == secondInitiativeId }, secondInitiativeId, 1)
        verify(exactly = 0) { aiAgentRepository.findById(unaffectedInitiativeId) }
    }

    // ==================== запись ручного события ====================

    @ParameterizedTest
    @CsvSource("0", "-1")
    fun `should not write manual event for nonpositive changed objects count`(changedObjectsCount: Int) {
        service.writeManualEvent(INITIATIVE_ID, changedObjectsCount, "42")

        verify(exactly = 0) { historyRepository.save(any()) }
        verify(exactly = 0) { aiAgentRepository.findById(any()) }
    }

    @Test
    fun `should write manual event with editor user`() {
        val historySlot = slot<InitiativeAiObjectHistoryEntity>()
        every { historyRepository.save(capture(historySlot)) } answers { firstArg() }

        service.writeManualEvent(INITIATIVE_ID, 3, "42")

        val event = historySlot.captured
        assertThat(event.initiative?.id).isEqualTo(INITIATIVE_ID)
        assertThat(event.eventType).isEqualTo(InitiativeAiObjectEventType.MANUAL)
        assertThat(event.changedObjectsCount).isEqualTo(3)
        assertThat(event.createdBy).isEqualTo("42")
        assertThat(event.createdByName).isNull()
        assertThat(event.fileUploadId).isNull()
        verify(exactly = 1) { historyRepository.save(any()) }
    }

    @Test
    fun `should fail when initiative of manual event is absent`() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.empty()

        assertThrows<NoSuchElementException> {
            service.writeManualEvent(INITIATIVE_ID, 1, "42")
        }

        verify(exactly = 0) { historyRepository.save(any()) }
    }

    // ==================== область изменений справочников НСИ ====================

    @ParameterizedTest(name = "directory = {0}")
    @CsvSource(
        AI_AGENT_STATUS_DIRECTORY,
        CRITICALITY_DIRECTORY,
        CONTROL_OBJECT_STATUS_DIRECTORY
    )
    fun `should resolve initiative ids affected by supported nsi directory`(directory: String) {
        every {
            initiativeMetaAiObjectRepository.findActiveInitiativeIdsByNsiValue(directory, "VALUE")
        } returns listOf(INITIATIVE_ID, 20L, INITIATIVE_ID)

        val affected = service.affectedByNsi(directory, "VALUE")

        assertThat(affected).containsExactlyInAnyOrder(INITIATIVE_ID, 20L)
        verify(exactly = 1) { initiativeMetaAiObjectRepository.flush() }
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findActiveInitiativeIdsByNsiValue(directory, "VALUE") }
        verifyOrder {
            initiativeMetaAiObjectRepository.flush()
            initiativeMetaAiObjectRepository.findActiveInitiativeIdsByNsiValue(directory, "VALUE")
        }
    }

    @Test
    fun `should return empty set for unsupported nsi directory without query`() {
        val affected = service.affectedByNsi("unknown_directory", "VALUE")

        assertThat(affected).isEmpty()
        verify(exactly = 0) { initiativeMetaAiObjectRepository.flush() }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findActiveInitiativeIdsByNsiValue(any(), any()) }
    }

    // ==================== вспомогательные методы ====================

    private fun givenHistory(vararg events: InitiativeAiObjectHistoryEntity) {
        every { historyRepository.findByInitiativeId(eq(INITIATIVE_ID), any()) } returns
                PageImpl(events.toList())
    }

    /** Имитирует выборку JPA по инициативам и повторную загрузку связей по их ID. */
    private fun givenRelations(vararg relations: InitiativeMetaAiObjectEntity) {
        every { initiativeMetaAiObjectRepository.findActiveByInitiativeIds(any()) } answers {
            val initiativeIds = firstArg<Collection<Long>>().toSet()
            relations.filter { it.isActive && it.initiative?.id in initiativeIds }
        }
        every { initiativeMetaAiObjectRepository.findAllById(any()) } answers {
            val objectIds = firstArg<Iterable<Long>>().toSet()
            relations.filter { it.id in objectIds }
        }
    }

    /** Возвращает только запрошенные состояния META, а не все подготовленные записи. */
    private fun givenMetaAgents(vararg agents: MetaAiAgentStateEntity) {
        every { metaAiAgentStateRepository.findAllById(any()) } answers {
            val guids = firstArg<Iterable<UUID>>().toSet()
            agents.filter { it.metaAgentGuid in guids }
        }
    }

    /** Имитирует пакетное чтение EDAS по GUID. */
    private fun givenControlObjectsByGuid(vararg controlObjects: MetaControlObjectStateEntity) {
        every { metaControlObjectStateRepository.findAllById(any()) } answers {
            val guids = firstArg<Iterable<UUID>>().toSet()
            controlObjects.filter { it.guid in guids }
        }
    }

    /** Имитирует чтение EDAS по КЭ самостоятельных локальных строк. */
    private fun givenLocalControlObjects(vararg controlObjects: MetaControlObjectStateEntity) {
        every { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) } answers {
            val ciSolutions = firstArg<Collection<String>>().toSet()
            controlObjects.filter { it.serviceDeskId in ciSolutions }
        }
    }

    /** Имитирует чтение НСИ по составным ключам directory + value. */
    private fun givenNsiValues(vararg values: MetaNsiValueEntity) {
        every { metaNsiValueRepository.findAllById(any()) } answers {
            val ids = firstArg<Iterable<MetaNsiValueId>>().toSet()
            values.filter { it.id in ids }
        }
    }

    /** Настраивает только существующие инициативы, независимо от ID связанных объектов. */
    private fun givenInitiatives(vararg initiativeIds: Long) {
        initiativeIds.forEach { initiativeId ->
            every { aiAgentRepository.findById(initiativeId) } returns Optional.of(initiative(initiativeId))
        }
    }

    /** Собирает все сохранённые события без подмены вычисленного количества изменений. */
    private fun captureHistoryEvents(): MutableList<InitiativeAiObjectHistoryEntity> {
        val events = mutableListOf<InitiativeAiObjectHistoryEntity>()
        every { historyRepository.save(capture(events)) } answers { firstArg() }
        return events
    }

    /** Проверяет обязательные поля автоматически сформированного события истории. */
    private fun assertMetaSyncEvent(
        event: InitiativeAiObjectHistoryEntity,
        initiativeId: Long,
        changedObjectsCount: Int
    ) {
        assertThat(event.initiative?.id).isEqualTo(initiativeId)
        assertThat(event.eventType).isEqualTo(InitiativeAiObjectEventType.META_SYNC)
        assertThat(event.changedObjectsCount).isEqualTo(changedObjectsCount)
        assertThat(event.createdBy).isNull()
        assertThat(event.createdByName).isNull()
        assertThat(event.fileUploadId).isNull()
    }

    /** Подготавливает агентную связь, EDAS и три используемые расшифровки НСИ. */
    private fun givenMetaBoundSnapshot() {
        givenRelations(relation())
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        givenNsiValues(
            nsiValue(AI_AGENT_STATUS_DIRECTORY, "ACTIVE", "Действует"),
            nsiValue(CRITICALITY_DIRECTORY, "HIGH", "Высокая"),
            nsiValue(CONTROL_OBJECT_STATUS_DIRECTORY, "OPERATION", "В эксплуатации")
        )
    }

    private fun history(
        id: Long,
        changedObjectsCount: Int = 1,
        createdAt: LocalDateTime = EVENT_AT,
        createdBy: String? = null,
        createdByName: String? = null,
        eventType: InitiativeAiObjectEventType = InitiativeAiObjectEventType.FILE_IMPORT
    ): InitiativeAiObjectHistoryEntity =
        InitiativeAiObjectHistoryEntity(
            changedObjectsCount = changedObjectsCount,
            eventType = eventType,
            createdBy = createdBy,
            createdByName = createdByName,
            createdAt = createdAt
        ).apply { this.id = id }

    private fun relation(
        id: Long = OBJECT_ID,
        initiative: AIAgentEntity? = initiative(INITIATIVE_ID),
        metaAgentGuid: UUID? = AGENT_GUID,
        ciSolution: String? = CI_SOLUTION,
        name: String? = if (metaAgentGuid == null) null else "Ассистент кассовых операций",
        syncStatus: InitiativeMetaAiObjectSyncStatus = if (metaAgentGuid == null) {
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        } else {
            InitiativeMetaAiObjectSyncStatus.SYNCED
        }
    ): InitiativeMetaAiObjectEntity =
        InitiativeMetaAiObjectEntity(
            initiative = initiative,
            crossgoal = metaAgentGuid?.let { "CROSSGOAL-1" },
            name = name,
            isAgent = metaAgentGuid?.let { true },
            gigausage = metaAgentGuid?.let { "GIGAUSAGE-1" },
            metaLink = metaAgentGuid?.let { "https://meta.sber.ru/objects/$id" },
            ciSolution = ciSolution,
            source = if (metaAgentGuid == null) InitiativeMetaAiObjectSource.MANUAL else InitiativeMetaAiObjectSource.META_SYNC,
            isActive = true,
            metaAgentGuid = metaAgentGuid,
            syncStatus = syncStatus
        ).apply { this.id = id }

    private fun agent(
        guid: UUID = AGENT_GUID,
        status: String? = "ACTIVE",
        criticality: String? = "HIGH",
        moduleControlObjectId: UUID? = CONTROL_GUID,
        process: JsonNode? = mapper.readTree("[\"$PROCESS_GUID\"]")
    ): MetaAiAgentStateEntity =
        MetaAiAgentStateEntity(
            metaAgentGuid = guid,
            sourceChangedAt = PILOT_DATE,
            receivedAt = PILOT_DATE,
            rawPayload = mapper.readTree("{}"),
            ci = "AGENT-CI-1",
            description = "Описание агента",
            status = status,
            crossgoal = "CROSSGOAL-1",
            criticality = criticality,
            maturity = 4,
            processAbsent = false,
            process = process,
            cafoLinkId = CAFO_GUID,
            moduleControlObjectId = moduleControlObjectId
        )

    private fun controlObject(
        guid: UUID = CONTROL_GUID,
        shortName: String? = "EDAS-система",
        fullName: String? = "Полное наименование системы",
        status: String? = "OPERATION",
        releaseNameProduction: String? = "Release 2.0",
        releaseUrlProduction: String? = "https://release/2.0",
        releaseNameTrial: String? = "Trial 1.0",
        releaseUrlTrial: String? = "https://release/trial"
    ): MetaControlObjectStateEntity =
        MetaControlObjectStateEntity(
            guid = guid,
            dateLastChange = PILOT_DATE,
            receivedAt = PILOT_DATE,
            rawPayload = mapper.readTree("{}"),
            shortName = shortName,
            fullName = fullName,
            serviceDeskId = CI_SOLUTION,
            status = status,
            releasedInPilotOperationDate = PILOT_DATE,
            releasedInProductionOperationDate = PRODUCTION_DATE,
            releaseNameProduction = releaseNameProduction,
            releaseUrlProduction = releaseUrlProduction,
            releaseNameTrial = releaseNameTrial,
            releaseUrlTrial = releaseUrlTrial
        )

    private fun nsiValue(
        directory: String,
        value: String,
        name: String?,
        isActive: Boolean = true
    ): MetaNsiValueEntity =
        MetaNsiValueEntity(
            id = MetaNsiValueId(directory = directory, value = value),
            isActive = isActive,
            updatedAt = PILOT_DATE,
            name = name
        )

    private fun initiative(id: Long = INITIATIVE_ID, disabled: Boolean? = false): AIAgentEntity =
        AIAgentEntity(disabled = disabled).apply { this.id = id }

    private fun user(
        id: Long,
        lastName: String? = null,
        firstName: String? = null,
        patronymic: String? = null
    ) = UserAccountDto(
        id = id,
        lastName = lastName,
        firstName = firstName,
        patronymic = patronymic,
        secondFactorAuth = ""
    )
}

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
