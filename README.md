```java

Какие классы затрагиваем
Класс	Действие
MetaAiObjectSynchronizationService	Создаём
InitiativeMetaAiObjectRepository	Добавляем методы
MetaAiAgentStateRepository	Добавляем метод проверки неоднозначности
MetaSnapshotLockService	Добавляем общую блокировку синхронизации
MetaAiAgentService	Подключаем синхронизацию
MetaControlObjectService	Подключаем синхронизацию
MetaNsiService	Не меняем

Историю META_SYNC, доработку ручного PATCH, Excel и публичного REST API оставляем на следующие этапы.
3. Доработка репозиториев
3.1. InitiativeMetaAiObjectRepository
Добавляем следующие методы в существующий репозиторий. Старые методы не удаляем — они используются в функционале первого этапа.
/**
 * Возвращает все связи с указанным ИИ-агентом META,
 * включая ранее деактивированные.
 *
 * Используется при обновлении агента и изменении CROSSGOAL.
 */
fun findAllByMetaAgentGuid(
    metaAgentGuid: UUID
): List<InitiativeMetaAiObjectEntity>

/**
 * Возвращает идентификаторы инициатив, с которыми связан ИИ-агент META.
 *
 * Используется для блокировки инициатив перед изменением связей.
 */
@Query(
    """
    SELECT DISTINCT obj.initiative.id
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.metaAgentGuid = :metaAgentGuid
    """
)
fun findInitiativeIdsByMetaAgentGuid(
    @Param("metaAgentGuid") metaAgentGuid: UUID
): List<Long>

/**
 * Возвращает локальные записи инициативы с указанным КЭ,
 * которые ещё не связаны с ИИ-агентом META.
 *
 * Включает активные и деактивированные записи.
 */
@Query(
    """
    SELECT obj
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id = :initiativeId
      AND obj.ciSolution = :ciSolution
      AND obj.metaAgentGuid IS NULL
    """
)
fun findLocalObjectsByCiSolution(
    @Param("initiativeId") initiativeId: Long,
    @Param("ciSolution") ciSolution: String
): List<InitiativeMetaAiObjectEntity>


Необходимые импорты:
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import java.util.UUID


3.2. MetaAiAgentStateRepository
Добавляем метод для определения количества ИИ-агентов, соответствующих одному CROSSGOAL и КЭ.
/**
 * Возвращает количество ИИ-агентов META,
 * соответствующих указанному CROSSGOAL и КЭ.
 *
 * КЭ определяется через связанный объект управления EDAS.
 *
 * Используется для проверки однозначности сопоставления
 * локальной записи инициативы с ИИ-агентом META.
 */
@Query(
    """
    SELECT COUNT(agent)
    FROM MetaAiAgentStateEntity agent,
         MetaControlObjectStateEntity controlObject
    WHERE agent.moduleControlObjectId = controlObject.guid
      AND agent.crossgoal = :crossgoal
      AND controlObject.serviceDeskId = :ciSolution
    """
)
fun countByCrossgoalAndCiSolution(
    @Param("crossgoal") crossgoal: String,
    @Param("ciSolution") ciSolution: String
): Long


Это необходимо, поскольку мы не можем определять однозначность сопоставления только по таблице initiative_meta_ai_object.

Например, в meta_ai_agent_state уже могут находиться два агента с одинаковым КЭ, для которых связи с инициативой ещё не были сформированы.
3.3. Остальные репозитории
Используем существующие методы:
// JiraIssueRepository
fun findAgentIdsByCrossgoalKeys(
    jiraKeys: Set<String>
): List<CrossgoalAgentIdProjection>

// AIAgentRepository
fun findByIdForUpdate(id: Long): AIAgentEntity?

// MetaAiAgentStateRepository
fun findAllByCrossgoal(
    crossgoal: String
): List<MetaAiAgentStateEntity>

fun findAllByModuleControlObjectId(
    moduleControlObjectId: UUID
): List<MetaAiAgentStateEntity>


Повторно объявлять их не нужно.

4. Доработка MetaSnapshotLockService
На прошлом этапе мы реализовали блокировку отдельных snapshots. Но теперь появилась дополнительная проблема: события МЕТА и ЕДАС поступают из разных топиков и могут обрабатываться одновременно.

Если обе транзакции одновременно сохранят свои snapshots, но не увидят ещё не подтверждённые изменения друг друга, связь может остаться в PARTIAL.

Для текущего этапа предлагаю использовать общую транзакционную блокировку для операций сохранения МЕТА, ЕДАС и формирования связей.

Полный класс будет выглядеть следующим образом:
import jakarta.persistence.EntityManager
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional

/**
 * Обеспечивает транзакционную блокировку обработки сообщений META.
 *
 * Использует advisory-блокировки PostgreSQL,
 * работающие между всеми экземплярами приложения.
 *
 * Блокировки автоматически освобождаются
 * при завершении транзакции.
 */
@Service
class MetaSnapshotLockService(
    private val entityManager: EntityManager
) {

    /**
     * Блокирует обработку конкретного объекта META, EDAS или НСИ.
     *
     * @param namespace пространство блокировки
     * @param objectKey идентификатор объекта
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun lock(namespace: String, objectKey: String) {
        entityManager.createNativeQuery(
            "SELECT 1 FROM pg_advisory_xact_lock(:namespace, :objectKey)"
        )
            .setParameter("namespace", namespace.hashCode())
            .setParameter("objectKey", objectKey.hashCode())
            .singleResult
    }

    /**
     * Обеспечивает последовательную обработку взаимосвязанных
     * событий ИИ-агентов META и объектов управления EDAS.
     *
     * Вызывается до чтения и сохранения snapshots.
     *
     * Предотвращает конкурентное создание связей,
     * неоднозначное сопоставление локальных записей
     * и пропуск обновлений между двумя топиками.
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun lockSynchronization() {
        lock(
            namespace = "meta_ai_object_synchronization",
            objectKey = "synchronization"
        )
    }
}


НСИ в этой общей блокировке не участвует.

Почему выбран такой подход: он проще и надёжнее для первоначальной реализации, чем система взаимосвязанных блокировок по CROSSGOAL, GUID агента и GUID ЕДАС. Недостаток — сообщения МЕТА и ЕДАС обрабатываются последовательно на уровне БД. Если объёмы первоначальной выгрузки окажутся большими, оптимизируем гранулярность блокировок после нагрузочного тестирования.

5. Основной класс — MetaAiObjectSynchronizationService.kt
Это центральный сервис бизнес-логики текущего этапа.

Он будет вызываться из MetaAiAgentService и MetaControlObjectService после сохранения соответствующего snapshot, но до завершения транзакции.
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.UUID

/**
 * Сервис автоматической синхронизации связанных AI-объектов инициатив
 * с актуальными данными META и EDAS.
 *
 * Выполняет следующие операции:
 *
 * 1. Определяет инициативу по CROSSGOAL ИИ-агента.
 * 2. Получает связанный объект управления EDAS.
 * 3. Определяет КЭ ИИ-агента.
 * 4. Сопоставляет ИИ-агента с существующей локальной записью.
 * 5. Создаёт новую связь при отсутствии подходящей записи.
 * 6. Обновляет проекционные поля и статус синхронизации.
 * 7. Обрабатывает изменение CROSSGOAL и КЭ.
 *
 * Идентичность ИИ-агента определяется по GUID META,
 * а не по значению КЭ.
 */
@Service
class MetaAiObjectSynchronizationService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val jiraIssueRepository: JiraIssueRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService
) {

    private val log by logger()

    /**
     * Синхронизирует связанный AI-объект по GUID ИИ-агента META.
     *
     * Использует актуальное состояние агента и EDAS,
     * сохранённое в локальной базе данных.
     *
     * @param metaAgentGuid GUID ИИ-агента META
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronizeByMetaAgentId(metaAgentGuid: UUID) {
        metaSnapshotLockService.lockSynchronization()

        synchronizeAgent(metaAgentGuid)
    }

    /**
     * Синхронизирует всех ИИ-агентов META,
     * связанных с указанным объектом управления EDAS.
     *
     * Вызывается при создании или обновлении snapshot EDAS.
     *
     * @param controlObjectGuid GUID объекта управления EDAS
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID) {
        metaSnapshotLockService.lockSynchronization()

        val metaAgents = metaAiAgentStateRepository
            .findAllByModuleControlObjectId(controlObjectGuid)

        metaAgents
            .map { it.metaAgentGuid }
            .sorted()
            .forEach { metaAgentGuid ->
                synchronizeAgent(metaAgentGuid)
            }
    }

    /**
     * Повторно проверяет сохранённые состояния META
     * для указанных CROSSGOAL.
     *
     * Используется при создании инициативы или изменении
     * её CROSSGOAL, когда данные META уже находятся в БД.
     *
     * При изменении CROSSGOAL необходимо передавать
     * как старое, так и новое значение.
     *
     * @param crossgoals набор CROSSGOAL инициатив
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronizeByCrossgoals(crossgoals: Set<String>) {
        metaSnapshotLockService.lockSynchronization()

        crossgoals
            .filter { it.isNotBlank() }
            .flatMap { crossgoal ->
                metaAiAgentStateRepository.findAllByCrossgoal(crossgoal)
            }
            .map { it.metaAgentGuid }
            .distinct()
            .sorted()
            .forEach { metaAgentGuid ->
                synchronizeAgent(metaAgentGuid)
            }
    }

    /**
     * Выполняет полный алгоритм синхронизации одного ИИ-агента.
     *
     * Метод должен вызываться внутри транзакции
     * после получения общей блокировки синхронизации.
     */
    private fun synchronizeAgent(metaAgentGuid: UUID) {
        val metaAgent = metaAiAgentStateRepository
            .findById(metaAgentGuid)
            .orElse(null)
            ?: return

        val crossgoal = metaAgent.crossgoal
            ?.takeIf { it.isNotBlank() }

        val initiativeId = findInitiativeId(crossgoal)

        val relatedInitiativeIds = initiativeMetaAiObjectRepository
            .findInitiativeIdsByMetaAgentGuid(metaAgentGuid)

        val lockedInitiatives = (
            relatedInitiativeIds + listOfNotNull(initiativeId)
        )
            .distinct()
            .sorted()
            .mapNotNull { relatedInitiativeId ->
                aiAgentRepository.findByIdForUpdate(relatedInitiativeId)
            }
            .associateBy { it.id }

        val existingRelations = initiativeMetaAiObjectRepository
            .findAllByMetaAgentGuid(metaAgentGuid)

        val initiative = initiativeId
            ?.let { lockedInitiatives[it] }
            ?.takeIf { it.disabled != true }

        if (initiative == null || crossgoal == null) {
            removeObsoleteRelations(
                existingRelations = existingRelations,
                actualInitiativeId = null,
                relationToMove = null
            )

            return
        }

        val controlObject = findControlObject(metaAgent)

        val ciSolution = controlObject?.serviceDeskId
            ?.takeIf { it.isNotBlank() }

        val syncStatus = if (ciSolution == null) {
            InitiativeMetaAiObjectSyncStatus.PARTIAL
        } else {
            InitiativeMetaAiObjectSyncStatus.SYNCED
        }

        val existingRelation = existingRelations.firstOrNull {
            it.initiative?.id == initiative.id
        }

        val localObject = findMatchingLocalObject(
            initiativeId = initiative.id,
            crossgoal = crossgoal,
            ciSolution = ciSolution,
            existingRelation = existingRelation
        )

        val relationToMove = if (
            existingRelation == null && localObject == null
        ) {
            findRelationToMove(
                existingRelations = existingRelations,
                actualInitiativeId = initiative.id
            )
        } else {
            null
        }

        removeObsoleteRelations(
            existingRelations = existingRelations,
            actualInitiativeId = initiative.id,
            relationToMove = relationToMove
        )

        when {
            localObject != null -> {
                if (existingRelation != null) {
                    deactivateTemporaryRelation(existingRelation)
                }

                updateRelation(
                    relation = localObject,
                    initiative = initiative,
                    metaAgent = metaAgent,
                    crossgoal = crossgoal,
                    ciSolution = ciSolution,
                    syncStatus = syncStatus
                )
            }

            existingRelation != null -> {
                updateRelation(
                    relation = existingRelation,
                    initiative = initiative,
                    metaAgent = metaAgent,
                    crossgoal = crossgoal,
                    ciSolution = ciSolution,
                    syncStatus = syncStatus
                )
            }

            relationToMove != null -> {
                updateRelation(
                    relation = relationToMove,
                    initiative = initiative,
                    metaAgent = metaAgent,
                    crossgoal = crossgoal,
                    ciSolution = ciSolution,
                    syncStatus = syncStatus
                )
            }

            else -> {
                createRelation(
                    initiative = initiative,
                    metaAgent = metaAgent,
                    crossgoal = crossgoal,
                    ciSolution = ciSolution,
                    syncStatus = syncStatus
                )
            }
        }
    }

    /**
     * Определяет идентификатор активной инициативы по CROSSGOAL.
     *
     * Если CROSSGOAL отсутствует, инициатива не найдена
     * или найдено несколько инициатив, автоматическое
     * сопоставление не выполняется.
     */
    private fun findInitiativeId(crossgoal: String?): Long? {
        if (crossgoal.isNullOrBlank()) {
            return null
        }

        val initiativeIds = jiraIssueRepository
            .findAgentIdsByCrossgoalKeys(setOf(crossgoal))
            .map { it.agentId }
            .distinct()

        if (initiativeIds.size > 1) {
            log.warn(
                "Multiple initiatives found for META crossgoal: crossgoal={}, initiativeIds={}",
                crossgoal,
                initiativeIds
            )
        }

        return initiativeIds.singleOrNull()
    }

    /**
     * Возвращает актуальное состояние объекта управления EDAS,
     * связанного с ИИ-агентом META.
     *
     * Отсутствие EDAS не является ошибкой:
     * соответствующая связь получает статус PARTIAL.
     */
    private fun findControlObject(
        metaAgent: MetaAiAgentStateEntity
    ): MetaControlObjectStateEntity? {
        val moduleControlObjectId = metaAgent.moduleControlObjectId
            ?: return null

        return metaControlObjectStateRepository
            .findById(moduleControlObjectId)
            .orElse(null)
    }

    /**
     * Ищет локальную запись инициативы, которую можно
     * однозначно связать с ИИ-агентом META.
     *
     * Сопоставление выполняется по initiativeId и КЭ.
     *
     * Уже привязанный объект повторно не сопоставляется,
     * кроме временной автоматически созданной PARTIAL-записи.
     *
     * При нескольких известных ИИ-агентах с одним КЭ
     * автоматическая привязка локальной записи не выполняется.
     */
    private fun findMatchingLocalObject(
        initiativeId: Long,
        crossgoal: String,
        ciSolution: String?,
        existingRelation: InitiativeMetaAiObjectEntity?
    ): InitiativeMetaAiObjectEntity? {
        if (ciSolution == null) {
            return null
        }

        if (
            existingRelation != null &&
            !isTemporaryPartialRelation(existingRelation)
        ) {
            return null
        }

        val localObjects = initiativeMetaAiObjectRepository
            .findLocalObjectsByCiSolution(
                initiativeId = initiativeId,
                ciSolution = ciSolution
            )
            .filter {
                it.isActive &&
                        it.source != InitiativeMetaAiObjectSource.META_SYNC
            }

        val localObject = localObjects.singleOrNull()
            ?: return null

        val matchingAgentCount = metaAiAgentStateRepository
            .countByCrossgoalAndCiSolution(
                crossgoal = crossgoal,
                ciSolution = ciSolution
            )

        if (matchingAgentCount != 1L) {
            log.warn(
                "Ambiguous META matching: initiativeId={}, crossgoal={}, ciSolution={}, agentCount={}",
                initiativeId,
                crossgoal,
                ciSolution,
                matchingAgentCount
            )

            return null
        }

        return localObject
    }

    /**
     * Определяет, является ли существующая связь временной
     * автоматически созданной записью без КЭ.
     *
     * Такая запись может быть объединена с локальной записью
     * после поступления необходимого объекта EDAS.
     */
    private fun isTemporaryPartialRelation(
        relation: InitiativeMetaAiObjectEntity
    ): Boolean {
        return relation.source == InitiativeMetaAiObjectSource.META_SYNC &&
                relation.syncStatus == InitiativeMetaAiObjectSyncStatus.PARTIAL &&
                relation.ciSolution.isNullOrBlank()
    }

    /**
     * Ищет автоматически созданную связь,
     * которую можно перенести на другую инициативу.
     *
     * Локальные MANUAL/FILE_IMPORT записи не переносятся.
     * При наличии нескольких исторических связей
     * приоритет отдаётся активной записи.
     */
    private fun findRelationToMove(
        existingRelations: List<InitiativeMetaAiObjectEntity>,
        actualInitiativeId: Long
    ): InitiativeMetaAiObjectEntity? {
        return existingRelations
            .filter {
                it.initiative?.id != actualInitiativeId &&
                        it.source == InitiativeMetaAiObjectSource.META_SYNC
            }
            .sortedWith(
                compareByDescending<InitiativeMetaAiObjectEntity> {
                    it.isActive
                }.thenBy {
                    it.id
                }
            )
            .firstOrNull()
    }

    /**
     * Обрабатывает связи, относящиеся к прежним инициативам.
     *
     * Автоматически созданные записи деактивируются,
     * если они не выбраны для переноса.
     *
     * Локальные записи отвязываются от META и остаются
     * в прежней инициативе.
     */
    private fun removeObsoleteRelations(
        existingRelations: List<InitiativeMetaAiObjectEntity>,
        actualInitiativeId: Long?,
        relationToMove: InitiativeMetaAiObjectEntity?
    ) {
        existingRelations
            .filter { relation ->
                relation.initiative?.id != actualInitiativeId &&
                        relation !== relationToMove
            }
            .forEach { relation ->
                if (
                    relation.source ==
                    InitiativeMetaAiObjectSource.META_SYNC
                ) {
                    deactivateRelation(relation)
                } else {
                    detachLocalRelation(relation)
                }
            }
    }

    /**
     * Деактивирует автоматически созданную связь.
     *
     * GUID META сохраняется, чтобы при повторном появлении
     * соответствующего CROSSGOAL можно было использовать
     * существующую запись вместо создания новой.
     */
    private fun deactivateRelation(
        relation: InitiativeMetaAiObjectEntity
    ) {
        if (!relation.isActive) {
            return
        }

        relation.isActive = false
        relation.updatedBy = null
        relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)

        log.info(
            "META relation deactivated: relationId={}, initiativeId={}, metaAgentGuid={}",
            relation.id,
            relation.initiative?.id,
            relation.metaAgentGuid
        )
    }

    /**
     * Отвязывает локальную запись от ИИ-агента META.
     *
     * Сохраняет принадлежность записи исходной инициативе,
     * её идентификатор, источник и имеющиеся прикладные данные.
     *
     * При наличии другой локальной записи с таким КЭ
     * сохраняет существующую запись как основную,
     * предотвращая нарушение уникального индекса.
     */
    private fun detachLocalRelation(
        relation: InitiativeMetaAiObjectEntity
    ) {
        val initiativeId = requireNotNull(relation.initiative).id

        val ciSolution = relation.ciSolution
            ?.takeIf { it.isNotBlank() }

        val conflictingLocalObject = ciSolution?.let {
            initiativeMetaAiObjectRepository
                .findLocalObjectsByCiSolution(
                    initiativeId = initiativeId,
                    ciSolution = it
                )
                .singleOrNull()
        }

        if (conflictingLocalObject != null) {
            if (relation.isActive && !conflictingLocalObject.isActive) {
                conflictingLocalObject.isActive = true
                conflictingLocalObject.updatedBy = null
            }

            relation.isActive = false
            relation.ciSolution = null

            log.warn(
                "Duplicate local CI during META detach: relationId={}, existingLocalId={}, initiativeId={}, ciSolution={}",
                relation.id,
                conflictingLocalObject.id,
                initiativeId,
                ciSolution
            )
        }

        relation.metaAgentGuid = null
        relation.syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        relation.lastSyncAt = null
        relation.updatedBy = null

        log.info(
            "Local AI object detached from META: relationId={}, initiativeId={}",
            relation.id,
            initiativeId
        )
    }

    /**
     * Деактивирует временную PARTIAL-запись перед переносом
     * GUID ИИ-агента на существующую локальную запись.
     *
     * GUID необходимо освободить до обновления локального объекта,
     * поскольку в БД действует уникальное ограничение
     * по initiative_id и meta_agent_guid.
     */
    private fun deactivateTemporaryRelation(
        relation: InitiativeMetaAiObjectEntity
    ) {
        relation.isActive = false
        relation.metaAgentGuid = null
        relation.ciSolution = null
        relation.updatedBy = null

        initiativeMetaAiObjectRepository.flush()

        log.info(
            "Temporary META relation deactivated: relationId={}, initiativeId={}",
            relation.id,
            relation.initiative?.id
        )
    }

    /**
     * Создаёт новую автоматически синхронизированную связь
     * между инициативой и ИИ-агентом META.
     *
     * Используется, если подходящая существующая запись
     * отсутствует.
     */
    private fun createRelation(
        initiative: AIAgentEntity,
        metaAgent: MetaAiAgentStateEntity,
        crossgoal: String,
        ciSolution: String?,
        syncStatus: InitiativeMetaAiObjectSyncStatus
    ) {
        val relation = InitiativeMetaAiObjectEntity(
            initiative = initiative,
            crossgoal = crossgoal,
            name = metaAgent.name,
            isAgent = metaAgent.isAgent,
            gigausage = metaAgent.gigausage,
            ciSolution = ciSolution,
            source = InitiativeMetaAiObjectSource.META_SYNC,
            isActive = true,
            metaAgentGuid = metaAgent.metaAgentGuid,
            syncStatus = syncStatus,
            lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC),
            updatedAt = LocalDateTime.now()
        )

        initiativeMetaAiObjectRepository.save(relation)

        log.info(
            "META relation created: initiativeId={}, metaAgentGuid={}, ciSolution={}, syncStatus={}",
            initiative.id,
            metaAgent.metaAgentGuid,
            ciSolution,
            syncStatus
        )
    }

    /**
     * Обновляет существующую связь инициативы с ИИ-агентом META.
     *
     * Идентификатор записи и первоначальный источник
     * создания не изменяются.
     *
     * Проекционные поля полностью заменяются данными META/EDAS,
     * включая перезапись отсутствующих значений на null.
     *
     * lastSyncAt обновляется только при фактическом изменении связи.
     */
    private fun updateRelation(
        relation: InitiativeMetaAiObjectEntity,
        initiative: AIAgentEntity,
        metaAgent: MetaAiAgentStateEntity,
        crossgoal: String,
        ciSolution: String?,
        syncStatus: InitiativeMetaAiObjectSyncStatus
    ) {
        if (
            !hasRelationChanges(
                relation = relation,
                initiative = initiative,
                metaAgent = metaAgent,
                crossgoal = crossgoal,
                ciSolution = ciSolution,
                syncStatus = syncStatus
            )
        ) {
            return
        }

        relation.initiative = initiative
        relation.crossgoal = crossgoal
        relation.name = metaAgent.name
        relation.isAgent = metaAgent.isAgent
        relation.gigausage = metaAgent.gigausage
        relation.ciSolution = ciSolution
        relation.metaAgentGuid = metaAgent.metaAgentGuid
        relation.syncStatus = syncStatus
        relation.isActive = true
        relation.updatedBy = null
        relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)

        log.info(
            "META relation updated: relationId={}, initiativeId={}, metaAgentGuid={}, ciSolution={}, syncStatus={}",
            relation.id,
            initiative.id,
            metaAgent.metaAgentGuid,
            ciSolution,
            syncStatus
        )
    }

    /**
     * Проверяет наличие фактических изменений
     * в проекционных полях связанного AI-объекта.
     *
     * Используется для предотвращения лишних UPDATE
     * и изменения lastSyncAt при повторной синхронизации.
     */
    private fun hasRelationChanges(
        relation: InitiativeMetaAiObjectEntity,
        initiative: AIAgentEntity,
        metaAgent: MetaAiAgentStateEntity,
        crossgoal: String,
        ciSolution: String?,
        syncStatus: InitiativeMetaAiObjectSyncStatus
    ): Boolean {
        return relation.initiative?.id != initiative.id ||
                relation.crossgoal != crossgoal ||
                relation.name != metaAgent.name ||
                relation.isAgent != metaAgent.isAgent ||
                relation.gigausage != metaAgent.gigausage ||
                relation.ciSolution != ciSolution ||
                relation.metaAgentGuid != metaAgent.metaAgentGuid ||
                relation.syncStatus != syncStatus ||
                !relation.isActive
    }
}


Почему здесь не вызываем save() при каждом обновлении?
Объекты, полученные из репозитория в рамках текущей транзакции, находятся под управлением Hibernate.

Поэтому достаточно изменить их поля:
relation.name = metaAgent.name
relation.ciSolution = ciSolution
relation.syncStatus = syncStatus


Hibernate выполнит необходимый UPDATE через dirty checking.

Я придерживался того же подхода, который уже используется в твоём MetaAiObjectsImportApplyService.
Почему нет AiBadRequestException?
Отсутствие CROSSGOAL, инициативы, ЕДАС или КЭ не является ошибкой входящего сообщения по нашей документации.

Мы должны успешно сохранить snapshot, даже если на текущий момент связать его не с чем. Поэтому подобные ситуации обрабатываются обычными условиями и логированием.

6. Доработка MetaAiAgentService
Теперь после сохранения новой версии агента необходимо вызывать:
metaAiObjectSynchronizationService.synchronizeByMetaAgentId(metaAgentGuid)


При этом сохранение snapshot и формирование связи должны выполняться в одной транзакции.

Полностью заменяем существующий класс:
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Обрабатывает актуальные состояния ИИ-агентов,
 * полученные из реестра META.
 *
 * Выполняет валидацию обязательных атрибутов,
 * контроль версий, сохранение актуального состояния
 * и синхронизацию связанного AI-объекта инициативы.
 */
@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /**
     * Сохраняет актуальное состояние ИИ-агента META
     * и синхронизирует его связь с инициативой.
     *
     * При отсутствии объекта создаёт новую запись.
     * При поступлении более новой версии заменяет полное состояние.
     *
     * Повторные и устаревшие сообщения не изменяют snapshot.
     * Повтор идентичного сообщения позволяет восстановить
     * или актуализировать прикладную связь без изменения версии.
     *
     * Сохранение snapshot и синхронизация связи
     * выполняются в одной транзакции.
     *
     * @param payload полный исходный JSON ИИ-агента
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val aiAgent = metaPayloadMapper.mapAiAgent(payload)

        validate(aiAgent)

        val metaAgentGuid = requireNotNull(aiAgent.id)

        val sourceChangedAt = MetaSnapshotVersionPolicy.normalize(
            requireNotNull(aiAgent.dateLastChange)
        )

        metaSnapshotLockService.lockSynchronization()

        metaSnapshotLockService.lock(
            namespace = "meta_ai_agent_state",
            objectKey = metaAgentGuid.toString()
        )

        val existingState = metaAiAgentStateRepository
            .findById(metaAgentGuid)
            .orElse(null)

        if (existingState != null) {
            val sameContent = existingState.rawPayload == payload

            val shouldUpdate = MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "AI_AGENT",
                objectId = metaAgentGuid,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = sameContent
            )

            if (!shouldUpdate) {
                if (
                    sameContent &&
                    sourceChangedAt.isEqual(existingState.sourceChangedAt)
                ) {
                    metaAiObjectSynchronizationService
                        .synchronizeByMetaAgentId(metaAgentGuid)
                }

                return
            }
        }

        val state = metaPayloadMapper.toAiAgentState(
            dto = aiAgent,
            payload = payload,
            sourceChangedAt = sourceChangedAt,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaAiAgentStateRepository.saveAndFlush(state)

        metaAiObjectSynchronizationService
            .synchronizeByMetaAgentId(metaAgentGuid)

        log.info(
            "META AI agent state processed: id={}, crossgoal={}, version={}, operation={}",
            metaAgentGuid,
            state.crossgoal,
            sourceChangedAt,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Проверяет обязательные атрибуты сообщения ИИ-агента.
     *
     * Отсутствие CROSSGOAL и остальных прикладных атрибутов
     * не препятствует сохранению актуального состояния.
     */
    private fun validate(aiAgent: MetaAiAgentDto) {
        val missingField = when {
            aiAgent.id == null -> "id"
            aiAgent.dateLastChange == null -> "date_last_change"
            else -> return
        }

        val operationDetails = "Валидация сообщения ИИ-агента META"

        val errorMessage = MessageFormat.format(
            messageProvider[META_REQUIRED_FIELD],
            "META AI Agent",
            missingField
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails
        )
    }
}


Важное изменение по сравнению с прошлым этапом
При получении идентичного сообщения мы не обновляем snapshot, но повторно проверяем прикладную связь.

Это особенно актуально сейчас, поскольку на предыдущем этапе мы уже могли сохранить данные в meta_ai_agent_state, но ещё не формировали связи с инициативами.

Если оставить прежний немедленный return, повторный запуск наших моков с теми же JSON не запустит синхронизацию.

При этом идемпотентность сохраняется: hasRelationChanges() не позволит обновлять неизменившуюся запись и её lastSyncAt.

Устаревшие сообщения и сообщения с конфликтом версий синхронизацию не запускают.

7. Доработка MetaControlObjectService
ЕДАС отличается тем, что один объект управления может относиться к нескольким ИИ-агентам.

Поэтому после обновления ЕДАС вызываем synchronizeByControlObjectGuid(), который найдёт всех связанных агентов и актуализирует соответствующие связи.
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Обрабатывает актуальные состояния объектов управления EDAS.
 *
 * Выполняет валидацию обязательных атрибутов,
 * контроль версий, сохранение snapshot
 * и синхронизацию связанных ИИ-агентов META.
 */
@Service
class MetaControlObjectService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val messageProvider: MessageProvider
) {

    private val log by logger()

    /**
     * Сохраняет актуальное состояние объекта управления EDAS
     * и повторно синхронизирует связанных ИИ-агентов META.
     *
     * Объект управления сохраняется независимо от наличия
     * связанных с ним ИИ-агентов.
     *
     * Повторные и устаревшие сообщения не изменяют snapshot.
     * Повтор идентичного сообщения позволяет актуализировать
     * существующие прикладные связи.
     *
     * @param payload полный исходный JSON объекта управления
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val controlObject = metaPayloadMapper.mapControlObject(payload)

        validate(controlObject)

        val guid = requireNotNull(controlObject.guid)

        val dateLastChange = MetaSnapshotVersionPolicy.normalize(
            requireNotNull(controlObject.dateLastChange)
        )

        metaSnapshotLockService.lockSynchronization()

        metaSnapshotLockService.lock(
            namespace = "meta_control_object_state",
            objectKey = guid.toString()
        )

        val existingState = metaControlObjectStateRepository
            .findById(guid)
            .orElse(null)

        if (existingState != null) {
            val sameContent = existingState.rawPayload == payload

            val shouldUpdate = MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "EDAS_CONTROL_OBJECT",
                objectId = guid,
                incomingVersion = dateLastChange,
                storedVersion = existingState.dateLastChange,
                sameContent = sameContent
            )

            if (!shouldUpdate) {
                if (
                    sameContent &&
                    dateLastChange.isEqual(existingState.dateLastChange)
                ) {
                    metaAiObjectSynchronizationService
                        .synchronizeByControlObjectGuid(guid)
                }

                return
            }
        }

        val state = metaPayloadMapper.toControlObjectState(
            dto = controlObject,
            payload = payload,
            dateLastChange = dateLastChange,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaControlObjectStateRepository.saveAndFlush(state)

        metaAiObjectSynchronizationService
            .synchronizeByControlObjectGuid(guid)

        log.info(
            "EDAS control object state processed: guid={}, serviceDeskId={}, version={}, operation={}",
            guid,
            state.serviceDeskId,
            dateLastChange,
            if (existingState == null) "INSERT" else "UPDATE"
        )
    }

    /**
     * Проверяет обязательные атрибуты объекта управления EDAS.
     *
     * Отсутствие serviceDeskId не является ошибкой:
     * объект управления должен сохраняться даже без КЭ.
     */
    private fun validate(controlObject: EdasControlObjectDto) {
        val missingField = when {
            controlObject.guid == null -> "guid"
            controlObject.dateLastChange == null -> "date_last_change"
            else -> return
        }

        val operationDetails =
            "Валидация сообщения объекта управления EDAS"

        val errorMessage = MessageFormat.format(
            messageProvider[META_REQUIRED_FIELD],
            "EDAS",
            missingField
        )

        log.logError(
            operationDetails = operationDetails,
            errorMessage = errorMessage
        )

        throw AiBadRequestException(
            errorCode = META_REQUIRED_FIELD,
            message = errorMessage,
            operationDetails = operationDetails
        )
    }
}


В обоих классах переиспользуем существующие META_REQUIRED_FIELD, MessageProvider, AiBadRequestException, logger() и logError().

Дополнительные константы и записи в messages.properties на этом этапе не нужны.

```
