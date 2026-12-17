```java


package ru.sber.prm.service.aiagent

import io.mockk.*
import io.mockk.impl.annotations.MockK
import io.mockk.junit5.MockKExtension
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.extension.ExtendWith
import ru.sber.prm.auth.UserInfoProvider
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.meta.MetaSnapshotLockService
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import java.util.UUID

/** Проверяет изменение локальных КЭ и запуск их синхронизации с META. */
@ExtendWith(MockKExtension::class)
class CiSolutionsUpdaterTest {

    @MockK
    private lateinit var initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository

    @MockK
    private lateinit var metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService

    @MockK
    private lateinit var metaAiObjectsHistoryService: MetaAiObjectsHistoryService

    @MockK
    private lateinit var userInfoProvider: UserInfoProvider

    @MockK(relaxed = true)
    private lateinit var metaSnapshotLockService: MetaSnapshotLockService

    private lateinit var ciSolutionsUpdater: CiSolutionsUpdater

    @BeforeEach
    fun setUp() {
        ciSolutionsUpdater = CiSolutionsUpdater(
            initiativeMetaAiObjectRepository = initiativeMetaAiObjectRepository,
            metaAiObjectSynchronizationService = metaAiObjectSynchronizationService,
            metaAiObjectsHistoryService = metaAiObjectsHistoryService,
            userInfoProvider = userInfoProvider,
            metaSnapshotLockService = metaSnapshotLockService,
        )

        every { initiativeMetaAiObjectRepository.flush() } returns Unit
        every { metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(any()) } returns CROSSGOAL_KEY
        every { metaAiObjectSynchronizationService.synchronizeByInitiative(any(), any()) } returns emptySet()
        every { metaAiObjectSynchronizationService.affectedByInitiative(any(), any()) } answers { setOf(firstArg<Long>()) }
        every { metaAiObjectsHistoryService.captureVisibleState(any()) } returns emptyMap()
        every { metaAiObjectsHistoryService.writeMetaSyncEvents(any(), any()) } returns 0

        every { userInfoProvider.currentUser() } returns mockk {
            every { id } returns 1L
        }

        every { initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(any()) } returns emptyList()
        every { initiativeMetaAiObjectRepository.findActiveByInitiativeId(any()) } returns emptyList()
        every { initiativeMetaAiObjectRepository.save(any<InitiativeMetaAiObjectEntity>()) } answers {
            firstArg<InitiativeMetaAiObjectEntity>()
        }
    }

    @Test
    fun `updateCiSolutions should create new local records preserving original ci`() {
        val agent = createAgentWithId(1L)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-2"))

        val created = captureSavedObjects()
        assertEquals(2, created.size)
        assertTrue(created.any { it.ciSolution == "CI-1" && it.isActive && it.source == InitiativeMetaAiObjectSource.MANUAL })
        assertTrue(created.any { it.ciSolution == "CI-2" && it.isActive && it.source == InitiativeMetaAiObjectSource.MANUAL })
        assertTrue(created.all { it.initiative === agent && it.createdBy == "1" })
        assertTrue(created.all { it.crossgoal == null && it.manualCiSolution == it.ciSolution })
        assertTrue(created.all { it.metaAgentGuid == null && it.syncStatus == InitiativeMetaAiObjectSyncStatus.PENDING_SYNC })
        assertTrue(agent.ciSolutions.isEmpty())
    }

    @Test
    fun `updateCiSolutions should leave crossgoal empty until agent matching`() {
        val agent = createAgentWithId(1L)
        every { metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(agent.id) } returns CROSSGOAL_KEY

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        val created = captureSavedObjects().single()
        assertNull(created.crossgoal)
        assertNull(created.metaAgentGuid)
        assertEquals(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC, created.syncStatus)
    }

    @Test
    fun `updateCiSolutions should keep records when raw value is null`() {
        val existingRecord1 = createObject("CI-1")
        val existingRecord2 = createObject("CI-2")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord1, existingRecord2)

        ciSolutionsUpdater.updateCiSolutions(agent, null)

        assertTrue(existingRecord1.isActive)
        assertTrue(existingRecord2.isActive)
        assertNull(existingRecord1.updatedBy)
        assertNull(existingRecord2.updatedBy)
        verify { initiativeMetaAiObjectRepository wasNot Called }
        verify { metaAiObjectSynchronizationService wasNot Called }
        verify { metaAiObjectsHistoryService wasNot Called }
        verify { metaSnapshotLockService wasNot Called }
    }

    @Test
    fun `updateCiSolutions should deactivate all records when raw value is empty list`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, emptyList<String>())

        assertFalse(existingRecord.isActive)
        assertEquals("1", existingRecord.updatedBy)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should reactivate previously deactivated records keeping source`() {
        val deactivatedRecord = createObject("CI-1", isActive = false, source = InitiativeMetaAiObjectSource.FILE_IMPORT).apply {
            syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
            crossgoal = CROSSGOAL_KEY
            manualCiSolution = null
        }
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, deactivatedRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        assertTrue(deactivatedRecord.isActive)
        assertEquals(InitiativeMetaAiObjectSource.FILE_IMPORT, deactivatedRecord.source)
        assertEquals("1", deactivatedRecord.updatedBy)
        assertEquals("CI-1", deactivatedRecord.manualCiSolution)
        assertNull(deactivatedRecord.crossgoal)
        assertEquals(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC, deactivatedRecord.syncStatus)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should deactivate records not in new list`() {
        val existingRecord1 = createObject("CI-1")
        val existingRecord2 = createObject("CI-2")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord1, existingRecord2)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        assertTrue(existingRecord1.isActive)
        assertFalse(existingRecord2.isActive)
        assertNull(existingRecord1.updatedBy)
        assertEquals("1", existingRecord2.updatedBy)
    }

    @Test
    fun `updateCiSolutions should not create duplicates for same ci solution`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-1", "CI-1"))

        assertTrue(existingRecord.isActive)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should handle duplicate ci in request and add new ones`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-1", "CI-2"))

        assertTrue(existingRecord.isActive)
        val created = captureSavedObjects()
        assertEquals(listOf("CI-2"), created.map { it.ciSolution })
        assertTrue(created.single().isActive)
    }

    @Test
    fun `updateCiSolutions should parse numeric ci values`() {
        val agent = createAgentWithId(1L)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf(123, 456))

        val created = captureSavedObjects()
        assertEquals(2, created.size)
        assertTrue(created.any { it.ciSolution == "123" })
        assertTrue(created.any { it.ciSolution == "456" })
    }

    @Test
    fun `updateCiSolutions should skip empty and blank values`() {
        val agent = createAgentWithId(1L)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "", "  ", "CI-2"))

        val created = captureSavedObjects()
        assertEquals(2, created.size)
        assertTrue(created.all { it.ciSolution?.isNotBlank() ?: false })
    }

    @Test
    fun `updateCiSolutions should keep records received from META`() {
        val metaGuid = UUID.randomUUID()
        val metaRecord = createObject("CI-META", source = InitiativeMetaAiObjectSource.META_SYNC).apply {
            metaAgentGuid = metaGuid
            manualCiSolution = null
            crossgoal = CROSSGOAL_KEY
            syncStatus = InitiativeMetaAiObjectSyncStatus.SYNCED
        }
        val freeRecord = createObject("CI-FREE")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, metaRecord, freeRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-FREE"))

        assertTrue(metaRecord.isActive)
        assertEquals(metaGuid, metaRecord.metaAgentGuid)
        assertEquals(InitiativeMetaAiObjectSource.META_SYNC, metaRecord.source)
        assertNull(metaRecord.updatedBy)
        assertTrue(freeRecord.isActive)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should recalculate meta matching after change`() {
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, createObject("CI-1"))

        val keys = setOf(CROSSGOAL_KEY)
        val affectedIds = setOf(agent.id, 2L)
        every { metaAiObjectSynchronizationService.affectedByInitiative(agent.id, keys) } returns affectedIds

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-2"))

        verify(exactly = 2) { initiativeMetaAiObjectRepository.flush() }
        verify(exactly = 1) { metaAiObjectSynchronizationService.synchronizeByInitiative(agent.id, keys) }
        verify(exactly = 1) { metaAiObjectsHistoryService.captureVisibleState(affectedIds) }
        verify(exactly = 1) { metaAiObjectsHistoryService.writeMetaSyncEvents(emptyMap(), affectedIds) }
        verifyOrder {
            metaSnapshotLockService.lockSynchronization()
            initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(agent.id)
            initiativeMetaAiObjectRepository.findActiveByInitiativeId(agent.id)
            initiativeMetaAiObjectRepository.flush()
            initiativeMetaAiObjectRepository.save(any<InitiativeMetaAiObjectEntity>())
            initiativeMetaAiObjectRepository.flush()
            metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(agent.id)
            metaAiObjectSynchronizationService.affectedByInitiative(agent.id, keys)
            metaAiObjectsHistoryService.captureVisibleState(affectedIds)
            metaAiObjectSynchronizationService.synchronizeByInitiative(agent.id, keys)
            metaAiObjectsHistoryService.writeMetaSyncEvents(emptyMap(), affectedIds)
        }
    }

    @Test
    fun `updateCiSolutions should load objects of given initiative`() {
        val agent = createAgentWithId(42L)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        verify(exactly = 1) {
            initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(42L)
        }
    }

    @Test
    fun `updateCiSolutions should allow adding ci without crossgoal`() {
        val agent = createAgentWithId(1L)
        every { metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(1L) } returns null

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        val created = captureSavedObjects().single()
        assertNull(created.crossgoal)
        assertEquals("CI-1", created.manualCiSolution)
        assertTrue(created.isActive)
        verify { metaAiObjectSynchronizationService.synchronizeByInitiative(1L, emptySet()) }
    }

    @Test
    fun `empty array must preserve bound records`() {
        val agent = createAgentWithId(1L)
        val boundGuid = UUID.randomUUID()
        val bound = createObject("CI-BOUND").apply {
            metaAgentGuid = boundGuid
            crossgoal = CROSSGOAL_KEY
            syncStatus = InitiativeMetaAiObjectSyncStatus.SYNCED
        }
        val free = createObject("CI-FREE")
        mockExistingObjects(agent.id, bound, free)

        ciSolutionsUpdater.updateCiSolutions(agent, emptyList<String>())

        assertTrue(bound.isActive)
        assertFalse(free.isActive)
        assertEquals(boundGuid, bound.metaAgentGuid)
        assertNull(bound.updatedBy)
        assertEquals("1", free.updatedBy)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
        verify(exactly = 1) { metaAiObjectsHistoryService.captureVisibleState(setOf(agent.id)) }
        verify(exactly = 1) { metaAiObjectsHistoryService.writeMetaSyncEvents(emptyMap(), setOf(agent.id)) }
    }

    @Test
    fun `updateCiSolutions should not synchronize unchanged local ci set`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        assertTrue(existingRecord.isActive)
        assertNull(existingRecord.updatedBy)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.flush() }
        verify { metaAiObjectSynchronizationService wasNot Called }
        verify { metaAiObjectsHistoryService wasNot Called }
        verify { userInfoProvider wasNot Called }
    }

    private fun createAgentWithId(id: Long): AIAgentEntity {
        return AIAgentEntity().apply {
            this.id = id
        }
    }

    private fun createObject(
        ciSolution: String,
        isActive: Boolean = true,
        source: InitiativeMetaAiObjectSource = InitiativeMetaAiObjectSource.MANUAL,
    ) = InitiativeMetaAiObjectEntity(
        crossgoal = null,
        ciSolution = ciSolution,
        manualCiSolution = ciSolution,
        source = source,
        isActive = isActive,
        syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
    )

    private fun mockExistingObjects(initiativeId: Long, vararg objects: InitiativeMetaAiObjectEntity) {
        every {
            initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(initiativeId)
        } returns objects.toList()
        every { initiativeMetaAiObjectRepository.findActiveByInitiativeId(initiativeId) } answers {
            objects.filter { it.isActive }
        }
    }

    private fun captureSavedObjects(): List<InitiativeMetaAiObjectEntity> {
        val saved = mutableListOf<InitiativeMetaAiObjectEntity>()
        verify { initiativeMetaAiObjectRepository.save(capture(saved)) }
        return saved
    }

    private companion object {
        const val CROSSGOAL_KEY = "CROSSGOAL-123"
    }
}

```
