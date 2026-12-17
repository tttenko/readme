```java

package ru.sber.prm.service.meta

import io.mockk.every
import io.mockk.firstArg
import io.mockk.mockk
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertFalse
import org.junit.jupiter.api.Assertions.assertNotNull
import org.junit.jupiter.api.Assertions.assertNull
import org.junit.jupiter.api.Assertions.assertTrue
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
import java.util.Optional
import java.util.UUID

/** Проверяет синхронизацию агентов META и сопоставление локальных КЭ. */
class MetaAiObjectSynchronizationServiceTest {

    private val metaAiAgentStateRepository = mockk<MetaAiAgentStateRepository>()
    private val metaControlObjectStateRepository = mockk<MetaControlObjectStateRepository>()
    private val initiativeMetaAiObjectRepository = mockk<InitiativeMetaAiObjectRepository>(relaxUnitFun = true)
    private val aiAgentRepository = mockk<AIAgentRepository>()

    private val metaSnapshotLockService = mockk<MetaSnapshotLockService>(relaxUnitFun = true)
    private val initiativeLookup = mockk<MetaInitiativeLookupService>()
    private val affectedInitiatives = mockk<MetaAffectedInitiativesService>()
    private val metaAiObjectsHistoryService = mockk<MetaAiObjectsHistoryService>()

    private val relations = mutableListOf<InitiativeMetaAiObjectEntity>()
    private val agentSnapshots = mutableMapOf<UUID, MetaAiAgentStateEntity>()

    private val initiative = AIAgentEntity().apply {
        id = INITIATIVE_ID
        disabled = false
    }

    private val moduleGuid = UUID.randomUUID()

    private var initiativeCrossgoal = INITIAL_CROSSGOAL
    private var serviceDeskId: String? = INITIAL_CI

    private val relationService = MetaAiObjectRelationService(
        initiativeMetaAiObjectRepository = initiativeMetaAiObjectRepository,
        metaControlObjectStateRepository = metaControlObjectStateRepository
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

        initiativeCrossgoal = INITIAL_CROSSGOAL
        serviceDeskId = INITIAL_CI

        mockAgentRepository()
        mockControlObjectRepository()
        mockRelationRepository()
        mockInitiativeLookup()
    }

    /**
     * При появлении второго агента с одинаковым КЭ освобождается ручная запись.
     * После устранения неоднозначности первоначальная привязка восстанавливается.
     */
    @Test
    fun `second agent preserves both GUIDs and releases manual row then rebinds after ambiguity resolves`() {
        val localObject = createManualObject()
        val firstAgentGuid = createAgentSnapshot()

        service.synchronizeByMetaAgentId(firstAgentGuid)

        assertEquals(firstAgentGuid, localObject.metaAgentGuid)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, localObject.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, localObject.syncStatus)
        assertEquals(1, findActiveRelations().size)

        val secondAgentGuid = createAgentSnapshot()

        service.synchronizeByMetaAgentId(secondAgentGuid)

        val activeRelations = findActiveRelations()
        val linkedAgentGuids = activeRelations.mapNotNull { it.metaAgentGuid }.toSet()

        assertEquals(3, activeRelations.size)
        assertEquals(setOf(firstAgentGuid, secondAgentGuid), linkedAgentGuids)

        assertTrue(localObject.isActive)
        assertNull(localObject.metaAgentGuid)
        assertNull(localObject.crossgoal)
        assertNull(localObject.name)
        assertNull(localObject.isAgent)
        assertNull(localObject.gigausage)
        assertNull(localObject.lastSyncAt)

        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, localObject.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC, localObject.syncStatus)

        val automaticRelations = activeRelations.filter {
            it.source == InitiativeMetaAiObjectSource.META_SYNC
        }

        assertEquals(2, automaticRelations.size)
        assertTrue(automaticRelations.all { it.ciSolution == INITIAL_CI })
        assertTrue(automaticRelations.all { it.syncStatus == InitiativeMetaAiObjectSyncStatus.SYNCED })

        // Второй агент больше не связан с инициативой.
        createAgentSnapshot(guid = secondAgentGuid, crossgoal = null)

        service.synchronizeByMetaAgentId(secondAgentGuid)

        assertEquals(1, findActiveRelations().size)
        assertEquals(firstAgentGuid, localObject.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, localObject.crossgoal)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, localObject.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, localObject.syncStatus)
        assertNotNull(localObject.lastSyncAt)

        assertFalse(findActiveRelations().any { it.metaAgentGuid == secondAgentGuid })
    }

    /**
     * Изменение CROSSGOAL на стороне ПУЛЬТа и обновление EDAS
     * не снимают действующую связь агента META.
     */
    @Test
    fun `Jira key changes do not detach bound agent`() {
        val agentGuid = createAgentSnapshot()

        service.synchronizeByMetaAgentId(agentGuid)

        val originalRelation = findActiveRelations().single()

        assertEquals(agentGuid, originalRelation.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, originalRelation.crossgoal)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, originalRelation.syncStatus)

        initiativeCrossgoal = UPDATED_CROSSGOAL

        service.synchronizeByInitiative(
            initiativeId = INITIATIVE_ID,
            crossgoals = setOf(INITIAL_CROSSGOAL, UPDATED_CROSSGOAL)
        )

        val relationAfterJiraUpdate = findActiveRelations().single()

        assertTrue(relationAfterJiraUpdate === originalRelation)
        assertTrue(relationAfterJiraUpdate.isActive)
        assertEquals(agentGuid, relationAfterJiraUpdate.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, relationAfterJiraUpdate.crossgoal)

        service.synchronizeByControlObjectGuid(moduleGuid)

        val relationAfterEdasUpdate = findActiveRelations().single()

        assertTrue(relationAfterEdasUpdate === originalRelation)
        assertTrue(relationAfterEdasUpdate.isActive)
        assertEquals(agentGuid, relationAfterEdasUpdate.metaAgentGuid)
        assertEquals(INITIAL_CROSSGOAL, relationAfterEdasUpdate.crossgoal)
        assertEquals(INITIAL_CI, relationAfterEdasUpdate.ciSolution)
        assertEquals(INITIATIVE_ID, relationAfterEdasUpdate.initiative?.id)
        assertEquals(InitiativeMetaAiObjectSource.META_SYNC, relationAfterEdasUpdate.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, relationAfterEdasUpdate.syncStatus)
    }

    /**
     * При изменении КЭ в EDAS сохраняется исходная ручная запись,
     * а агент META получает отдельную автоматическую связь.
     */
    @Test
    fun `changing EDAS CI keeps original manual CI and preserves agent as separate row`() {
        val localObject = createManualObject()
        val agentGuid = createAgentSnapshot()

        service.synchronizeByMetaAgentId(agentGuid)

        assertEquals(1, findActiveRelations().size)
        assertEquals(agentGuid, localObject.metaAgentGuid)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, localObject.syncStatus)

        serviceDeskId = UPDATED_CI

        service.synchronizeByControlObjectGuid(moduleGuid)

        val activeRelations = findActiveRelations()

        assertEquals(2, activeRelations.size)

        // Исходная ручная запись восстановлена.
        assertTrue(localObject.isActive)
        assertEquals(INITIAL_CI, localObject.ciSolution)
        assertEquals(INITIAL_CI, localObject.manualCiSolution)
        assertEquals(InitiativeMetaAiObjectSource.MANUAL, localObject.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC, localObject.syncStatus)

        assertNull(localObject.metaAgentGuid)
        assertNull(localObject.crossgoal)
        assertNull(localObject.name)
        assertNull(localObject.isAgent)
        assertNull(localObject.gigausage)
        assertNull(localObject.lastSyncAt)

        // Агент продолжает существовать в той же инициативе с новым КЭ.
        val automaticRelation = activeRelations.single { it.metaAgentGuid == agentGuid }

        assertTrue(automaticRelation.isActive)
        assertEquals(UPDATED_CI, automaticRelation.ciSolution)
        assertNull(automaticRelation.manualCiSolution)
        assertEquals(INITIAL_CROSSGOAL, automaticRelation.crossgoal)
        assertEquals(INITIATIVE_ID, automaticRelation.initiative?.id)
        assertEquals(InitiativeMetaAiObjectSource.META_SYNC, automaticRelation.source)
        assertEquals(InitiativeMetaAiObjectSyncStatus.SYNCED, automaticRelation.syncStatus)
        assertNotNull(automaticRelation.lastSyncAt)
    }

    /** Настраивает получение сохранённых состояний агентов META. */
    private fun mockAgentRepository() {
        every { metaAiAgentStateRepository.findById(any()) } answers {
            Optional.ofNullable(agentSnapshots[firstArg<UUID>()])
        }

        every { metaAiAgentStateRepository.findAllByModuleControlObjectId(any()) } answers {
            val controlObjectGuid = firstArg<UUID>()

            agentSnapshots.values.filter { it.moduleControlObjectId == controlObjectGuid }
        }
    }

    /** Настраивает получение текущего КЭ объекта управления EDAS. */
    private fun mockControlObjectRepository() {
        val controlObject = mockk<MetaControlObjectStateEntity>()

        every { controlObject.serviceDeskId } answers { serviceDeskId }

        every { metaControlObjectStateRepository.findById(moduleGuid) } returns Optional.of(controlObject)
    }

    /** Имитирует хранение и получение связей инициативы в памяти. */
    private fun mockRelationRepository() {
        every { initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(any()) } answers {
            val agentGuid = firstArg<UUID>()

            relations.filter { it.metaAgentGuid == agentGuid }
        }

        every { initiativeMetaAiObjectRepository.findActiveByInitiativeId(any()) } answers {
            val initiativeId = firstArg<Long>()

            findActiveRelations(initiativeId)
        }

        every { initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(any()) } answers {
            val initiativeId = firstArg<Long>()

            findActiveRelations(initiativeId).mapNotNull { it.metaAgentGuid }
        }

        every { initiativeMetaAiObjectRepository.save(any<InitiativeMetaAiObjectEntity>()) } answers {
            val relation = firstArg<InitiativeMetaAiObjectEntity>()

            relations.add(relation)

            relation
        }

        every { aiAgentRepository.findByIdForUpdate(INITIATIVE_ID) } returns initiative
    }

    /** Настраивает поиск инициативы и агентов по CROSSGOAL. */
    private fun mockInitiativeLookup() {
        every { initiativeLookup.resolveEffectiveCrossgoal(INITIATIVE_ID) } answers {
            initiativeCrossgoal
        }

        every { initiativeLookup.findInitiativeId(anyNullable()) } answers {
            val crossgoal = firstArg<String?>()

            if (crossgoal != null && crossgoal == initiativeCrossgoal) {
                INITIATIVE_ID
            } else {
                null
            }
        }

        every { initiativeLookup.findAgentsByKeys(any()) } answers {
            val crossgoals = firstArg<Set<String>>()

            agentSnapshots.values
                .filter { it.crossgoal in crossgoals }
                .map { it.metaAgentGuid }
                .distinct()
                .sorted()
        }
    }

    /** Создаёт или заменяет сохранённое состояние агента META. */
    private fun createAgentSnapshot(
        guid: UUID = UUID.randomUUID(),
        crossgoal: String? = INITIAL_CROSSGOAL
    ): UUID {
        val agent = mockk<MetaAiAgentStateEntity>()

        every { agent.metaAgentGuid } returns guid
        every { agent.crossgoal } returns crossgoal
        every { agent.moduleControlObjectId } returns moduleGuid
        every { agent.name } returns "agent-$guid"
        every { agent.isAgent } returns true
        every { agent.gigausage } returns "GIGA"

        agentSnapshots[guid] = agent

        return guid
    }

    /** Создаёт самостоятельную локальную запись с ручным КЭ. */
    private fun createManualObject(): InitiativeMetaAiObjectEntity {
        val relation = InitiativeMetaAiObjectEntity(
            initiative = initiative,
            crossgoal = null,
            ciSolution = INITIAL_CI,
            manualCiSolution = INITIAL_CI,
            source = InitiativeMetaAiObjectSource.MANUAL,
            isActive = true,
            syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        )

        relations.add(relation)

        return relation
    }

    /** Возвращает действующие связи указанной инициативы. */
    private fun findActiveRelations(initiativeId: Long = INITIATIVE_ID): List<InitiativeMetaAiObjectEntity> {
        return relations.filter { it.isActive && it.initiative?.id == initiativeId }
    }

    private companion object {
        const val INITIATIVE_ID = 42L
        const val INITIAL_CROSSGOAL = "CROSSGOAL-1"
        const val UPDATED_CROSSGOAL = "CROSSGOAL-2"
        const val INITIAL_CI = "CI100"
        const val UPDATED_CI = "CI200"
    }
}

```
