```java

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
