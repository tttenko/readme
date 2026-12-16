```java

// src/test/kotlin/ru/sber/prm/service/meta/MetaAiObjectSynchronizationServiceTest.kt
package ru.sber.prm.service.meta

import io.mockk.*
import java.util.Optional
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.synchronization.MetaAiObjectRelationService
import ru.sber.prm.service.meta.synchronization.MetaInitiativeLookupService
import ru.sber.prm.service.meta.synchronization.MetaLocalObjectReconciliationService
import ru.sber.prm.service.meta.testdata.AGENT_GUID
import ru.sber.prm.service.meta.testdata.CONTROL_GUID
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.meta.testdata.relation

/** Проверяет выбор агентов, разрешение отвязки и передачу затронутых инициатив. */
internal class MetaAiObjectSynchronizationServiceTest {

    private val agents = mockk<MetaAiAgentStateRepository>()
    private val relations = mockk<InitiativeMetaAiObjectRepository>(relaxUnitFun = true)
    private val initiatives = mockk<AIAgentRepository>()
    private val lock = mockk<MetaSnapshotLockService>(relaxed = true)
    private val lookup = mockk<MetaInitiativeLookupService>()
    private val affected = mockk<MetaAffectedInitiativesService>()
    private val updates = mockk<MetaAiObjectRelationService>(relaxUnitFun = true)
    private val reconciliation = mockk<MetaLocalObjectReconciliationService>(relaxUnitFun = true)
    private val service = MetaAiObjectSynchronizationService(agents, relations, initiatives, lock, lookup, affected, updates, reconciliation)
    private val owner = initiative()
    private val row = relation(initiative = owner)
    private val snapshot = agent()

    @Test
    fun `missing snapshot does not change relations`() {
        every { agents.findById(AGENT_GUID) } returns Optional.empty()

        assertThat(service.synchronizeByMetaAgentId(AGENT_GUID)).isEmpty()
        verifyOrder {
            lock.lockSynchronization()
            agents.findById(AGENT_GUID)
            reconciliation.reconcileInitiatives(emptySet())
        }
        verify { updates wasNot Called }
    }

    @Test
    fun `new agent version allows detaching when crossgoal disappears`() {
        snapshot.crossgoal = null
        givenBoundAgent()
        every { lookup.findInitiativeId(null) } returns null

        assertThat(service.synchronizeByMetaAgentId(AGENT_GUID)).containsExactly(INITIATIVE_ID)

        verifyOrder {
            updates.releaseRelation(row)
            relations.flush()
            lookup.findInitiativeId(null)
            reconciliation.reconcileInitiatives(setOf(INITIATIVE_ID))
        }
    }

    @Test
    fun `EDAS refresh retains existing binding despite a different agent key`() {
        snapshot.crossgoal = "CROSSGOAL-2"
        givenBoundAgent()
        every { agents.findAllByModuleControlObjectId(CONTROL_GUID) } returns listOf(snapshot, snapshot)

        assertThat(service.synchronizeByControlObjectGuid(CONTROL_GUID)).containsExactly(INITIATIVE_ID)

        verify(exactly = 1) { updates.updateRelation(row, owner, snapshot, "CROSSGOAL-1") }
        verify(exactly = 0) { updates.releaseRelation(any()) }
    }

    @Test
    fun `new match creates an automatic relation before reconciliation`() {
        val keys = setOf("CROSSGOAL-1")
        every { lookup.findAgentsByKeys(keys) } returns listOf(AGENT_GUID)
        every { agents.findById(AGENT_GUID) } returns Optional.of(snapshot)
        every { relations.findAllByMetaAgentGuid(AGENT_GUID) } returns emptyList()
        every { lookup.findInitiativeId("CROSSGOAL-1") } returns INITIATIVE_ID
        every { initiatives.findByIdForUpdate(INITIATIVE_ID) } returns owner

        assertThat(service.synchronizeByCrossgoals(keys)).containsExactly(INITIATIVE_ID)

        verifyOrder {
            lock.lockSynchronization()
            updates.createAutomaticRelation(owner, snapshot, "CROSSGOAL-1")
            reconciliation.reconcileInitiatives(setOf(INITIATIVE_ID))
        }
    }

    @Test
    fun `initiative refresh includes current key and reconciles even without agents`() {
        every { relations.findActiveMetaAgentGuidsByInitiativeId(INITIATIVE_ID) } returns emptyList()
        every { lookup.resolveEffectiveCrossgoal(INITIATIVE_ID) } returns "CROSSGOAL-2"
        every { lookup.findAgentsByKeys(setOf("CROSSGOAL-1", "CROSSGOAL-2")) } returns emptyList()

        val result = service.synchronizeByInitiative(INITIATIVE_ID, setOf("CROSSGOAL-1"))

        assertThat(result).containsExactly(INITIATIVE_ID)
        verify(exactly = 1) { reconciliation.reconcileInitiatives(setOf(INITIATIVE_ID)) }
    }

    @Test
    fun `rejects duplicate active rows for one GUID`() {
        every { agents.findById(AGENT_GUID) } returns Optional.of(snapshot)
        every { relations.findAllByMetaAgentGuid(AGENT_GUID) } returns listOf(row, relation(id = 999L))

        assertThrows<IllegalStateException> { service.synchronizeByMetaAgentId(AGENT_GUID) }
        verify { updates wasNot Called }
    }

    @Test
    fun `affectedByAi delegates to agent lookup`() {
        every { affected.findByAgent(AGENT_GUID, null) } returns setOf(10L)

        assertThat(service.affectedByAi(AGENT_GUID, null)).containsExactly(10L)
    }

    @Test
    fun `affectedByEdas forwards both CI values`() {
        val keys = setOf("CI100", "CI200")
        every { affected.findByControlObject(CONTROL_GUID, keys) } returns setOf(20L)

        assertThat(service.affectedByEdas(CONTROL_GUID, keys)).containsExactly(20L)
    }

    @Test
    fun `affectedByInitiative forwards keys`() {
        val keys = setOf("CROSSGOAL-1")
        every { affected.findByInitiative(10L, keys) } returns setOf(10L, 20L)

        assertThat(service.affectedByInitiative(10L, keys)).containsExactlyInAnyOrder(10L, 20L)
    }

    @Test
    fun `resolves effective key through lookup`() {
        every { lookup.resolveEffectiveCrossgoal(10L) } returns "CROSSGOAL-1"

        assertThat(service.resolveEffectiveCrossgoal(10L)).isEqualTo("CROSSGOAL-1")
    }

    private fun givenBoundAgent() {
        every { agents.findById(AGENT_GUID) } returns Optional.of(snapshot)
        every { relations.findAllByMetaAgentGuid(AGENT_GUID) } returns listOf(row)
        every { initiatives.findByIdForUpdate(INITIATIVE_ID) } returns owner
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/MetaNsiLookupServiceTest.kt
package ru.sber.prm.service.meta

import io.mockk.*
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.meta.testdata.AI_AGENT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CONTROL_OBJECT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CRITICALITY_DIRECTORY
import ru.sber.prm.service.meta.testdata.SECOND_AGENT_GUID
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.controlObject
import ru.sber.prm.service.meta.testdata.nsiValue

/** Проверяет формирование составных ключей и отбор активных названий. */
internal class MetaNsiLookupServiceTest {

    private val repository = mockk<MetaNsiValueRepository>()
    private val service = MetaNsiLookupService(repository)

    @Test
    fun `skips database when codes are absent`() {
        val names = service.loadNsiNames(listOf(agent(status = null, criticality = null)), listOf(controlObject(status = null)))

        assertThat(names).isEmpty()
        verify(exactly = 0) { repository.findAllById(any()) }
    }

    @Test
    fun `loads distinct keys in one call and drops inactive values`() {
        val status = nsiValue(AI_AGENT_STATUS_DIRECTORY, "X", "Активен")
        val criticality = nsiValue(CRITICALITY_DIRECTORY, "X", "Высокая")
        val control = nsiValue(CONTROL_OBJECT_STATUS_DIRECTORY, "X", "Архив", isActive = false)
        val keys = setOf(requireNotNull(status.id), requireNotNull(criticality.id), requireNotNull(control.id))
        every { repository.findAllById(keys) } returns listOf(status, criticality, control)
        val first = agent(status = "X", criticality = "X")
        val second = agent(guid = SECOND_AGENT_GUID, status = "X", criticality = "X")

        val names = service.loadNsiNames(listOf(first, second), listOf(controlObject(status = "X")))

        assertThat(names).isEqualTo(mapOf(status.id to "Активен", criticality.id to "Высокая"))
        verify(exactly = 1) { repository.findAllById(any()) }
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/MetaSynchronizationWorkflowTest.kt
package ru.sber.prm.service.meta

import io.mockk.*
import java.util.Optional
import java.util.UUID
import org.assertj.core.api.Assertions.assertThat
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
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.synchronization.MetaAiObjectRelationService
import ru.sber.prm.service.meta.synchronization.MetaInitiativeLookupService
import ru.sber.prm.service.meta.synchronization.MetaLocalObjectReconciliationService

/** Проверяет синхронизацию и объединение связей без запуска Spring и PostgreSQL. */
internal class MetaSynchronizationWorkflowTest {

    private companion object {
        const val INITIATIVE_ID = 42L
        const val ORIGINAL_KEY = "CROSSGOAL-1"
        const val ORIGINAL_CI = "CI100"
    }

    private val agents = mockk<MetaAiAgentStateRepository>()
    private val edas = mockk<MetaControlObjectStateRepository>()
    private val relations = mockk<InitiativeMetaAiObjectRepository>()
    private val initiatives = mockk<AIAgentRepository>()
    private val jira = mockk<JiraIssueRepository>()
    private val lock = mockk<MetaSnapshotLockService>(relaxed = true)

    private val rows = mutableListOf<InitiativeMetaAiObjectEntity>()
    private val snapshots = mutableMapOf<UUID, MetaAiAgentStateEntity>()
    private val initiative = AIAgentEntity(disabled = false).apply { id = INITIATIVE_ID }
    private val moduleGuid = UUID.randomUUID()
    private var initiativeKey = ORIGINAL_KEY
    private var ci: String? = ORIGINAL_CI

    private val initiativeLookup = MetaInitiativeLookupService(agents, initiatives, jira)
    private val relationService = MetaAiObjectRelationService(relations, edas)
    private val service = MetaAiObjectSynchronizationService(
        metaAiAgentStateRepository = agents,
        initiativeMetaAiObjectRepository = relations,
        aiAgentRepository = initiatives,
        metaSnapshotLockService = lock,
        initiativeLookup = initiativeLookup,
        affectedInitiatives = MetaAffectedInitiativesService(agents, relations, initiativeLookup),
        relationService = relationService,
        reconciliationService = MetaLocalObjectReconciliationService(relations, agents, initiatives, relationService)
    )

    @BeforeEach
    fun setUp() {
        every { agents.findById(any()) } answers { Optional.ofNullable(snapshots[firstArg<UUID>()]) }
        every { agents.findAllByCrossgoal(any()) } answers {
            val key = firstArg<String>()
            snapshots.values.filter { it.crossgoal == key }
        }
        every { agents.findAllByModuleControlObjectId(moduleGuid) } answers {
            snapshots.values.filter { it.moduleControlObjectId == moduleGuid }
        }

        val controlObject = mockk<MetaControlObjectStateEntity>()
        every { controlObject.serviceDeskId } answers { ci }
        every { edas.findById(moduleGuid) } returns Optional.of(controlObject)

        justRun { relations.flush() }
        every { relations.findAllByMetaAgentGuid(any()) } answers {
            val guid = firstArg<UUID>()
            rows.filter { it.metaAgentGuid == guid }
        }
        every { relations.findActiveByInitiativeId(INITIATIVE_ID) } answers { activeRows() }
        every { relations.findActiveMetaAgentGuidsByInitiativeId(INITIATIVE_ID) } answers {
            activeRows().mapNotNull { it.metaAgentGuid }
        }
        every { relations.save(any<InitiativeMetaAiObjectEntity>()) } answers {
            firstArg<InitiativeMetaAiObjectEntity>().also { addRow(it) }
        }

        every { initiatives.findByIdForUpdate(INITIATIVE_ID) } returns initiative
        every { initiatives.findEnabledIdsByCrossgoalCandidate(any()) } answers {
            if (firstArg<String>() == initiativeKey) listOf(INITIATIVE_ID) else emptyList()
        }
        every { initiatives.findCrossgoalSourcesByIds(listOf(INITIATIVE_ID)) } returns listOf(
            mockk {
                every { initiativeId } returns INITIATIVE_ID
                every { agentJiraUrl } answers { initiativeKey }
            }
        )
        every { jira.findCrossgoalKeysByInitiativeIds(listOf(INITIATIVE_ID)) } returns emptyList()
        every { jira.findAgentIdsByCrossgoalKeys(any()) } returns emptyList()
    }

    @Test
    fun `second agent preserves both GUIDs and releases manual row then rebinds after ambiguity resolves`() {
        val local = createManualRow()
        val first = putAgent()

        service.synchronizeByMetaAgentId(first)

        assertThat(activeRows().single()).isSameAs(local)
        assertThat(local.metaAgentGuid).isEqualTo(first)

        val second = putAgent()
        service.synchronizeByMetaAgentId(second)

        assertReleased(local)
        assertThat(activeRows()).hasSize(3)
        val automatic = activeRows().filter { it.source == InitiativeMetaAiObjectSource.META_SYNC }
        assertThat(automatic.map { it.metaAgentGuid }).containsExactlyInAnyOrder(first, second)
        assertThat(automatic.map { it.ciSolution }).containsOnly(ORIGINAL_CI)

        putAgent(key = null, guid = second)
        service.synchronizeByMetaAgentId(second)

        assertThat(activeRows().single()).isSameAs(local)
        assertThat(local.metaAgentGuid).isEqualTo(first)
        assertThat(local.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
    }

    @Test
    fun `Jira key changes do not detach bound agent`() {
        val guid = putAgent()
        service.synchronizeByMetaAgentId(guid)
        val original = activeRows().single()

        initiativeKey = "CROSSGOAL-2"
        assertThat(service.resolveEffectiveCrossgoal(INITIATIVE_ID)).isEqualTo(initiativeKey)
        service.synchronizeByInitiative(INITIATIVE_ID, setOf(ORIGINAL_KEY, initiativeKey))
        assertThat(activeRows().single()).isSameAs(original)
        assertThat(original.metaAgentGuid).isEqualTo(guid)
        assertThat(original.crossgoal).isEqualTo(ORIGINAL_KEY)

        service.synchronizeByControlObjectGuid(moduleGuid)

        assertThat(activeRows().single()).isSameAs(original)
        assertThat(original.metaAgentGuid).isEqualTo(guid)
        assertThat(original.crossgoal).isEqualTo(ORIGINAL_KEY)
    }

    @Test
    fun `changing EDAS CI keeps original manual CI and preserves agent as separate row`() {
        val local = createManualRow()
        val guid = putAgent()
        service.synchronizeByMetaAgentId(guid)
        assertThat(local.metaAgentGuid).isEqualTo(guid)

        ci = "CI200"
        val affected = service.synchronizeByControlObjectGuid(moduleGuid)

        assertThat(affected).containsExactly(INITIATIVE_ID)
        assertReleased(local)
        assertThat(activeRows()).hasSize(2)
        val automatic = activeRows().single { it.metaAgentGuid == guid }
        assertThat(automatic.source).isEqualTo(InitiativeMetaAiObjectSource.META_SYNC)
        assertThat(automatic.ciSolution).isEqualTo("CI200")
        assertThat(automatic.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
    }

    @Test
    fun `missing EDAS CI leaves agent partial until CI appears`() {
        val local = createManualRow()
        ci = null
        val guid = putAgent()

        service.synchronizeByMetaAgentId(guid)

        val automatic = activeRows().single { it.metaAgentGuid == guid }
        assertThat(automatic.ciSolution).isNull()
        assertThat(automatic.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.PARTIAL)
        assertThat(local.metaAgentGuid).isNull()

        ci = ORIGINAL_CI
        service.synchronizeByControlObjectGuid(moduleGuid)

        assertThat(activeRows().single()).isSameAs(local)
        assertThat(local.metaAgentGuid).isEqualTo(guid)
        assertThat(local.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
        assertThat(automatic.isActive).isFalse()
        assertThat(automatic.metaAgentGuid).isNull()
    }

    @Test
    fun `repeated synchronization preserves timestamps and does not insert duplicates`() {
        val guid = putAgent()
        service.synchronizeByMetaAgentId(guid)
        val original = activeRows().single()
        val lastSyncAt = requireNotNull(original.lastSyncAt)
        val updatedAt = original.updatedAt

        service.synchronizeByMetaAgentId(guid)

        assertThat(activeRows().single()).isSameAs(original)
        assertThat(original.lastSyncAt).isEqualTo(lastSyncAt)
        assertThat(original.updatedAt).isEqualTo(updatedAt)
        verify(exactly = 1) { relations.save(any<InitiativeMetaAiObjectEntity>()) }
    }

    private fun activeRows() = rows.filter { it.isActive && it.initiative?.id == INITIATIVE_ID }

    private fun addRow(row: InitiativeMetaAiObjectEntity) {
        row.id = rows.size.toLong() + 1L
        rows.add(row)
    }

    private fun putAgent(key: String? = ORIGINAL_KEY, guid: UUID = UUID.randomUUID()): UUID {
        val agent = mockk<MetaAiAgentStateEntity>()
        every { agent.metaAgentGuid } returns guid
        every { agent.crossgoal } returns key
        every { agent.moduleControlObjectId } returns moduleGuid
        every { agent.name } returns "agent-$guid"
        every { agent.isAgent } returns true
        every { agent.gigausage } returns "GIGA"
        snapshots[guid] = agent
        return guid
    }

    private fun createManualRow() = InitiativeMetaAiObjectEntity(
        initiative = initiative,
        crossgoal = null,
        ciSolution = ORIGINAL_CI,
        manualCiSolution = ORIGINAL_CI,
        source = InitiativeMetaAiObjectSource.MANUAL,
        isActive = true,
        syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
    ).also { addRow(it) }

    private fun assertReleased(local: InitiativeMetaAiObjectEntity) {
        assertThat(local.isActive).isTrue()
        assertThat(local.source).isEqualTo(InitiativeMetaAiObjectSource.MANUAL)
        assertThat(local.ciSolution).isEqualTo(ORIGINAL_CI)
        assertThat(local.manualCiSolution).isEqualTo(ORIGINAL_CI)
        assertThat(local.metaAgentGuid).isNull()
        assertThat(local.crossgoal).isNull()
        assertThat(local.name).isNull()
        assertThat(local.lastSyncAt).isNull()
        assertThat(local.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC)
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/synchronization/MetaAffectedInitiativesServiceTest.kt
package ru.sber.prm.service.meta.synchronization

import io.mockk.*
import java.util.Optional
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.CsvSource
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.testdata.AGENT_GUID
import ru.sber.prm.service.meta.testdata.AI_AGENT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CONTROL_GUID
import ru.sber.prm.service.meta.testdata.CONTROL_OBJECT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CRITICALITY_DIRECTORY
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.initiative

/** Проверяет поиск затронутых инициатив по агенту, EDAS, CROSSGOAL и НСИ. */
internal class MetaAffectedInitiativesServiceTest {

    private val agents = mockk<MetaAiAgentStateRepository>()
    private val initiativeMetaAiObjectRepository = mockk<InitiativeMetaAiObjectRepository>(relaxUnitFun = true)
    private val lookup = mockk<MetaInitiativeLookupService>()
    private val service = MetaAffectedInitiativesService(agents, initiativeMetaAiObjectRepository, lookup)

    @Test
    fun `combines existing links with new candidates`() {
        every { initiativeMetaAiObjectRepository.findInitiativeIdsByMetaAgentGuid(AGENT_GUID) } returns listOf(10L)
        every { lookup.findInitiativeCandidates("CROSSGOAL-2") } returns listOf(10L, 20L)

        assertThat(service.findByAgent(AGENT_GUID, "CROSSGOAL-2")).containsExactlyInAnyOrder(10L, 20L)
    }

    @Test
    fun `includes standalone rows for previous and current CI`() {
        val keys = setOf("CI100", "CI200")
        every { agents.findAllByModuleControlObjectId(CONTROL_GUID) } returns emptyList()
        every { initiativeMetaAiObjectRepository.findActiveLocalInitiativeIdsByCiSolutions(keys) } returns listOf(10L, 20L)

        assertThat(service.findByControlObject(CONTROL_GUID, keys)).containsExactlyInAnyOrder(10L, 20L)
    }

    @Test
    fun `keeps initiative when linked snapshot is absent`() {
        every { initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(10L) } returns listOf(AGENT_GUID)
        every { lookup.resolveEffectiveCrossgoal(10L) } returns "CROSSGOAL-2"
        every { lookup.findAgentsByKeys(setOf("CROSSGOAL-1", "CROSSGOAL-2")) } returns listOf(AGENT_GUID)
        every { agents.findById(AGENT_GUID) } returns Optional.empty()

        assertThat(service.findByInitiative(10L, setOf("CROSSGOAL-1"))).containsExactly(10L)
        verify(exactly = 1) { agents.findById(AGENT_GUID) }
    }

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

        val affected = service.findByNsiValue(directory, "VALUE")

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
        val affected = service.findByNsiValue("unknown_directory", "VALUE")

        assertThat(affected).isEmpty()
        verify(exactly = 0) { initiativeMetaAiObjectRepository.flush() }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findActiveInitiativeIdsByNsiValue(any(), any()) }
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/synchronization/MetaAiObjectRelationServiceTest.kt
package ru.sber.prm.service.meta.synchronization

import io.mockk.*
import java.util.Optional
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.service.meta.testdata.AGENT_GUID
import ru.sber.prm.service.meta.testdata.CI_SOLUTION
import ru.sber.prm.service.meta.testdata.CONTROL_GUID
import ru.sber.prm.service.meta.testdata.PREVIOUS_SYNC_AT
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.controlObject
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.meta.testdata.relation

/** Проверяет освобождение связей, восстановление КЭ и обновление проекции. */
internal class MetaAiObjectRelationServiceTest {

    private val relations = mockk<InitiativeMetaAiObjectRepository>()
    private val edas = mockk<MetaControlObjectStateRepository>()
    private val service = MetaAiObjectRelationService(relations, edas)

    @Test
    fun `releasing local row restores manual CI and clears META fields`() {
        val local = relation(metaAgentGuid = null).apply {
            metaAgentGuid = AGENT_GUID
            ciSolution = "CI200"
            name = "Агент"
            lastSyncAt = PREVIOUS_SYNC_AT
        }

        service.releaseRelation(local)

        assertThat(local.ciSolution).isEqualTo(CI_SOLUTION)
        assertThat(local.metaAgentGuid).isNull()
        assertThat(local.name).isNull()
        assertThat(local.lastSyncAt).isNull()
        assertThat(local.isActive).isTrue()
        assertThat(local.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.PENDING_SYNC)
    }

    @Test
    fun `released automatic row retains GUID for reuse`() {
        val row = relation()
        service.releaseRelation(row)

        assertThat(row.isActive).isFalse()
        assertThat(row.metaAgentGuid).isEqualTo(AGENT_GUID)
        assertThat(row.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META)
        every { relations.findAllByMetaAgentGuid(AGENT_GUID) } returns listOf(row)
        every { edas.findById(CONTROL_GUID) } returns Optional.of(controlObject())

        service.createAutomaticRelation(initiative(), agent(), "CROSSGOAL-1")

        assertThat(row.isActive).isTrue()
        assertThat(row.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.SYNCED)
        assertThat(row.metaLink).isNull()
        verify(exactly = 0) { relations.save(any<InitiativeMetaAiObjectEntity>()) }
    }

    @Test
    fun `merged automatic row frees GUID and CI`() {
        val row = relation().apply { lastSyncAt = PREVIOUS_SYNC_AT }

        service.deactivateMergedRelation(row)

        assertThat(row.isActive).isFalse()
        assertThat(row.metaAgentGuid).isNull()
        assertThat(row.ciSolution).isNull()
        assertThat(row.lastSyncAt).isNull()
    }

    @Test
    fun `agent without EDAS module remains partial`() {
        val row = relation()

        service.updateRelation(row, initiative(), agent(moduleControlObjectId = null), "CROSSGOAL-1")

        assertThat(row.syncStatus).isEqualTo(InitiativeMetaAiObjectSyncStatus.PARTIAL)
        assertThat(row.ciSolution).isNull()
        verify(exactly = 0) { edas.findById(any()) }
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/synchronization/MetaInitiativeLookupServiceTest.kt
package ru.sber.prm.service.meta.synchronization

import io.mockk.*
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.testdata.AGENT_GUID
import ru.sber.prm.service.meta.testdata.SECOND_AGENT_GUID
import ru.sber.prm.service.meta.testdata.agent

/** Проверяет поиск по полному ключу и устранение дубликатов. */
internal class MetaInitiativeLookupServiceTest {

    private val agents = mockk<MetaAiAgentStateRepository>()
    private val initiatives = mockk<AIAgentRepository>()
    private val jira = mockk<JiraIssueRepository>()
    private val service = MetaInitiativeLookupService(agents, initiatives, jira)

    @Test
    fun `null key does not trigger a search`() {
        assertThat(service.findInitiativeId(null)).isNull()
        verify { listOf(agents, initiatives, jira) wasNot Called }
    }

    @Test
    fun `returns sorted unique agent identifiers`() {
        val first = agent()
        every { agents.findAllByCrossgoal("CROSSGOAL-1") } returns listOf(agent(guid = SECOND_AGENT_GUID), first, first)

        val guids = service.findAgentsByKeys(setOf("CROSSGOAL-1"))

        assertThat(guids).containsExactly(AGENT_GUID, SECOND_AGENT_GUID)
    }

    @Test
    fun `rejects ambiguous matches after validating exact keys`() {
        val key = "CROSSGOAL-1"
        every { jira.findAgentIdsByCrossgoalKeys(setOf(key)) } returns emptyList()
        every { initiatives.findEnabledIdsByCrossgoalCandidate(key) } returns listOf(10L, 20L)
        every { jira.findCrossgoalKeysByInitiativeIds(any()) } returns emptyList()
        every { initiatives.findCrossgoalSourcesByIds(any()) } returns listOf(mockk { every { agentJiraUrl } returns key })

        assertThat(service.findInitiativeCandidates(key)).containsExactlyInAnyOrder(10L, 20L)
        assertThat(service.findInitiativeId(key)).isNull()
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/synchronization/MetaLocalObjectReconciliationServiceTest.kt
package ru.sber.prm.service.meta.synchronization

import io.mockk.*
import java.util.Optional
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.service.meta.testdata.AGENT_GUID
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.SECOND_AGENT_GUID
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.meta.testdata.relation

/** Проверяет порядок блокировок и объединение только однозначных совпадений. */
internal class MetaLocalObjectReconciliationServiceTest {

    private val relations = mockk<InitiativeMetaAiObjectRepository>(relaxUnitFun = true)
    private val agents = mockk<MetaAiAgentStateRepository>()
    private val initiatives = mockk<AIAgentRepository>()
    private val updates = mockk<MetaAiObjectRelationService>(relaxUnitFun = true)
    private val service = MetaLocalObjectReconciliationService(relations, agents, initiatives, updates)
    private val owner = initiative()
    private val local = relation(id = 100L, initiative = owner, metaAgentGuid = null)
    private val automatic = relation(initiative = owner)

    @BeforeEach
    fun setUp() {
        every { initiatives.findByIdForUpdate(INITIATIVE_ID) } returns owner
    }

    @Test
    fun `locks in ascending order and skips missing initiatives`() {
        every { initiatives.findByIdForUpdate(20L) } returns null
        every { relations.findActiveByInitiativeId(INITIATIVE_ID) } returns emptyList()

        service.reconcileInitiatives(linkedSetOf(20L, INITIATIVE_ID))

        verifyOrder {
            initiatives.findByIdForUpdate(INITIATIVE_ID)
            initiatives.findByIdForUpdate(20L)
        }
        verify(exactly = 0) { relations.findActiveByInitiativeId(20L) }
    }

    @Test
    fun `flushes released GUID before updating local row`() {
        val snapshot = agent()
        every { relations.findActiveByInitiativeId(INITIATIVE_ID) } returns listOf(local, automatic)
        every { agents.findById(AGENT_GUID) } returns Optional.of(snapshot)

        service.reconcileInitiatives(setOf(INITIATIVE_ID))

        verifyOrder {
            updates.deactivateMergedRelation(automatic)
            relations.flush()
            updates.updateRelation(local, owner, snapshot, "CROSSGOAL-1")
            relations.flush()
        }
    }

    @Test
    fun `two candidates with the same CI cannot bind to a free row`() {
        val other = relation(id = 101L, metaAgentGuid = SECOND_AGENT_GUID)
        every { relations.findActiveByInitiativeId(INITIATIVE_ID) } returns listOf(local, automatic, other)

        service.reconcileInitiatives(setOf(INITIATIVE_ID))

        verify { updates wasNot Called }
        verify(exactly = 0) { agents.findById(any()) }
    }

    @Test
    fun `releases invalid binding before recreating automatic row`() {
        val snapshot = agent()
        local.metaAgentGuid = AGENT_GUID
        local.crossgoal = "CROSSGOAL-1"
        local.ciSolution = "CI200"
        every { agents.findById(AGENT_GUID) } returns Optional.of(snapshot)
        every { relations.findActiveByInitiativeId(INITIATIVE_ID) } returns listOf(local) andThen emptyList()

        service.reconcileInitiatives(setOf(INITIATIVE_ID))

        verifyOrder {
            updates.releaseRelation(local)
            relations.flush()
            updates.createAutomaticRelation(owner, snapshot, "CROSSGOAL-1")
            relations.findActiveByInitiativeId(INITIATIVE_ID)
        }
    }
}

// src/test/kotlin/ru/sber/prm/service/meta/testdata/MetaTestData.kt
package ru.sber.prm.service.meta.testdata

import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.UUID
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import tools.jackson.databind.JsonNode
import tools.jackson.module.kotlin.jacksonObjectMapper

internal const val INITIATIVE_ID = 10L
internal const val AI_AGENT_STATUS_DIRECTORY = "ai_agent_status"
internal const val CRITICALITY_DIRECTORY = "as_criticality_type"
internal const val CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"
internal val AGENT_GUID: UUID = UUID.fromString("11111111-1111-1111-1111-111111111111")
internal val CONTROL_GUID: UUID = UUID.fromString("22222222-2222-2222-2222-222222222222")
internal val CAFO_GUID: UUID = UUID.fromString("33333333-3333-3333-3333-333333333333")

internal val PILOT_DATE: OffsetDateTime = OffsetDateTime.of(2026, 5, 1, 0, 0, 0, 0, ZoneOffset.UTC)
internal val PRODUCTION_DATE: OffsetDateTime = OffsetDateTime.of(2026, 9, 1, 0, 0, 0, 0, ZoneOffset.UTC)

internal val SECOND_AGENT_GUID: UUID = UUID.fromString("44444444-4444-4444-4444-444444444444")
internal val PROCESS_GUID: UUID = UUID.fromString("55555555-5555-5555-5555-555555555555")
internal val PREVIOUS_SYNC_AT: OffsetDateTime = OffsetDateTime.of(2026, 11, 19, 12, 0, 0, 0, ZoneOffset.UTC)

internal const val OBJECT_ID = 512L
internal const val CI_SOLUTION = "CI12345678"

internal val mapper = jacksonObjectMapper()

internal fun relation(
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
        manualCiSolution = if (metaAgentGuid == null) ciSolution else null,
        source = if (metaAgentGuid == null) InitiativeMetaAiObjectSource.MANUAL else InitiativeMetaAiObjectSource.META_SYNC,
        isActive = true,
        metaAgentGuid = metaAgentGuid,
        syncStatus = syncStatus
    ).apply { this.id = id }

internal fun agent(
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

internal fun controlObject(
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

internal fun nsiValue(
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

internal fun initiative(id: Long = INITIATIVE_ID, disabled: Boolean? = false): AIAgentEntity =
    AIAgentEntity(disabled = disabled).apply { this.id = id }

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/MetaAiObjectsHistoryServiceTest.kt
package ru.sber.prm.service.metaaiobjects

import io.mockk.*
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import org.springframework.data.domain.Page
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectHistoryResponse
import ru.sber.prm.service.meta.synchronization.MetaAffectedInitiativesService
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectHistoryReader
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectHistoryWriter
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService

/** Проверяет передачу параметров и результатов пяти операций истории. */
internal class MetaAiObjectsHistoryServiceTest {

    private val reader = mockk<MetaAiObjectHistoryReader>()
    private val writer = mockk<MetaAiObjectHistoryWriter>()
    private val state = mockk<MetaAiObjectVisibleStateService>()
    private val affected = mockk<MetaAffectedInitiativesService>()
    private val service = MetaAiObjectsHistoryService(reader, writer, state, affected)

    @Test
    fun `getHistory returns the requested page from reader`() {
        val page = Page.empty<MetaAiObjectHistoryResponse>()
        every { reader.getHistory(10L, 2, 15) } returns page

        assertThat(service.getHistory(10L, 2, 15)).isSameAs(page)
        verify(exactly = 1) { reader.getHistory(10L, 2, 15) }
    }

    @Test
    fun `captureVisibleState returns snapshot for requested initiatives`() {
        val ids = setOf(10L, 20L)
        val snapshot = mapOf(1L to mockk<VisibleObject>())
        every { state.captureVisibleState(ids) } returns snapshot

        assertThat(service.captureVisibleState(ids)).isSameAs(snapshot)
        verify(exactly = 1) { state.captureVisibleState(ids) }
    }

    @Test
    fun `affectedByNsi passes directory and code to lookup`() {
        every { affected.findByNsiValue("as_status_type", "ACTIVE") } returns setOf(42L)

        assertThat(service.affectedByNsi("as_status_type", "ACTIVE")).containsExactly(42L)
        verify(exactly = 1) { affected.findByNsiValue("as_status_type", "ACTIVE") }
    }

    @Test
    fun `writeMetaSyncEvents forwards snapshot and returns event count`() {
        val before = mapOf(1L to mockk<VisibleObject>())
        val ids = setOf(10L, 20L)
        every { writer.writeMetaSyncEvents(before, ids) } returns 1

        assertThat(service.writeMetaSyncEvents(before, ids)).isEqualTo(1)
        verify(exactly = 1) { writer.writeMetaSyncEvents(before, ids) }
    }

    @Test
    fun `writeManualEvent passes initiative count and editor to writer`() {
        justRun { writer.writeManualEvent(10L, 3, "42") }

        service.writeManualEvent(10L, 3, "42")

        verify(exactly = 1) { writer.writeManualEvent(10L, 3, "42") }
    }
}

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectChangeCalculatorTest.kt
package ru.sber.prm.service.metaaiobjects.history

import io.mockk.*
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject

/** Проверяет группировку изменений по инициативам и идентификаторам объектов. */
internal class MetaAiObjectChangeCalculatorTest {

    private val calculator = MetaAiObjectChangeCalculator
    private val original = VisibleObject(10L, 1L, mockk())

    @Test
    fun `identical objects produce no changes`() {
        assertThat(calculator.calculateChanges(mapOf(1L to original), mapOf(1L to original.copy()))).isEmpty()
    }

    @Test
    fun `transfer affects both initiatives`() {
        val moved = original.copy(initiativeId = 20L)

        val changes = calculator.calculateChanges(mapOf(1L to original), mapOf(1L to moved))

        assertThat(changes).isEqualTo(mapOf(10L to setOf(1L), 20L to setOf(1L)))
    }

    @Test
    fun `counts inserted removed and modified rows once each`() {
        val before = mapOf(1L to original, 2L to original.copy(objectId = 2L))
        val after = mapOf(1L to original.copy(data = mockk()), 3L to original.copy(objectId = 3L))

        assertThat(calculator.calculateChanges(before, after)).isEqualTo(mapOf(10L to setOf(1L, 2L, 3L)))
    }
}

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectHistoryReaderTest.kt
package ru.sber.prm.service.metaaiobjects.history

import io.mockk.*
import java.time.LocalDateTime
import java.util.Optional
import java.util.stream.Stream
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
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
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.service.auth.UserAccountService
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.utils.Metadata.ErrorMessages.INITIATIVE_NOT_FOUND
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue

/** Проверяет параметры запроса, чтение истории и отображение редактора. */
internal class MetaAiObjectHistoryReaderTest {

    private companion object {
        const val PAGE = 0
        const val SIZE = 20
        val EVENT_AT: LocalDateTime = LocalDateTime.of(2026, 11, 20, 12, 30)

        val SORT: Sort = Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id"))

        @JvmStatic
        fun invalidParameters(): Stream<Arguments> = Stream.of(
            Arguments.of(0L, 0, 20),
            Arguments.of(-1L, 0, 20),
            Arguments.of(INITIATIVE_ID, -1, 20),
            Arguments.of(INITIATIVE_ID, 0, 0),
            Arguments.of(INITIATIVE_ID, 0, 101)
        )
    }

    private val aiAgentRepository = mockk<AIAgentRepository>()
    private val historyRepository = mockk<InitiativeAiObjectHistoryRepository>()
    private val userAccountService = mockk<UserAccountService>()
    private val messageProvider = mockk<MessageProvider>()
    private val service = MetaAiObjectHistoryReader(aiAgentRepository, historyRepository, userAccountService, messageProvider)

    @BeforeEach
    fun setUp() {
        every { messageProvider[any()] } returns "Сообщение"
        every { userAccountService.getUsersByIds(any()) } returns emptyMap()
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.of(initiative())
    }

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

    private fun givenHistory(vararg events: InitiativeAiObjectHistoryEntity) {
        every { historyRepository.findByInitiativeId(eq(INITIATIVE_ID), any()) } returns
                PageImpl(events.toList())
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

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectHistoryWriterTest.kt
package ru.sber.prm.service.metaaiobjects.history

import io.mockk.*
import java.util.NoSuchElementException
import java.util.Optional
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.CsvSource
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.OBJECT_ID
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.meta.testdata.relation
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService.VisibleObject

/** Проверяет запись ручных и автоматических событий по готовым снимкам. */
internal class MetaAiObjectHistoryWriterTest {

    private val aiAgentRepository = mockk<AIAgentRepository>()
    private val historyRepository = mockk<InitiativeAiObjectHistoryRepository>()
    private val initiativeMetaAiObjectRepository = mockk<InitiativeMetaAiObjectRepository>()
    private val state = mockk<MetaAiObjectVisibleStateService>()
    private val service = MetaAiObjectHistoryWriter(aiAgentRepository, historyRepository, initiativeMetaAiObjectRepository, state)

    @BeforeEach
    fun prepareInitiative() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.of(initiative())
    }

    @Test
    fun `records removed object without reloading it`() {
        val before = mapOf(OBJECT_ID to VisibleObject(INITIATIVE_ID, OBJECT_ID, mockk()))
        val ids = setOf(INITIATIVE_ID)
        every { state.captureVisibleState(ids) } returns emptyMap()
        val events = captureHistoryEvents()

        assertThat(service.writeMetaSyncEvents(before, ids)).isEqualTo(1)

        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
    }

    @Test
    fun `updates only active bound rows returned by repository`() {
        val rows = listOf(relation(), relation(id = 513L, metaAgentGuid = null), relation(id = 514L).apply { isActive = false })
        val snapshot = rows.associate { it.id to VisibleObject(INITIATIVE_ID, it.id, mockk()) }
        every { state.captureVisibleState(setOf(INITIATIVE_ID)) } returns snapshot
        every { initiativeMetaAiObjectRepository.findAllById(snapshot.keys) } returns rows.toMutableList()
        val events = captureHistoryEvents()

        service.writeMetaSyncEvents(emptyMap(), setOf(INITIATIVE_ID))

        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 3)
        assertThat(rows[0].lastSyncAt).isNotNull()
        assertThat(rows[1].lastSyncAt).isNull()
        assertThat(rows[2].lastSyncAt).isNull()
    }

    @ParameterizedTest
    @CsvSource("0", "-1")
    fun `should not write manual event for nonpositive changed objects count`(changedObjectsCount: Int) {
        service.writeManualEvent(INITIATIVE_ID, changedObjectsCount, "42")

        verify(exactly = 0) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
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
        verify(exactly = 1) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
    }

    @Test
    fun `should fail when initiative of manual event is absent`() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.empty()

        assertThrows<NoSuchElementException> {
            service.writeManualEvent(INITIATIVE_ID, 1, "42")
        }

        verify(exactly = 0) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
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
}

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectVisibleStateMapperTest.kt
package ru.sber.prm.service.metaaiobjects.history

import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.controlObject
import ru.sber.prm.service.meta.testdata.mapper
import ru.sber.prm.service.meta.testdata.relation

/** Проверяет выбор релиза, названия системы и обработку JSON null. */
internal class MetaAiObjectVisibleStateMapperTest {

    @Test
    fun `should return empty release when both release names are absent`() {
        val controlObject = controlObject(
            releaseNameProduction = null,
            releaseUrlProduction = null,
            releaseNameTrial = "",
            releaseUrlTrial = null
        )

        val data = MetaAiObjectVisibleStateMapper.toVisibleObject(relation(), agent(), controlObject, emptyMap()).data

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

        val data = MetaAiObjectVisibleStateMapper.toVisibleObject(relation(), agent(), controlObject, emptyMap()).data

        assertThat(data.releaseName).isEqualTo("Trial 1.0")
        assertThat(data.releaseUrl).isEqualTo("https://release/trial")
    }

    @Test
    fun `should fall back to full name when control object has no short name`() {
        val controlObject = controlObject(
            shortName = "",
            fullName = "Полное наименование системы"
        )

        val data = MetaAiObjectVisibleStateMapper.toVisibleObject(relation(), agent(), controlObject, emptyMap()).data

        assertThat(data.controlName).isEqualTo("Полное наименование системы")
    }

    @Test
    fun `should treat json null process as empty`() {
        val agent = agent(process = mapper.readTree("null"))

        val data = MetaAiObjectVisibleStateMapper.toVisibleObject(relation(), agent, controlObject(), emptyMap()).data

        assertThat(data.process).isNull()
    }
}

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaAiObjectVisibleStateServiceTest.kt
package ru.sber.prm.service.metaaiobjects.history

import io.mockk.*
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.Test
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.service.meta.testdata.AGENT_GUID
import ru.sber.prm.service.meta.testdata.AI_AGENT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CAFO_GUID
import ru.sber.prm.service.meta.testdata.CI_SOLUTION
import ru.sber.prm.service.meta.testdata.CONTROL_GUID
import ru.sber.prm.service.meta.testdata.CONTROL_OBJECT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CRITICALITY_DIRECTORY
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.OBJECT_ID
import ru.sber.prm.service.meta.testdata.PILOT_DATE
import ru.sber.prm.service.meta.testdata.PROCESS_GUID
import ru.sber.prm.service.meta.testdata.PRODUCTION_DATE
import ru.sber.prm.service.meta.testdata.SECOND_AGENT_GUID
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.controlObject
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.meta.testdata.nsiValue
import ru.sber.prm.service.meta.testdata.relation
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService

/** Проверяет пакетную загрузку и выбор объекта EDAS. */
internal class MetaAiObjectVisibleStateServiceTest : VisibleStateFixture() {

    @Test
    fun `should return empty snapshot when initiative ids are empty`() {
        val snapshot = state.captureVisibleState(emptySet())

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

        val snapshot = state.captureVisibleState(setOf(INITIATIVE_ID))

        assertThat(snapshot).isEmpty()
        verify(exactly = 0) { metaAiAgentStateRepository.findAllById(any()) }
        verify(exactly = 0) { metaControlObjectStateRepository.findAllById(any()) }
        verify(exactly = 0) { metaNsiValueRepository.findAllById(any()) }
    }

    @Test
    fun `should flush repository before building snapshot`() {
        givenRelations()

        state.captureVisibleState(setOf(INITIATIVE_ID))

        verify(exactly = 1) { initiativeMetaAiObjectRepository.flush() }
        verifyOrder {
            initiativeMetaAiObjectRepository.flush()
            initiativeMetaAiObjectRepository.findActiveByInitiativeIds(setOf(INITIATIVE_ID))
        }
    }

    @Test
    fun `should build snapshot of meta bound agent with edas control object and nsi names`() {
        givenMetaBoundSnapshot()

        val snapshot = state.captureVisibleState(setOf(INITIATIVE_ID))

        assertThat(snapshot.keys).containsExactly(OBJECT_ID)
        assertThat(snapshot[OBJECT_ID]!!.initiativeId).isEqualTo(INITIATIVE_ID)
        assertThat(snapshot[OBJECT_ID]!!.objectId).isEqualTo(OBJECT_ID)
        assertThat(snapshot[OBJECT_ID]!!.data).isEqualTo(
            MetaAiObjectsHistoryService.VisibleData(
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
    fun `should ignore inactive nsi values`() {
        val agent = agent()
        givenRelations(relation())
        givenMetaAgents(agent)
        givenControlObjectsByGuid()
        givenNsiValues(
            nsiValue(AI_AGENT_STATUS_DIRECTORY, "ACTIVE", name = "Действует", isActive = false),
            nsiValue(CRITICALITY_DIRECTORY, "HIGH", name = "Высокая", isActive = true)
        )

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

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

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isEqualTo(CONTROL_GUID)
        assertThat(data.agentStatusName).isNull()
        assertThat(data.criticalityName).isNull()
        assertThat(data.controlStatusName).isNull()
        verify(exactly = 0) { metaNsiValueRepository.findAllById(any()) }
    }

    @Test
    fun `should keep local ci when neither agent nor control object exists`() {
        givenRelations(relation(metaAgentGuid = null, ciSolution = CI_SOLUTION))
        givenControlObjectsByGuid()
        givenLocalControlObjects()

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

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

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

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

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isNull()
        assertThat(data.controlName).isNull()
    }

    @Test
    fun `should not resolve control object by service desk id for meta bound relation`() {
        givenRelations(relation(syncStatus = InitiativeMetaAiObjectSyncStatus.PARTIAL))
        givenMetaAgents(agent(moduleControlObjectId = null))
        givenLocalControlObjects(controlObject())

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.controlGuid).isNull()
        verify(exactly = 0) { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) }
    }

    @Test
    fun `should not resolve control object when meta agent is missing`() {
        givenRelations(relation())
        givenMetaAgents()

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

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

        val snapshot = state.captureVisibleState(setOf(INITIATIVE_ID))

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

        val data = state.captureVisibleState(setOf(INITIATIVE_ID)).getValue(OBJECT_ID).data

        assertThat(data.agentStatusName).isEqualTo("Статус агента")
        assertThat(data.criticalityName).isEqualTo("Критичность")
        assertThat(data.controlStatusName).isEqualTo("Статус ОУ")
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
}

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/MetaHistoryWorkflowTest.kt
package ru.sber.prm.service.metaaiobjects.history

import io.mockk.*
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.Optional
import org.assertj.core.api.Assertions.assertThat
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.service.meta.testdata.AI_AGENT_STATUS_DIRECTORY
import ru.sber.prm.service.meta.testdata.CONTROL_GUID
import ru.sber.prm.service.meta.testdata.INITIATIVE_ID
import ru.sber.prm.service.meta.testdata.OBJECT_ID
import ru.sber.prm.service.meta.testdata.PILOT_DATE
import ru.sber.prm.service.meta.testdata.PREVIOUS_SYNC_AT
import ru.sber.prm.service.meta.testdata.PRODUCTION_DATE
import ru.sber.prm.service.meta.testdata.SECOND_AGENT_GUID
import ru.sber.prm.service.meta.testdata.agent
import ru.sber.prm.service.meta.testdata.controlObject
import ru.sber.prm.service.meta.testdata.initiative
import ru.sber.prm.service.meta.testdata.mapper
import ru.sber.prm.service.meta.testdata.nsiValue
import ru.sber.prm.service.meta.testdata.relation

/** Проверяет запись истории при изменении данных META, EDAS и НСИ. */
internal class MetaHistoryWorkflowTest : VisibleStateFixture() {

    private val aiAgentRepository = mockk<AIAgentRepository>()
    private val historyRepository = mockk<InitiativeAiObjectHistoryRepository>()
    private val service = MetaAiObjectHistoryWriter(aiAgentRepository, historyRepository, initiativeMetaAiObjectRepository, state)

    @BeforeEach
    fun prepareInitiative() {
        every { aiAgentRepository.findById(INITIATIVE_ID) } returns Optional.of(initiative())
    }

    @Test
    fun `should not write history when visible state is not changed`() {
        val linkedObject = relation().apply { lastSyncAt = PREVIOUS_SYNC_AT }
        givenRelations(linkedObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
        assertThat(before.keys).containsExactly(OBJECT_ID)

        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isZero()
        assertThat(linkedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        verify(exactly = 0) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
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
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))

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
        verify(exactly = 0) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
    }

    @Test
    fun `should write one meta sync event for changed initiative`() {
        val linkedObject = relation(name = "Старое имя")
        givenRelations(linkedObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        linkedObject.name = "Новое имя"
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        // Исходный снимок не должен измениться вместе с JPA-сущностью.
        assertThat(before.getValue(OBJECT_ID).data.name).isEqualTo("Старое имя")
        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        assertThat(linkedObject.lastSyncAt).isNotNull()
        verify(exactly = 1) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
        verify(exactly = 1) { initiativeMetaAiObjectRepository.findAllById(setOf(OBJECT_ID)) }
    }

    @Test
    fun `should count created and disappeared objects as changed`() {
        val removedObject = relation(id = 777L)
        givenRelations(removedObject)
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject())
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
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
        val before = state.captureVisibleState(affectedInitiativeIds)
        givenRelations(relation(initiative = initiative(INITIATIVE_ID)))
        val events = captureHistoryEvents()

        val created = service.writeMetaSyncEvents(before, affectedInitiativeIds)

        assertThat(created).isEqualTo(2)
        assertThat(events).hasSize(2)
        assertMetaSyncEvent(events.single { it.initiative?.id == previousInitiativeId }, previousInitiativeId, 1)
        assertMetaSyncEvent(events.single { it.initiative?.id == INITIATIVE_ID }, INITIATIVE_ID, 1)
        verify(exactly = 2) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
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
        val before = state.captureVisibleState(affectedInitiativeIds)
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
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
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
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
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
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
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
        val before = state.captureVisibleState(setOf(INITIATIVE_ID))
        val events = captureHistoryEvents()

        removedObject.isActive = false
        val created = service.writeMetaSyncEvents(before, setOf(INITIATIVE_ID))

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        assertThat(retainedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        assertThat(removedObject.lastSyncAt).isEqualTo(PREVIOUS_SYNC_AT)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.findAllById(any()) }
        verify(exactly = 1) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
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

        val beforeArrival = state.captureVisibleState(initiativeIds)
        assertThat(beforeArrival.getValue(OBJECT_ID).data.agentStatusName).isNull()
        val status = nsiValue(AI_AGENT_STATUS_DIRECTORY, "ACTIVE", "Действует")
        givenNsiValues(status)
        assertThat(service.writeMetaSyncEvents(beforeArrival, initiativeIds)).isEqualTo(1)

        val beforeRename = state.captureVisibleState(initiativeIds)
        assertThat(beforeRename.getValue(OBJECT_ID).data.agentStatusName).isEqualTo("Действует")
        status.name = "Активен"
        assertThat(service.writeMetaSyncEvents(beforeRename, initiativeIds)).isEqualTo(1)
        assertThat(beforeRename.getValue(OBJECT_ID).data.agentStatusName).isEqualTo("Действует")

        val beforeDeletion = state.captureVisibleState(initiativeIds)
        assertThat(beforeDeletion.getValue(OBJECT_ID).data.agentStatusName).isEqualTo("Активен")
        status.isActive = false
        assertThat(service.writeMetaSyncEvents(beforeDeletion, initiativeIds)).isEqualTo(1)

        val afterDeletion = state.captureVisibleState(initiativeIds).getValue(OBJECT_ID).data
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
        val before = state.captureVisibleState(initiativeIds)
        assertThat(before.getValue(OBJECT_ID).data.controlGuid).isNull()
        givenLocalControlObjects(controlObject())
        val events = captureHistoryEvents()

        val created = service.writeMetaSyncEvents(before, initiativeIds)

        assertThat(created).isEqualTo(1)
        assertMetaSyncEvent(events.single(), INITIATIVE_ID, 1)
        assertThat(localObject.lastSyncAt).isNull()
        assertThat(state.captureVisibleState(initiativeIds).getValue(OBJECT_ID).data.controlGuid)
            .isEqualTo(CONTROL_GUID)
    }

    @Test
    fun `should not write history for equivalent edas dates with another offset`() {
        val controlObject = controlObject()
        givenRelations(relation())
        givenMetaAgents(agent())
        givenControlObjectsByGuid(controlObject)
        val initiativeIds = setOf(INITIATIVE_ID)
        val before = state.captureVisibleState(initiativeIds)

        controlObject.releasedInPilotOperationDate = PILOT_DATE.withOffsetSameInstant(ZoneOffset.ofHours(3))
        controlObject.releasedInProductionOperationDate = PRODUCTION_DATE.withOffsetSameInstant(ZoneOffset.ofHours(-4))
        val created = service.writeMetaSyncEvents(before, initiativeIds)

        assertThat(created).isZero()
        verify(exactly = 0) { historyRepository.save(any<InitiativeAiObjectHistoryEntity>()) }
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
        val before = state.captureVisibleState(initiativeIds)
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
}

// src/test/kotlin/ru/sber/prm/service/metaaiobjects/history/VisibleStateFixture.kt
package ru.sber.prm.service.metaaiobjects.history

import io.mockk.*
import java.util.UUID
import org.junit.jupiter.api.BeforeEach
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.service.meta.MetaNsiLookupService

/** Общие заглушки пакетного чтения снимка для тестов истории. */
internal abstract class VisibleStateFixture {
    protected val initiativeMetaAiObjectRepository = mockk<InitiativeMetaAiObjectRepository>()
    protected val metaAiAgentStateRepository = mockk<MetaAiAgentStateRepository>()
    protected val metaControlObjectStateRepository = mockk<MetaControlObjectStateRepository>()
    protected val metaNsiValueRepository = mockk<MetaNsiValueRepository>()
    protected val state = MetaAiObjectVisibleStateService(
        initiativeMetaAiObjectRepository, metaAiAgentStateRepository, metaControlObjectStateRepository, MetaNsiLookupService(metaNsiValueRepository)
    )

    @BeforeEach
    fun prepareSnapshot() {
        justRun { initiativeMetaAiObjectRepository.flush() }
        givenRelations()
        givenMetaAgents()
        givenControlObjectsByGuid()
        givenLocalControlObjects()
        givenNsiValues()
    }

    /** Имитирует выборку JPA по инициативам и повторную загрузку связей по их ID. */
    protected fun givenRelations(vararg relations: InitiativeMetaAiObjectEntity) {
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
    protected fun givenMetaAgents(vararg agents: MetaAiAgentStateEntity) {
        every { metaAiAgentStateRepository.findAllById(any()) } answers {
            val guids = firstArg<Iterable<UUID>>().toSet()
            agents.filter { it.metaAgentGuid in guids }
        }
    }

    /** Имитирует пакетное чтение EDAS по GUID. */
    protected fun givenControlObjectsByGuid(vararg controlObjects: MetaControlObjectStateEntity) {
        every { metaControlObjectStateRepository.findAllById(any()) } answers {
            val guids = firstArg<Iterable<UUID>>().toSet()
            controlObjects.filter { it.guid in guids }
        }
    }

    /** Имитирует чтение EDAS по КЭ самостоятельных локальных строк. */
    protected fun givenLocalControlObjects(vararg controlObjects: MetaControlObjectStateEntity) {
        every { metaControlObjectStateRepository.findAllByServiceDeskIdIn(any()) } answers {
            val ciSolutions = firstArg<Collection<String>>().toSet()
            controlObjects.filter { it.serviceDeskId in ciSolutions }
        }
    }

    /** Имитирует чтение НСИ по составным ключам directory + value. */
    protected fun givenNsiValues(vararg values: MetaNsiValueEntity) {
        every { metaNsiValueRepository.findAllById(any()) } answers {
            val ids = firstArg<Iterable<MetaNsiValueId>>().toSet()
            values.filter { it.id in ids }
        }
    }

}


```
