```java
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.entity.meta.MetaControlObjectStateEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import java.time.Instant
import java.util.UUID
/**
 * Возвращает действующие связи для указанного набора инициатив.
 *
 * Используется при формировании снимка пользовательских данных
 * до и после автоматической синхронизации.
 */
@Query(
    """
    SELECT relation
    FROM InitiativeMetaAiObjectEntity relation
    WHERE relation.initiative.id IN :initiativeIds
      AND relation.isActive = true
    """
)
fun findActiveByInitiativeIds(
    @Param("initiativeIds") initiativeIds: Collection<Long>
): List<InitiativeMetaAiObjectEntity>

/**
 * Возвращает идентификаторы инициатив, в которых используется
 * указанное значение справочника META НСИ.
 *
 * Для связанного агента объект управления определяется по GUID.
 * Для самостоятельного локального КЭ объект управления
 * учитывается только при единственном совпадении по КЭ.
 */
@Query(
    """
    SELECT DISTINCT relation.initiative.id
    FROM InitiativeMetaAiObjectEntity relation
    WHERE relation.isActive = true
      AND (
          EXISTS (
              SELECT agent.metaAgentGuid
              FROM MetaAiAgentStateEntity agent
              WHERE agent.metaAgentGuid = relation.metaAgentGuid
                AND (
                    (:directory = 'ai_agent_status'
                        AND agent.status = :value)
                    OR
                    (:directory = 'as_criticality_type'
                        AND agent.criticality = :value)
                )
          )
          OR (
              :directory = 'as_status_type'
              AND EXISTS (
                  SELECT controlObject.guid
                  FROM MetaControlObjectStateEntity controlObject
                  WHERE controlObject.status = :value
                    AND (
                        (
                            relation.metaAgentGuid IS NOT NULL
                            AND EXISTS (
                                SELECT agent.metaAgentGuid
                                FROM MetaAiAgentStateEntity agent
                                WHERE agent.metaAgentGuid = relation.metaAgentGuid
                                  AND agent.moduleControlObjectId = controlObject.guid
                            )
                        )
                        OR (
                            relation.metaAgentGuid IS NULL
                            AND controlObject.serviceDeskId = relation.ciSolution
                            AND (
                                SELECT COUNT(otherControlObject.guid)
                                FROM MetaControlObjectStateEntity otherControlObject
                                WHERE otherControlObject.serviceDeskId = relation.ciSolution
                            ) = 1
                        )
                    )
              )
          )
      )
    """
)
fun findActiveInitiativeIdsByNsiValue(
    @Param("directory") directory: String,
    @Param("value") value: String
): List<Long>

/**
 * Доступ к актуальным состояниям объектов управления EDAS.
 */
@Repository
interface MetaControlObjectStateRepository :
    JpaRepository<MetaControlObjectStateEntity, UUID> {

    /**
     * Возвращает объекты управления EDAS с указанным КЭ.
     */
    fun findAllByServiceDeskId(
        serviceDeskId: String
    ): List<MetaControlObjectStateEntity>

    /**
     * Пакетно возвращает объекты управления EDAS
     * по набору КЭ локальных записей инициатив.
     */
    fun findAllByServiceDeskIdIn(
        serviceDeskIds: Collection<String>
    ): List<MetaControlObjectStateEntity>
}

/**
 * Читает и записывает фактическую историю связанных AI-объектов инициативы.
 *
 * Kafka-сообщение не является событием пользовательской истории:
 * запись создаётся только для инициатив, у которых после обработки
 * сообщения изменились отображаемые данные.
 *
 * Для формирования снимков используются JPA-репозитории.
 * Сравнение состояний выполняется по значениям отображаемых атрибутов,
 * без учёта технических полей и исходного payload.
 */
@Service
class MetaAiObjectsHistoryService(
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository,
    private val userAccountService: UserAccountService,
    private val messageProvider: MessageProvider,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val metaNsiValueRepository: MetaNsiValueRepository
) {

    /**
     * Отображаемое состояние связанного объекта инициативы.
     */
    data class VisibleObject(
        val initiativeId: Long,
        val objectId: Long,
        val data: VisibleData
    )

    /**
     * Набор отображаемых пользователю атрибутов.
     *
     * Не содержит JPA-сущностей, технических дат обработки,
     * версий источников и raw payload.
     *
     * Благодаря data class сравнение состояний выполняется
     * по значениям всех входящих в него полей.
     */
    data class VisibleData(
        val guid: UUID?,
        val ci: String?,
        val name: String?,
        val isAgent: Boolean?,
        val gigausage: String?,
        val syncStatus: String,
        val metaLink: String?,
        val agentCi: String?,
        val description: String?,
        val crossgoal: String?,
        val agentStatus: String?,
        val agentStatusName: String?,
        val criticality: String?,
        val criticalityName: String?,
        val maturity: Int?,
        val processAbsent: Boolean?,
        val process: String?,
        val cafo: UUID?,
        val controlGuid: UUID?,
        val controlName: String?,
        val controlStatus: String?,
        val controlStatusName: String?,
        val pilotDate: Instant?,
        val productionDate: Instant?,
        val releaseName: String?,
        val releaseUrl: String?
    )

    /**
     * Формирует снимок отображаемых данных связанных объектов.
     *
     * Загружает действующие связи инициатив, состояния агентов META,
     * объекты управления EDAS и необходимые значения НСИ.
     *
     * Все данные загружаются пакетно.
     *
     * Снимок не содержит ссылок на изменяемые JPA-сущности,
     * поэтому может использоваться для сравнения состояния
     * до и после обработки сообщения в одной транзакции.
     *
     * @param initiativeIds идентификаторы затронутых инициатив
     * @return отображаемые состояния по идентификаторам связанных объектов
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun captureVisibleState(
        initiativeIds: Set<Long>
    ): Map<Long, VisibleObject> {
        if (initiativeIds.isEmpty()) {
            return emptyMap()
        }

        initiativeMetaAiObjectRepository.flush()

        val relations = initiativeMetaAiObjectRepository
            .findActiveByInitiativeIds(initiativeIds)

        if (relations.isEmpty()) {
            return emptyMap()
        }

        val metaAgentGuids = relations
            .mapNotNull { it.metaAgentGuid }
            .toSet()

        val metaAgents = metaAiAgentStateRepository
            .findAllById(metaAgentGuids)

        val metaAgentsByGuid = metaAgents
            .associateBy { it.metaAgentGuid }

        val controlObjectGuids = metaAgents
            .mapNotNull { it.moduleControlObjectId }
            .toSet()

        val controlObjectsByGuid = metaControlObjectStateRepository
            .findAllById(controlObjectGuids)
            .associateBy { it.guid }

        val localCiSolutions = relations
            .filter { it.metaAgentGuid == null }
            .mapNotNull { it.ciSolution }
            .toSet()

        val controlObjectsByCi = if (localCiSolutions.isEmpty()) {
            emptyMap()
        } else {
            metaControlObjectStateRepository
                .findAllByServiceDeskIdIn(localCiSolutions)
                .groupBy { it.serviceDeskId }
        }

        val controlObjects = (
            controlObjectsByGuid.values +
                controlObjectsByCi.values.flatten()
            ).distinctBy { it.guid }

        val nsiNames = loadNsiNames(
            metaAgents = metaAgents,
            controlObjects = controlObjects
        )

        return relations.associate { relation ->
            val metaAgent = relation.metaAgentGuid
                ?.let { metaAgentsByGuid[it] }

            val controlObject = resolveControlObject(
                relation = relation,
                metaAgent = metaAgent,
                controlObjectsByGuid = controlObjectsByGuid,
                controlObjectsByCi = controlObjectsByCi
            )

            val visibleObject = VisibleObject(
                initiativeId = requireNotNull(relation.initiative).id,
                objectId = relation.id,
                data = buildVisibleData(
                    relation = relation,
                    metaAgent = metaAgent,
                    controlObject = controlObject,
                    nsiNames = nsiNames
                )
            )

            relation.id to visibleObject
        }
    }

    /**
     * Определяет объект управления EDAS для связанного объекта.
     *
     * Для META-bound записи поиск выполняется исключительно
     * по moduleControlObjectId агента.
     *
     * Для самостоятельной локальной записи поиск выполняется
     * по КЭ при наличии единственного совпадения.
     *
     * Если совпадений нет или их несколько, возвращается null.
     */
    private fun resolveControlObject(
        relation: InitiativeMetaAiObjectEntity,
        metaAgent: MetaAiAgentStateEntity?,
        controlObjectsByGuid: Map<UUID, MetaControlObjectStateEntity>,
        controlObjectsByCi: Map<String?, List<MetaControlObjectStateEntity>>
    ): MetaControlObjectStateEntity? {
        if (relation.metaAgentGuid != null) {
            return metaAgent?.moduleControlObjectId
                ?.let { controlObjectsByGuid[it] }
        }

        return relation.ciSolution
            ?.let { controlObjectsByCi[it] }
            ?.singleOrNull()
    }

    /**
     * Пакетно загружает человекочитаемые значения справочников НСИ.
     *
     * Используются только три справочника текущего этапа:
     * статус агента, критичность агента и статус объекта управления.
     *
     * Неактивные элементы справочников не используются.
     */
    private fun loadNsiNames(
        metaAgents: Collection<MetaAiAgentStateEntity>,
        controlObjects: Collection<MetaControlObjectStateEntity>
    ): Map<MetaNsiValueId, String?> {
        val nsiIds = mutableSetOf<MetaNsiValueId>()

        metaAgents.forEach { metaAgent ->
            metaAgent.status?.let { status ->
                nsiIds.add(
                    MetaNsiValueId(
                        directory = AI_AGENT_STATUS_DIRECTORY,
                        value = status
                    )
                )
            }

            metaAgent.criticality?.let { criticality ->
                nsiIds.add(
                    MetaNsiValueId(
                        directory = CRITICALITY_DIRECTORY,
                        value = criticality
                    )
                )
            }
        }

        controlObjects.forEach { controlObject ->
            controlObject.status?.let { status ->
                nsiIds.add(
                    MetaNsiValueId(
                        directory = CONTROL_OBJECT_STATUS_DIRECTORY,
                        value = status
                    )
                )
            }
        }

        if (nsiIds.isEmpty()) {
            return emptyMap()
        }

        return metaNsiValueRepository.findAllById(nsiIds)
            .filter { it.isActive }
            .associate { it.id to it.name }
    }

    /**
     * Возвращает отображаемое наименование элемента справочника.
     *
     * Если соответствующий элемент ещё не получен или неактивен,
     * возвращается null.
     */
    private fun resolveNsiName(
        directory: String,
        value: String?,
        nsiNames: Map<MetaNsiValueId, String?>
    ): String? {
        if (value == null) {
            return null
        }

        return nsiNames[
            MetaNsiValueId(
                directory = directory,
                value = value
            )
        ]
    }

    /**
     * Формирует неизменяемый снимок отображаемых данных объекта.
     *
     * Использует проекционные поля связи, актуальное состояние
     * агента META, сведения EDAS и расшифровки НСИ.
     *
     * Даты сравниваются как моменты времени, независимо
     * от часового пояса, в котором они были получены.
     */
    private fun buildVisibleData(
        relation: InitiativeMetaAiObjectEntity,
        metaAgent: MetaAiAgentStateEntity?,
        controlObject: MetaControlObjectStateEntity?,
        nsiNames: Map<MetaNsiValueId, String?>
    ): VisibleData {
        val productionReleaseName = controlObject
            ?.releaseNameProduction
            ?.takeIf { it.isNotEmpty() }

        val trialReleaseName = controlObject
            ?.releaseNameTrial
            ?.takeIf { it.isNotEmpty() }

        val releaseName = productionReleaseName
            ?: trialReleaseName

        val releaseUrl = when {
            productionReleaseName != null ->
                controlObject?.releaseUrlProduction

            trialReleaseName != null ->
                controlObject?.releaseUrlTrial

            else -> null
        }

        return VisibleData(
            guid = relation.metaAgentGuid,
            ci = relation.ciSolution,
            name = relation.name,
            isAgent = relation.isAgent,
            gigausage = relation.gigausage,
            syncStatus = relation.syncStatus.name,
            metaLink = relation.metaLink,
            agentCi = metaAgent?.ci,
            description = metaAgent?.description,
            crossgoal = metaAgent?.crossgoal,
            agentStatus = metaAgent?.status,
            agentStatusName = resolveNsiName(
                directory = AI_AGENT_STATUS_DIRECTORY,
                value = metaAgent?.status,
                nsiNames = nsiNames
            ),
            criticality = metaAgent?.criticality,
            criticalityName = resolveNsiName(
                directory = CRITICALITY_DIRECTORY,
                value = metaAgent?.criticality,
                nsiNames = nsiNames
            ),
            maturity = metaAgent?.maturity,
            processAbsent = metaAgent?.processAbsent,
            process = metaAgent?.process
                ?.takeUnless { it.isNull }
                ?.toString(),
            cafo = metaAgent?.cafoLinkId,
            controlGuid = controlObject?.guid,
            controlName = controlObject?.shortName
                ?.takeIf { it.isNotEmpty() }
                ?: controlObject?.fullName,
            controlStatus = controlObject?.status,
            controlStatusName = resolveNsiName(
                directory = CONTROL_OBJECT_STATUS_DIRECTORY,
                value = controlObject?.status,
                nsiNames = nsiNames
            ),
            pilotDate = controlObject
                ?.releasedInPilotOperationDate
                ?.toInstant(),
            productionDate = controlObject
                ?.releasedInProductionOperationDate
                ?.toInstant(),
            releaseName = releaseName,
            releaseUrl = releaseUrl
        )
    }

    /**
     * Возвращает инициативы, в карточках которых используется
     * указанное значение справочника META НСИ.
     *
     * Используется перед сохранением новой версии элемента НСИ
     * для определения области возможных пользовательских изменений.
     *
     * @param directory техническое имя справочника
     * @param value идентификатор элемента справочника
     * @return идентификаторы затронутых инициатив
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun affectedByNsi(
        directory: String,
        value: String
    ): Set<Long> {
        if (directory !in SUPPORTED_NSI_DIRECTORIES) {
            return emptySet()
        }

        initiativeMetaAiObjectRepository.flush()

        return initiativeMetaAiObjectRepository
            .findActiveInitiativeIdsByNsiValue(
                directory = directory,
                value = value
            )
            .toSet()
    }

    /**
     * Определяет фактически изменившиеся объекты инициатив.
     *
     * Учитывает создание новых связей, изменение отображаемых
     * атрибутов, снятие связей и перенос между инициативами.
     *
     * Один объект учитывается не более одного раза
     * в рамках одной инициативы.
     */
    private fun calculateChanges(
        before: Map<Long, VisibleObject>,
        after: Map<Long, VisibleObject>
    ): Map<Long, Set<Long>> {
        val changes = mutableMapOf<Long, MutableSet<Long>>()

        (before.keys + after.keys).forEach { objectId ->
            val previousState = before[objectId]
            val currentState = after[objectId]

            if (previousState != currentState) {
                val affectedInitiativeIds = listOfNotNull(
                    previousState?.initiativeId,
                    currentState?.initiativeId
                ).distinct()

                affectedInitiativeIds.forEach { initiativeId ->
                    changes.getOrPut(initiativeId) {
                        linkedSetOf()
                    }.add(objectId)
                }
            }
        }

        return changes
    }

    /**
     * Сохраняет события автоматической синхронизации META.
     *
     * Формирует актуальное состояние объектов и сравнивает
     * его с состоянием до обработки сообщения.
     *
     * Для каждой изменившейся инициативы создаётся одно
     * событие META_SYNC с количеством изменённых объектов.
     *
     * Время последней синхронизации обновляется только
     * у фактически изменившихся действующих META-bound записей.
     *
     * Все изменения сохраняются в транзакции вызывающего сервиса.
     *
     * @param before состояние объектов до синхронизации
     * @param initiativeIds идентификаторы затронутых инициатив
     * @return количество инициатив, для которых создана история
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun writeMetaSyncEvents(
        before: Map<Long, VisibleObject>,
        initiativeIds: Set<Long>
    ): Int {
        val after = captureVisibleState(initiativeIds)

        val changes = calculateChanges(
            before = before,
            after = after
        )

        if (changes.isEmpty()) {
            return 0
        }

        val changedObjectIds = changes.values
            .flatten()
            .toSet()
            .intersect(after.keys)

        if (changedObjectIds.isNotEmpty()) {
            val now = OffsetDateTime.now(ZoneOffset.UTC)

            initiativeMetaAiObjectRepository
                .findAllById(changedObjectIds)
                .filter { relation ->
                    relation.isActive &&
                        relation.metaAgentGuid != null
                }
                .forEach { relation ->
                    relation.lastSyncAt = now
                }
        }

        changes.forEach { (initiativeId, objectIds) ->
            saveEvent(
                initiativeId = initiativeId,
                count = objectIds.size,
                type = InitiativeAiObjectEventType.META_SYNC,
                userId = null
            )
        }

        return changes.size
    }

    /**
     * Создаёт событие ручного изменения КЭ инициативы.
     *
     * Если редактируемый набор КЭ фактически не изменился,
     * событие истории не создаётся.
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun writeManualEvent(
        initiativeId: Long,
        changedObjectsCount: Int,
        userId: String
    ) {
        if (changedObjectsCount > 0) {
            saveEvent(
                initiativeId = initiativeId,
                count = changedObjectsCount,
                type = InitiativeAiObjectEventType.MANUAL,
                userId = userId
            )
        }
    }

    /**
     * Сохраняет событие истории изменений связанных объектов.
     */
    private fun saveEvent(
        initiativeId: Long,
        count: Int,
        type: InitiativeAiObjectEventType,
        userId: String?
    ) {
        val initiative = aiAgentRepository
            .findById(initiativeId)
            .orElseThrow()

        historyRepository.save(
            InitiativeAiObjectHistoryEntity(
                initiative = initiative,
                fileUploadId = null,
                changedObjectsCount = count,
                eventType = type,
                createdBy = userId,
                createdByName = null
            )
        )
    }

    /**
     * Возвращает историю изменений связанных AI-объектов инициативы.
     *
     * История сортируется по createdAt DESC, id DESC.
     * ФИО редакторов получаются одним запросом в prm-auth.
     *
     * @param initiativeId идентификатор инициативы
     * @param page номер страницы, начиная с 0
     * @param size количество элементов на странице, от 1 до 100
     * @return страница истории изменений
     */
    fun getHistory(
        initiativeId: Long,
        page: Int,
        size: Int
    ): Page<MetaAiObjectHistoryResponse> {
        if (initiativeId <= 0 || page < 0 || size !in 1..100) {
            throw AiBadRequestException(
                errorCode = IncorrectInputValue,
                message = IncorrectInputValue
            )
        }

        aiAgentRepository.findByIdOrNull(initiativeId)
            ?.takeIf { it.disabled != true }
            ?: throw AiNotFoundException(
                errorCode = INITIATIVE_NOT_FOUND,
                message = messageProvider[INITIATIVE_NOT_FOUND]
            )

        val pageable = PageRequest.of(
            page,
            size,
            Sort.by(
                Sort.Order.desc("createdAt"),
                Sort.Order.desc("id")
            )
        )

        val historyPage = historyRepository
            .findByInitiativeId(initiativeId, pageable)

        val userIds = historyPage.content
            .mapNotNull { it.createdBy?.toLongOrNull() }
            .toSet()

        val usersById = if (userIds.isEmpty()) {
            emptyMap()
        } else {
            userAccountService.getUsersByIds(userIds)
        }

        return historyPage.map { history ->
            val userId = history.createdBy?.toLongOrNull()

            val editor = resolveEditor(
                history = history,
                userId = userId,
                usersById = usersById
            )

            MetaAiObjectHistoryResponse(
                id = history.id,
                eventAt = requireNotNull(history.createdAt) {
                    "Не указана дата события истории ${history.id}"
                },
                eventType = history.eventType,
                changedObjectsCount = history.changedObjectsCount,
                message = buildMessage(history),
                editor = editor
            )
        }
    }

    /**
     * Определяет редактора события истории.
     *
     * Для автоматической синхронизации редактором является META.
     * Для ручных изменений и файлового импорта используется
     * информация об исходном пользователе.
     */
    private fun resolveEditor(
        history: InitiativeAiObjectHistoryEntity,
        userId: Long?,
        usersById: Map<Long, UserAccountDto>
    ): String {
        if (history.eventType == InitiativeAiObjectEventType.META_SYNC) {
            return META_EDITOR
        }

        return userId
            ?.let { usersById[it] }
            ?.let { userAccount ->
                userAccountService.getFullName(userAccount)
            }
            ?: history.createdByName?.takeIf { it.isNotBlank() }
            ?: history.createdBy
            ?: ""
    }

    /**
     * Формирует пользовательское описание события истории.
     */
    private fun buildMessage(
        history: InitiativeAiObjectHistoryEntity
    ): String {
        val count = history.changedObjectsCount

        val objectWord = if (
            count % 10 == 1 && count % 100 != 11
        ) {
            "объекту"
        } else {
            "объектам"
        }

        return when (history.eventType) {
            InitiativeAiObjectEventType.FILE_IMPORT,
            InitiativeAiObjectEventType.META_SYNC ->
                "Получены новые сведения по $count $objectWord инициативы"

            InitiativeAiObjectEventType.MANUAL ->
                "Изменены КЭ связанных объектов инициативы: $count"
        }
    }

    private companion object {

        const val META_EDITOR = "META"

        const val AI_AGENT_STATUS_DIRECTORY = "ai_agent_status"

        const val CRITICALITY_DIRECTORY = "as_criticality_type"

        const val CONTROL_OBJECT_STATUS_DIRECTORY = "as_status_type"

        val SUPPORTED_NSI_DIRECTORIES = setOf(
            AI_AGENT_STATUS_DIRECTORY,
            CRITICALITY_DIRECTORY,
            CONTROL_OBJECT_STATUS_DIRECTORY
        )
    }
}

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
