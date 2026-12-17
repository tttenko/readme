```java

package ru.sber.prm.service.metaaiobjects

import io.mockk.every
import io.mockk.impl.annotations.MockK
import io.mockk.junit5.MockKExtension
import io.mockk.verify
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.api.extension.ExtendWith
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.ValueSource
import org.springframework.http.HttpStatus
import ru.sber.prm.config.MetaAiObjectsDeviationProperties
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectDeviationResponse
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectResponse
import ru.sber.prm.dto.metaaiobjects.MetaControlObjectResponse
import ru.sber.prm.dto.metaaiobjects.MetaDirectoryValue
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleData
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectDeviationCode
import ru.sber.prm.service.metaaiobjects.model.MetaAiObjectType
import ru.sber.prm.utils.Metadata.ErrorMessages.INITIATIVE_NOT_FOUND
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import java.time.Instant
import java.time.OffsetDateTime
import java.util.Optional
import java.util.UUID

/** Проверяет получение списка AI-объектов, маппинг ответа и доступность инициативы. */
@ExtendWith(MockKExtension::class)
internal class MetaAiObjectsServiceTest {

    private companion object {
        const val INITIATIVE_ID = 10L
        const val CROSSGOAL_KEY = "CROSSGOAL-1"
        const val AGENT_LINK_TEMPLATE = "https://meta.sber.ru/objects/{id}"

        val AGENT_GUID: UUID = UUID.fromString("11111111-1111-1111-1111-111111111111")
        val CONTROL_GUID: UUID = UUID.fromString("22222222-2222-2222-2222-222222222222")
        val LAST_SYNC_AT: OffsetDateTime = OffsetDateTime.parse("2026-12-10T12:00:00+03:00")
        val PILOT_DATE: Instant = Instant.parse("2026-05-01T00:00:00Z")
        val PRODUCTION_DATE: Instant = Instant.parse("2026-09-01T00:00:00Z")

        val NAME_DEVIATION = MetaAiObjectDeviationResponse(
            code = MetaAiObjectDeviationCode.AI_OBJECT_NAME_NOT_FILLED.name,
            title = "Не заполнено наименование",
            description = "Для агента или LLM-решения не указано наименование",
            priority = 20
        )

        val TYPE_DEVIATION = MetaAiObjectDeviationResponse(
            code = MetaAiObjectDeviationCode.AI_OBJECT_TYPE_NOT_FILLED.name,
            title = "Не указан тип",
            description = "Не указано, является объект агентом или LLM-решением",
            priority = 30
        )

        val REAL_CALCULATOR_PROPERTIES = MetaAiObjectsDeviationProperties(
            enabled = true,
            rules = mapOf(
                MetaAiObjectDeviationCode.AI_OBJECT_NAME_NOT_FILLED to MetaAiObjectsDeviationProperties.Rule(
                    enabled = true,
                    priority = NAME_DEVIATION.priority,
                    title = NAME_DEVIATION.title,
                    description = NAME_DEVIATION.description
                ),
                MetaAiObjectDeviationCode.AI_OBJECT_TYPE_NOT_FILLED to MetaAiObjectsDeviationProperties.Rule(
                    enabled = true,
                    priority = TYPE_DEVIATION.priority,
                    title = TYPE_DEVIATION.title,
                    description = TYPE_DEVIATION.description
                )
            )
        )
    }

    @MockK
    private lateinit var aiAgentRepository: AIAgentRepository

    @MockK
    private lateinit var metaAiObjectRepository: InitiativeMetaAiObjectRepository

    @MockK
    private lateinit var visibleStateService: MetaAiObjectVisibleStateService

    @MockK
    private lateinit var deviationCalculator: MetaAiObjectDeviationCalculator

    @MockK
    private lateinit var messageProvider: MessageProvider

    private lateinit var service: MetaAiObjectsService

    @BeforeEach
    fun setUp() {
        every { messageProvider[any()] } returns "Сообщение"
        every { visibleStateService.mapRelations(any()) } answers {
            firstArg<Collection<InitiativeMetaAiObjectEntity>>().associate { relation ->
                relation.id to visibleObject(relation)
            }
        }

        service = createService(deviationCalculator)
    }

    // ==================== маппинг активных объектов ====================

    @Test
    fun `should return active objects with mapped fields`() {
        givenExistingInitiative()
        val first = metaAiObject(
            id = 512L,
            ciSolution = "CI12345678",
            name = "Ассистент кассовых операций",
            isAgent = true,
            gigausage = "GIGAUSAGE-123456",
            metaLink = "https://meta.sber.ru/objects/512",
            metaAgentGuid = AGENT_GUID,
            syncStatus = InitiativeMetaAiObjectSyncStatus.SYNCED,
            lastSyncAt = LAST_SYNC_AT
        )
        val second = metaAiObject(
            id = 513L,
            ciSolution = "CI87654321",
            name = "LLM-ассистент аналитика",
            isAgent = false,
            gigausage = "GIGAUSAGE-654321",
            metaLink = "https://meta.sber.ru/objects/513"
        )
        val relations = listOf(first, second)
        val firstData = visibleData(first).copy(
            agentStatus = "ACTIVE",
            agentStatusName = "Действует",
            controlGuid = CONTROL_GUID,
            controlName = "Объект управления EDAS",
            controlStatus = "OPERATION",
            controlStatusName = "В эксплуатации",
            pilotDate = PILOT_DATE,
            productionDate = PRODUCTION_DATE,
            releaseName = "Релиз 2.0",
            releaseUrl = "https://release/2.0"
        )
        every { metaAiObjectRepository.findActiveByInitiativeId(INITIATIVE_ID) } returns relations
        every { visibleStateService.mapRelations(relations) } returns mapOf(
            first.id to visibleObject(first, firstData),
            second.id to visibleObject(second)
        )
        every { deviationCalculator.calculate(any()) } returns emptyList()

        val response = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(response).containsExactly(
            MetaAiObjectResponse(
                id = 512L,
                ci = "CI12345678",
                name = "Ассистент кассовых операций",
                type = MetaAiObjectType.AGENT,
                gigaUsageId = "GIGAUSAGE-123456",
                metaLink = "https://meta.sber.ru/objects/$AGENT_GUID",
                deviationCount = 0,
                deviations = emptyList(),
                agentStatus = MetaDirectoryValue(code = "ACTIVE", name = "Действует"),
                syncStatus = InitiativeMetaAiObjectSyncStatus.SYNCED,
                lastSyncAt = LAST_SYNC_AT.toInstant(),
                metaAgentGuid = AGENT_GUID,
                controlObject = MetaControlObjectResponse(
                    guid = CONTROL_GUID,
                    name = "Объект управления EDAS",
                    status = MetaDirectoryValue(code = "OPERATION", name = "В эксплуатации"),
                    pilotDate = PILOT_DATE,
                    productionDate = PRODUCTION_DATE,
                    releaseName = "Релиз 2.0",
                    releaseUrl = "https://release/2.0"
                )
            ),
            MetaAiObjectResponse(
                id = 513L,
                ci = "CI87654321",
                name = "LLM-ассистент аналитика",
                type = MetaAiObjectType.LLM_SOLUTION,
                gigaUsageId = "GIGAUSAGE-654321",
                metaLink = "https://meta.sber.ru/objects/513",
                deviationCount = 0,
                deviations = emptyList(),
                agentStatus = null,
                syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                lastSyncAt = null,
                metaAgentGuid = null,
                controlObject = null
            )
        )
    }

    @Test
    fun `should map isAgent true to AGENT and false to LLM_SOLUTION`() {
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns listOf(
            metaAiObject(id = 1L, isAgent = true),
            metaAiObject(id = 2L, isAgent = false)
        )
        every { deviationCalculator.calculate(any()) } returns emptyList()

        val types = service.getMetaAiObjects(INITIATIVE_ID).map { it.type }

        assertThat(types).containsExactly(MetaAiObjectType.AGENT, MetaAiObjectType.LLM_SOLUTION)
    }

    @Test
    fun `should map isAgent null to null type`() {
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns
                listOf(metaAiObject(id = 1L, isAgent = null))
        every { deviationCalculator.calculate(any()) } returns emptyList()

        val objects = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(objects).hasSize(1)
        assertThat(objects.single().type).isNull()
    }

    @Test
    fun `should keep object without additional info in response`() {
        service = serviceWithRealCalculator()
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns listOf(
            metaAiObject(
                id = 7L,
                ciSolution = "CI1",
                name = null,
                isAgent = null,
                gigausage = null,
                metaLink = null
            )
        )

        val objects = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(objects).hasSize(1)
        assertThat(objects.single()).isEqualTo(
            MetaAiObjectResponse(
                id = 7L,
                ci = "CI1",
                name = null,
                type = null,
                gigaUsageId = null,
                metaLink = null,
                deviationCount = 2,
                deviations = listOf(NAME_DEVIATION, TYPE_DEVIATION),
                agentStatus = null,
                syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                lastSyncAt = null,
                metaAgentGuid = null,
                controlObject = null
            )
        )
    }

    @Test
    fun `should pass each object to deviation calculator`() {
        givenExistingInitiative()
        val first = metaAiObject(id = 1L)
        val second = metaAiObject(id = 2L)
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns
                listOf(first, second)
        every { deviationCalculator.calculate(any()) } returns emptyList()

        service.getMetaAiObjects(INITIATIVE_ID)

        verify(exactly = 1) { visibleStateService.mapRelations(listOf(first, second)) }
        verify(exactly = 1) { deviationCalculator.calculate(first) }
        verify(exactly = 1) { deviationCalculator.calculate(second) }
        verify(exactly = 2) { deviationCalculator.calculate(any()) }
    }

    // ==================== корректность deviationCount ====================

    @Test
    fun `should set deviationCount equal to deviations size`() {
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns listOf(
            metaAiObject(id = 1L),
            metaAiObject(id = 2L),
            metaAiObject(id = 3L)
        )
        every { deviationCalculator.calculate(match { it.id == 1L }) } returns emptyList()
        every { deviationCalculator.calculate(match { it.id == 2L }) } returns listOf(NAME_DEVIATION)
        every { deviationCalculator.calculate(match { it.id == 3L }) } returns
                listOf(NAME_DEVIATION, TYPE_DEVIATION)

        val objects = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(objects.map { it.deviationCount }).containsExactly(0, 1, 2)
        assertThat(objects).allSatisfy { obj ->
            assertThat(obj.deviationCount).isEqualTo(obj.deviations.size)
        }
    }

    // ==================== отсутствие объектов ====================

    @Test
    fun `should return empty list when initiative has no active objects`() {
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns emptyList()

        val response = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(response).isEmpty()
        verify(exactly = 0) { deviationCalculator.calculate(any()) }
    }

    @Test
    fun `should return empty list without deviations when initiative has no active objects`() {
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(INITIATIVE_ID) } returns emptyList()

        val response = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(response).isEmpty()
        verify(exactly = 1) { metaAiObjectRepository.findActiveByInitiativeId(INITIATIVE_ID) }
        verify(exactly = 1) { visibleStateService.mapRelations(emptyList()) }
        verify(exactly = 0) { deviationCalculator.calculate(any()) }
    }

    // ==================== изоляция объектов инициативы ====================

    @Test
    fun `should request active objects of the target initiative only`() {
        givenExistingInitiative()
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns emptyList()

        service.getMetaAiObjects(INITIATIVE_ID)

        verify(exactly = 1) { metaAiObjectRepository.findActiveByInitiativeId(INITIATIVE_ID) }
        verify(exactly = 0) { metaAiObjectRepository.findActiveByInitiativeId(neq(INITIATIVE_ID)) }
    }

    @Test
    fun `should not mix objects of initiatives with shared crossgoal`() {
        val otherInitiativeId = 20L
        every { aiAgentRepository.findById(otherInitiativeId) } returns
                Optional.of(initiative(id = otherInitiativeId, disabled = false))
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns
                Optional.of(initiative(id = INITIATIVE_ID, disabled = false))
        val first = metaAiObject(id = 1L, name = "Объект инициативы A", initiativeId = INITIATIVE_ID)
        val second = metaAiObject(id = 2L, name = "Объект инициативы B", initiativeId = otherInitiativeId)
        every { metaAiObjectRepository.findActiveByInitiativeId(INITIATIVE_ID) } returns listOf(first)
        every { metaAiObjectRepository.findActiveByInitiativeId(otherInitiativeId) } returns listOf(second)
        every { deviationCalculator.calculate(any()) } returns emptyList()

        val responseA = service.getMetaAiObjects(INITIATIVE_ID)
        val responseB = service.getMetaAiObjects(otherInitiativeId)

        assertThat(responseA.map { it.id }).containsExactly(1L)
        assertThat(responseB.map { it.id }).containsExactly(2L)
        verify(exactly = 1) { visibleStateService.mapRelations(listOf(first)) }
        verify(exactly = 1) { visibleStateService.mapRelations(listOf(second)) }
    }

    // ==================== проверки инициативы ====================

    @ParameterizedTest(name = "initiativeId = {0} -> 400")
    @ValueSource(longs = [0L, -1L, -100L])
    fun `should reject non-positive initiativeId with bad request`(initiativeId: Long) {
        val exception = assertThrows<AiBadRequestException> {
            service.getMetaAiObjects(initiativeId)
        }

        assertThat(exception.errorCode).isEqualTo(IncorrectInputValue)
        assertThat(exception.status).isEqualTo(HttpStatus.BAD_REQUEST)
        verify(exactly = 0) { aiAgentRepository.findById(any()) }
        verify(exactly = 0) { metaAiObjectRepository.findActiveByInitiativeId(any()) }
        verify(exactly = 0) { visibleStateService.mapRelations(any()) }
    }

    @Test
    fun `should throw not found when initiative does not exist`() {
        givenInitiative(null)

        val exception = assertThrows<AiNotFoundException> {
            service.getMetaAiObjects(INITIATIVE_ID)
        }

        assertThat(exception.errorCode).isEqualTo(INITIATIVE_NOT_FOUND)
        assertThat(exception.status).isEqualTo(HttpStatus.NOT_FOUND)
        verify(exactly = 0) { metaAiObjectRepository.findActiveByInitiativeId(any()) }
        verify(exactly = 0) { visibleStateService.mapRelations(any()) }
    }

    @Test
    fun `should throw not found when initiative is disabled`() {
        givenInitiative(initiative(disabled = true))

        val exception = assertThrows<AiNotFoundException> {
            service.getMetaAiObjects(INITIATIVE_ID)
        }

        assertThat(exception.errorCode).isEqualTo(INITIATIVE_NOT_FOUND)
        assertThat(exception.status).isEqualTo(HttpStatus.NOT_FOUND)
        verify(exactly = 0) { metaAiObjectRepository.findActiveByInitiativeId(any()) }
        verify(exactly = 0) { visibleStateService.mapRelations(any()) }
    }

    @Test
    fun `should treat null disabled flag as available initiative`() {
        givenInitiative(initiative(disabled = null))
        every { metaAiObjectRepository.findActiveByInitiativeId(any()) } returns emptyList()

        val response = service.getMetaAiObjects(INITIATIVE_ID)

        assertThat(response).isEmpty()
    }

    private fun createService(calculator: MetaAiObjectDeviationCalculator): MetaAiObjectsService =
        MetaAiObjectsService(
            aiAgentRepository = aiAgentRepository,
            metaAiObjectRepository = metaAiObjectRepository,
            visibleStateService = visibleStateService,
            responseMapper = MetaAiObjectResponseMapper(calculator, AGENT_LINK_TEMPLATE, ""),
            messageProvider = messageProvider
        )

    private fun serviceWithRealCalculator(): MetaAiObjectsService =
        createService(MetaAiObjectDeviationCalculator(REAL_CALCULATOR_PROPERTIES))

    private fun visibleObject(relation: InitiativeMetaAiObjectEntity, data: VisibleData = visibleData(relation)): VisibleObject =
        VisibleObject(
            initiativeId = requireNotNull(relation.initiative).id,
            objectId = relation.id,
            data = data
        )

    private fun visibleData(relation: InitiativeMetaAiObjectEntity): VisibleData =
        VisibleData(
            guid = relation.metaAgentGuid,
            ci = relation.ciSolution,
            name = relation.name,
            isAgent = relation.isAgent,
            gigausage = relation.gigausage,
            syncStatus = relation.syncStatus.name,
            metaLink = relation.metaLink,
            agentCi = null,
            description = null,
            crossgoal = null,
            agentStatus = null,
            agentStatusName = null,
            criticality = null,
            criticalityName = null,
            maturity = null,
            processAbsent = null,
            process = null,
            cafo = null,
            controlGuid = null,
            controlName = null,
            controlStatus = null,
            controlStatusName = null,
            pilotDate = null,
            productionDate = null,
            releaseName = null,
            releaseUrl = null
        )

    private fun givenExistingInitiative() {
        givenInitiative(initiative(disabled = false))
    }

    private fun givenInitiative(entity: AIAgentEntity?) {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.ofNullable(entity)
    }

    private fun initiative(id: Long = INITIATIVE_ID, disabled: Boolean?): AIAgentEntity =
        AIAgentEntity(disabled = disabled).apply { this.id = id }

    private fun metaAiObject(
        id: Long = 1L,
        ciSolution: String? = "CI12345678",
        name: String? = "Ассистент",
        isAgent: Boolean? = true,
        gigausage: String? = "GIGAUSAGE-1",
        metaLink: String? = "https://meta.sber.ru/objects/$id",
        initiativeId: Long = INITIATIVE_ID,
        metaAgentGuid: UUID? = null,
        syncStatus: InitiativeMetaAiObjectSyncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
        lastSyncAt: OffsetDateTime? = null
    ) = InitiativeMetaAiObjectEntity(
        initiative = initiative(id = initiativeId, disabled = false),
        crossgoal = CROSSGOAL_KEY,
        name = name,
        isAgent = isAgent,
        gigausage = gigausage,
        metaLink = metaLink,
        ciSolution = ciSolution,
        source = if (metaAgentGuid == null) InitiativeMetaAiObjectSource.FILE_IMPORT else InitiativeMetaAiObjectSource.META_SYNC,
        isActive = true,
        metaAgentGuid = metaAgentGuid,
        syncStatus = syncStatus,
        lastSyncAt = lastSyncAt
    ).apply { this.id = id }
}


```
