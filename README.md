```java


PRM AI BACKEND — META / EDAS / NSI
ИСПРАВЛЕННЫЙ КОД V2 — БЕЗ LIQUIBASE

=====================================================================================
1. README.md
=====================================================================================

# PRM AI Backend — исправление синхронизации МЕТА, этап 2

Комплект V2 без Liquibase. Использовать только последний отдельно согласованный changeSet `extend-initiative-meta-ai-object-matching`. Комплект подготовлен по последней редакции документации (BE 4, 9–12, 15–21, 25–26, UC-3–5 и шаги 1–10 synchronizeByMetaAgentId), присланным исходникам и последнему согласованию объединить сервисы истории. Более раннее правило о сохранении привязки при возникновении неоднозначности не используется. Kafka, Feign и сохранение ошибок в prm-integr не меняются.

## Порядок переноса

1. Применить отдельно согласованный changeSet `extend-initiative-meta-ai-object-matching` (он не входит в этот архив). В БД: nullable `crossgoal`, `manual_ci_solution VARCHAR`, `uq_initiative_meta_active_guid`. Существующие индексы `idx_initiative_meta_ai_object_local_ci` и `idx_initiative_meta_ai_object_initiative_guid` остаются без изменений. Новый индекс `uq_initiative_meta_active_original_ci` не требуется и не используется. Если есть ранее привязанные MANUAL/FILE_IMPORT строки, precondition остановит миграцию: восстановить исходные КЭ из достоверных данных, не подменять их текущим EDAS КЭ.
2. Внести две правки Entity из `model/InitiativeMetaAiObjectEntity.patch.md`. Полный актуальный исходник Entity отсутствует в подборке, поэтому его остальные поля/аннотации не заменяются. Заменить enum `InitiativeAiObjectEventType`. В предоставленном DDL `event_type` — VARCHAR(32) без CHECK, поэтому для MANUAL дополнительная миграция не нужна. Не менять `source` существующих строк.
3. Заменить тела трёх репозиториев из `repositories/`, сохраняя исходные package/imports. В файлах содержатся все методы и вложенные проекции из последней присланной версии; если после неё появились другие методы, не удалять. Для `MetaAiAgentStateRepository` дан полный известный интерфейс; если в текущей ветке есть дополнительные методы, сохранить их. Точный исходный `findEnabledIdsByAgentJiraUrl` не изменяется: для синхронизации добавлен отдельный `findEnabledIdsByCrossgoalCandidate`.
4. Заменить сервисы `MetaAiObjectCrossgoalResolver`, `MetaAiObjectSynchronizationService`, `MetaAiAgentService`, `MetaControlObjectService`, `MetaAiObjectsHistoryService`. Не менять текущие `MetaPayloadMapper`, `MetaSnapshotVersionPolicy`, `MetaSnapshotLockService`, snapshot entities и контроллеры приёма сообщений. Важно: используем существующую транзакционную общую блокировку; проверить, что она действительно межинстансовая и удерживается до завершения транзакции.
5. После замены всех вызовов удалить старый `MetaAiObjectHistoryService` (единственное число). Новый контракт `writeMetaSyncEvents(before, initiativeIds)` намеренно не имеет старого overload с `Set<Long>`, иначе ошибочные подсчёты истории продолжат работать незаметно. Поискать все usages старого класса и методов. В тестах обновить MockK и ожидания.
6. Заменить тело `JiraNewInitiativeCreationService` (FR1): меняются только зависимости, порядок получения общей блокировки и вызов синхронизации/истории после сохранения Jira-связей; остальные методы сохранены из присланного исходника. Сбой META-обработки при таком варианте откатывает создание инициативы вместе с общей транзакцией — это сохранение текущего способа вызова, а не новый отдельный асинхронный механизм.
7. `MetaNsiService.kt` и `CiSolutionsUpdater.kt` — предлагаемые полные реализации на основе переданных контрактов и старого кода/тестов. Их актуальные полные исходники не предоставлены. Сверить package, импорты, сигнатуры и валидаторы с реальным проектом. Не затирать дополнительные проверки, которые уже есть в вашей ветке. Выполнить обязательные вызовы из `patches/IntegrationPoints.md`.
8. Перенести JUnit5/MockK тесты из `tests/`, включая обновлённый CiSolutionsUpdaterTest. Запустить сборку, Liquibase на тестовой БД и интеграционные сценарии.

## Импорты

В исходниках, присланных без package и imports, намеренно сохранены полные тела классов, а не придуманы неизвестные пути. Для файлов с пометкой о сохранении импорта заменять только тело класса, оставляя package и imports. Для CiSolutionsUpdaterTest дополнительно импортировать новые сервисы истории/блокировки и io.mockk.* при необходимости.

- `MetaAiObjectsHistoryService`: сохранить прежние импорты UserAccountService, UserAccountDto, DTO ответа, ошибок, history entity/repository, Spring Page и Kotlin extension `findByIdOrNull`. Добавить `org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate`, `org.springframework.transaction.annotation.Propagation`, `org.springframework.transaction.annotation.Transactional`, `ru.sber.prm.repository.InitiativeMetaAiObjectRepository`, `java.time.OffsetDateTime`, `java.time.ZoneOffset`. Убедиться, что JDBC template и JPA используют одну DataSource/транзакцию; это необходимо для корректного снимка истории после flush. Если конфигурация DataSource нестандартная, внедрить соответствующий bean.
- `JiraNewInitiativeCreationService`: заменить импорт `ru.sber.prm.service.meta.MetaAiObjectHistoryService` на `ru.sber.prm.service.meta.MetaAiObjectsHistoryService`, добавить `ru.sber.prm.service.meta.MetaSnapshotLockService`.
- `CiSolutionsUpdater`: сохранить импорты `UserInfoProvider`, сущностей, репозитория и проектных исключений/констант. Добавить `org.springframework.stereotype.Service`, `org.springframework.transaction.annotation.Propagation`, `org.springframework.transaction.annotation.Transactional`, `java.time.LocalDateTime`, `ru.sber.prm.service.meta.MetaAiObjectSynchronizationService`, `ru.sber.prm.service.meta.MetaAiObjectsHistoryService`, `ru.sber.prm.service.meta.MetaSnapshotLockService`, `ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus`. Константу `IncorrectInputValue` импортировать из того же места, что в существующем сервисе истории. Проверить сигнатуру `rawValue` — в варианте комплекта это `Any?` (совместимо с переданными тестами для коллекций строк и чисел).
- `MetaNsiService`: пути `MetaNsiValueId`, `MetaNsiValueEntity` и репозитория взяты по структуре пакетов других snapshots; уточнить фактические импорты в IDE.

## Что изменилось

| Требование | Реализация |
|---|---|
| BE 9 | Только новая версия AI с изменённым/очищенным ключом разрешает снять действующую связь. Сверяется сохранённый ключ relation, не текущий ключ Jira. |
| BE 21 | EDAS и локальные изменения сохраняют привязанный GUID в его инициативе; выполняют повторный поиск для свободных GUID. |
| Алгоритм 3–4 | Приоритет Jira; URL — fallback. Сравнение полного ключа, без склейки префиксов. |
| Алгоритм 6, 8, 9 | Сохраняется самостоятельный КЭ и ID локальной строки; автоматическая строка деактивируется при консолидации. Неоднозначность разделяет агентов и ручную строку, при устранении — объединяет обратно. |
| BE 11–12 | Старые и одинаковые версии не запускают синхронизацию или историю. |
| BE 12 | Частичный unique index на один активный GUID во всём Пульте; общая блокировка для всех писателей. |
| UC-3 / BE 18 | История по фактической разнице отображаемых данных и множеству изменённых objectId в каждой инициативе. Один META_SYNC на инициативу за операцию, не на каждое Kafka-сообщение. |
| UC-4 / BE 26 | Пустой массив снимает свободные КЭ; отсутствие поля — NO-OP. Защищённые строки остаются. Ручная история MANUAL. |
| BE 25 | DISTINCT и исключение пустых КЭ в запросах для GET/XLSX. |

## Принятые технические решения

- Исходный ручной КЭ хранится в `manual_ci_solution`; актуальный КЭ — `ci_solution`. Если ЕДАС меняет КЭ так, что исходная ручная строка больше не соответствует агенту, ручная строка остаётся самостоятельной, а агент получает отдельную автоматическую строку в той же инициативе. Если новый КЭ совпадает с другой единственной ручной строкой, агент сопоставляется с ней. Это реализация пересчёта старой и новой групп, а не снятие связи агента с инициативой.
- При переносе агента старая автоматическая строка деактивируется; не переносим ID старой инициативы в новую. Допустимо восстановить неактивную автоматическую строку того же GUID в целевой инициативе; повторная версия AI не запускает этот процесс.
- В истории сравниваем видимые поля до/после изменения. Технические времена и сырой JSON не участвуют. При фактической разнице обновляется `last_sync_at` действующей META-bound записи. При консолидации два затронутых objectId могут дать count=2. Для ручной операции количество — число добавленных и снятых локальных строк. Проверить соответствие формулировке финального API.
- NSI: идентификатор `ck_id`, название `cv_name`. При отсутствии версии принимаем первое состояние, последующие без версии не перезаписывают сохранённое; более новая датированная версия может заменить первую недатированную. Неактивность по `cl_deleted=true` или `cl_active != true`; это консервативный выбор для nullable признаков. Если источник допускает регулярные updates без даты, нужен согласованный fallback версии.
- Не подменяем полноценный контроль доступа: PATCH должен валидировать все поля до любых изменений; GET/history должны использовать существующую проверку права просмотра. Эти вызовы не представлены в исходниках целиком.
- Новые методы пересчёта используют MANDATORY; они не должны выполняться без внешней транзакции. Все участники, которые меняют связи, Jira-ключи и локальные КЭ, берут глобальную блокировку до row locks. Список мест подключения — в IntegrationPoints.

## Проверка

В текущей версии повторно скомпилированы resolver и synchronization service в изолированном Kotlin-окружении с простыми заменами Spring/JPA и репозиториев. Проверены предикаты всех трёх сохранённых/добавленных уникальных индексов на тестовых моделях строк (не на реальном PostgreSQL). Тесты MockK в комплекте не запускались. Успешно выполнены проверки приоритета ключей, двух GUID с одним КЭ, возврата к однозначному сопоставлению, сохранения связи при изменении Jira, сохранения исходного КЭ при изменении EDAS и переноса на новую инициативу. XML не включён в данный комплект. Это не заменяет сборку реального проекта, MockK-тесты и проверку транзакций/SQL на PostgreSQL.

### Обязательные интеграционные сценарии

| Сценарий | Ожидается |
|---|---|
| AI раньше инициативы | Только snapshot; после FR1 — действующая связь |
| AI раньше EDAS | PARTIAL; после EDAS — SYNCED |
| EDAS раньше AI, есть ручной КЭ | Доступны данные EDAS; после AI сохраняется ID локальной записи |
| Второй GUID на КЭ | Два GUID + свободная ручная строка; после исчезновения одного GUID оставшийся объединяется с ручной строкой |
| Jira-ключ изменён | Существующий GUID остаётся; свободные агенты проверяются |
| Новая AI-версия с изменённым/пустым ключом | Старая связь снимается; ручной КЭ остаётся |
| Старая/повторная AI или EDAS версия | Snapshot, связи, история и даты неизменны |
| Только status/description или EDAS release изменились | Событие META_SYNC, даже если проекционные поля прежние |
| EDAS изменяет данные двух агентов одной инициативы | Одно событие с количеством фактически изменённых строк |
| NSI добавлено/удалено | Технический код сохраняется, имя появляется/исчезает |
| PATCH без КЭ / с [] | NO-OP / снимаются только свободные КЭ |
| PATCH и META одновременно | Не более одной действующей связи GUID; защищённая строка не теряется |
| Повторный PATCH того же набора | Нет новой истории |
| Rollback ошибки в обработчике | Snapshot, связи и история откатываются вместе |

## Что не закрыто полностью

Нет полного Maven-проекта, актуального полного Entity, реализации PATCH/импорта/пользовательских GET и всех путей изменения Jira. Поэтому не утверждаем, что комплект целиком компилируется без адаптации или что интеграция готова к ПРОМ. Initial load требует надёжного признака завершения, переданного/доступного из prm-integr; переход PENDING_SYNC → NOT_FOUND_IN_META после проверки необходимо подключить к реальной реализации. Не изменяем Kafka в этом комплекте. Отдельно проверить реальные идентификаторы статусов фильтра «Активные» и миграцию legacy КЭ для GET/XLSX. Маппинг класса зрелости и ответственных не входит в текущий этап.

## Совместимость с последним changeSet

- Локальная уникальность `(initiative_id, ci_solution) WHERE meta_agent_guid IS NULL` включает неактивные строки. Поэтому повторное добавление восстанавливает существующую запись. Автоматическую строку при консолидации деактивируем и освобождаем GUID и КЭ; иначе старые уникальные индексы не позволят обогатить ручную строку.
- `manualCiSolution` отображается на VARCHAR без явного ограничения длины; не вводим новый лимит на длину КЭ в updater. Действующие в проекте валидаторы КЭ нужно сохранить.
- Проверка первоначального наполнения, GET, PATCH авторизация и Excel остаются точками интеграции, поскольку полные исходники не представлены. Устаревший комплект с XML не использовать.

=====================================================================================
2. model/InitiativeMetaAiObjectEntity.patch.md
=====================================================================================

# InitiativeMetaAiObjectEntity — изменение существующего класса

Полный актуальный исходник Entity не прислан. Сохранить все существующие поля, аннотации и аудит.
В основном конструкторе изменить поле `crossgoal`, сохраняя его положение при необходимости:

```kotlin
/** Ключ AI, по которому установлена действующая связь; у локальной строки может отсутствовать. */
@Column(name = "crossgoal", length = 255)
var crossgoal: String? = null,
```

Добавить в конец конструктора:

```kotlin
/** Исходный локальный КЭ, сохранённый до получения данных META/EDAS. */
@Column(name = "manual_ci_solution")
var manualCiSolution: String? = null,
```

Если `@Column` или `@Table` содержит прежние unique constraints, сверить их с миграцией.
Для каждого пути создания/восстановления локального КЭ (MANUAL/FILE_IMPORT) заполнять `manualCiSolution`.
META_SYNC не имеет исходного локального КЭ. При обновлении проекций его не изменять.

Существующее поле `ciSolution` и его тип не меняем: в БД оба КЭ имеют тип VARCHAR без указанного ограничения длины. Новую миграцию из предыдущего архива не использовать.

=====================================================================================
3. model/InitiativeAiObjectEventType.kt
=====================================================================================

package ru.sber.prm.entity.enums

/** Источник фактических изменений пользовательской истории. */
enum class InitiativeAiObjectEventType {
    FILE_IMPORT,
    META_SYNC,
    MANUAL
}

=====================================================================================
4. repositories/MetaAiAgentStateRepository.kt
=====================================================================================

package ru.sber.prm.repository.meta

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import java.util.UUID

/** Доступ к актуальным состояниям ИИ-агентов META. */
@Repository
interface MetaAiAgentStateRepository : JpaRepository<MetaAiAgentStateEntity, UUID> {

    /** Возвращает snapshots по полному нормализованному CROSSGOAL. */
    @Query("""
        SELECT agent FROM MetaAiAgentStateEntity agent
        WHERE UPPER(TRIM(agent.crossgoal)) = :crossgoal
    """)
    fun findAllByCrossgoal(@Param("crossgoal") crossgoal: String): List<MetaAiAgentStateEntity>

    /** Возвращает агентов, связанных с объектом управления EDAS. */
    fun findAllByModuleControlObjectId(moduleControlObjectId: UUID): List<MetaAiAgentStateEntity>

    // Если в текущей ветке добавлены другие методы, сохранить их.
}

=====================================================================================
5. repositories/InitiativeMetaAiObjectRepository.kt
=====================================================================================

/**
 * Доступ к связанным AI-объектам инициативы и их КЭ.
 */
@Repository
interface InitiativeMetaAiObjectRepository : JpaRepository<InitiativeMetaAiObjectEntity, Long> {

    /**
     * Возвращает активные значения КЭ инициативы для отображения в карточке.
     */
    @Query("""
        SELECT DISTINCT obj.ciSolution
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
          AND obj.isActive = true
          AND obj.ciSolution IS NOT NULL
          AND TRIM(obj.ciSolution) <> ''
        ORDER BY obj.ciSolution
    """)
    fun findActiveCiSolutionValuesByInitiativeId(@Param("initiativeId") initiativeId: Long): List<String>

    /**
     * Возвращает все связанные объекты инициативы с заполненным КЭ, включая деактивированные.
     */
    @Query("""
    SELECT obj
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id = :initiativeId
      AND obj.ciSolution IS NOT NULL
""")
    fun findAllWithCiSolutionByInitiativeId(@Param("initiativeId") initiativeId: Long): List<InitiativeMetaAiObjectEntity>

    /**
     * Пакетно загружает существующие объекты для предварительного сравнения
     * с данными Excel.
     *
     * Включает неактивные записи, поскольку они могут требовать восстановления.
     */
    @Query("""
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id IN :initiativeIds
          AND obj.ciSolution IN :ciSolutions
    """)
    fun findExistingForImport(
        @Param("initiativeIds") initiativeIds: Collection<Long>,
        @Param("ciSolutions") ciSolutions: Collection<String>
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает активные AI-объекты указанной инициативы по её CROSSGOAL.
     *
     * В выборку входят объекты с незаполненными дополнительными сведениями.
     */
    @Query("""
    SELECT obj
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id = :initiativeId
      AND obj.crossgoal = :crossgoal
      AND obj.isActive = true
    ORDER BY obj.id ASC
""")
    fun findActiveByInitiativeIdAndCrossgoal(
        @Param("initiativeId") initiativeId: Long,
        @Param("crossgoal") crossgoal: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает ID CROSSGOAL-инициатив на применимых стадиях,
     * у которых отсутствует хотя бы один активный AI-объект.
     *
     * Проверка выполняется одним запросом для набора инициатив.
     */
    @Query(
        value = """
            SELECT agent.id
            FROM ai_agent agent
            INNER JOIN status current_status
                ON current_status.id = agent.agent_status_id
            WHERE agent.id IN (:initiativeIds)
              AND current_status.code IN (:applicableStatusCodes)
              AND EXISTS (
                  SELECT 1
                  FROM jira_issue jira
                  WHERE jira.agent_id = agent.id
                    AND LOWER(jira.project) = LOWER(:crossgoalProject)
                    AND LOWER(jira.type) = 'initiative'
                    AND NULLIF(BTRIM(jira.jira_key), '') IS NOT NULL
              )
              AND NOT EXISTS (
                  SELECT 1
                  FROM initiative_meta_ai_object ai_object
                  WHERE ai_object.initiative_id = agent.id
                    AND ai_object.is_active IS TRUE
              )
        """,
        nativeQuery = true
    )
    fun findInitiativeIdsWithoutActiveAiObjects(
        @Param("initiativeIds") initiativeIds: Collection<Long>,
        @Param("applicableStatusCodes") applicableStatusCodes: Collection<String>,
        @Param("crossgoalProject") crossgoalProject: String
    ): List<Long>

    /**
     * Получает активные КЭ инициатив для выгрузки портфеля.
     */
    @Query("""
    SELECT DISTINCT
        obj.initiative.id AS initiativeId,
        obj.ciSolution AS ciSolution
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id IN :initiativeIds
      AND obj.isActive = true
      AND obj.ciSolution IS NOT NULL
      AND TRIM(obj.ciSolution) <> ''
    ORDER BY obj.initiative.id, obj.ciSolution
    """)
    fun findActiveCiSolutionsForExport(
        @Param("initiativeIds") initiativeIds: Collection<Long>
    ): List<InitiativeCiSolutionExportProjection>

    interface InitiativeCiSolutionExportProjection {
        val initiativeId: Long
        val ciSolution: String
    }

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

    /**
     * Возвращает действующие связи инициативы с указанным КЭ,
     * независимо от наличия связи с ИИ-агентом META.
     *
     * Используется для пересчёта неоднозначного сопоставления,
     * когда одному КЭ соответствуют несколько ИИ-агентов.
     */
    @Query(
        """
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.ciSolution = :ciSolution
        AND obj.isActive = true
        ORDER BY obj.id ASC
        """
    )
    fun findActiveByInitiativeIdAndCiSolution(
        @Param("initiativeId") initiativeId: Long,
        @Param("ciSolution") ciSolution: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает связи инициативы с указанным КЭ, включая деактивированные.
     *
     * Активные записи возвращаются первыми.
     */
    @Query(
        """
        SELECT obj
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.ciSolution = :ciSolution
        ORDER BY obj.isActive DESC, obj.id ASC
        """
    )
    fun findByInitiativeIdAndCiSolution(
        @Param("initiativeId") initiativeId: Long,
        @Param("ciSolution") ciSolution: String
    ): List<InitiativeMetaAiObjectEntity>

    /**
     * Возвращает ИИ-агентов META, связанных с инициативой действующими связями.
     */
    @Query(
        """
        SELECT DISTINCT obj.metaAgentGuid
        FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId
        AND obj.isActive = true
        AND obj.metaAgentGuid IS NOT NULL
        """
    )
    fun findActiveMetaAgentGuidsByInitiativeId(
        @Param("initiativeId") initiativeId: Long
    ): List<UUID>
    /** Все действующие строки инициативы независимо от сохранённого CROSSGOAL. */
    @Query("""
        SELECT obj FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.initiative.id = :initiativeId AND obj.isActive = true
        ORDER BY obj.id
    """)
    fun findActiveByInitiativeId(@Param("initiativeId") initiativeId: Long): List<InitiativeMetaAiObjectEntity>

    /** Ручные строки, для которых изменение EDAS может изменить отображаемые данные. */
    @Query("""
        SELECT DISTINCT obj.initiative.id FROM InitiativeMetaAiObjectEntity obj
        WHERE obj.isActive = true AND obj.metaAgentGuid IS NULL AND obj.ciSolution IN :ciSolutions
    """)
    fun findActiveLocalInitiativeIdsByCiSolutions(@Param("ciSolutions") ciSolutions: Set<String>): List<Long>
}

=====================================================================================
6. repositories/AIAgentRepository.kt
=====================================================================================

@Repository
interface AIAgentRepository : JpaRepository<AIAgentEntity, Long> {

    fun findFirstByAgentId(agentId: String): AIAgentEntity?

    /**
     * Возвращает данные инициатив для сопоставления их ключа с CROSSGOAL ИИ-агента META.
     *
     * Помимо ссылки на Jira-задачу загружает CROSSGOAL-ключи из jira_issue.
     */
    @Query(
        """
        SELECT a.id AS initiativeId, a.agentJiraUrl AS agentJiraUrl
        FROM AIAgentEntity a
        WHERE a.id IN :initiativeIds
    """
    )
    fun findCrossgoalSourcesByIds(
        @Param("initiativeIds") initiativeIds: Collection<Long>
    ): List<InitiativeCrossgoalSourceProjection>

    /**
     * Возвращает идентификаторы неархивных инициатив с указанной ссылкой на Jira-задачу.
     */
    @Query(
        """
        SELECT a.id
        FROM AIAgentEntity a
        WHERE a.agentJiraUrl = :agentJiraUrl
          AND a.disabled = false
        ORDER BY a.id ASC
    """
    )
    fun findEnabledIdsByAgentJiraUrl(
        @Param("agentJiraUrl") agentJiraUrl: String
    ): List<Long>

    /**
     * Возвращает кандидатов по ключу в Jira URL; точное сравнение выполняется resolver.
     */
    @Query(
        """
        SELECT a.id
        FROM AIAgentEntity a
        WHERE UPPER(a.agentJiraUrl) LIKE CONCAT('%', :crossgoal, '%')
          AND a.disabled = false
        ORDER BY a.id ASC
    """
    )
    fun findEnabledIdsByCrossgoalCandidate(
        @Param("crossgoal") crossgoal: String
    ): List<Long>

    @Query(
        value = """
    WITH filtered_agents AS (
        SELECT DISTINCT a.*,
        CASE WHEN a.deadline_expired = 'ontime' THEN 1
             WHEN a.deadline_expired = 'expiration' THEN 2
             WHEN a.deadline_expired = 'expired' THEN 3
             ELSE 4 END as deadline_priority
        FROM ai_agent a
        LEFT JOIN status s ON a.agent_status_id = s.id
        LEFT JOIN division d ON a.division_id = d.id
        LEFT JOIN block b1 ON d.block_id = b1.id
        LEFT JOIN block b2 ON a.block_id = b2.id
        LEFT JOIN implemented_platform ip ON a.id = ip.ai_agent_id
        LEFT JOIN platform p ON ip.platform_id = p.id
        LEFT JOIN program prgm ON a.program_id = prgm.id
        LEFT JOIN initiative_type ite ON a.agent_initiative_type = ite.code
        LEFT JOIN user_audience ua ON a.user_audience_code = ua.code
        LEFT JOIN agent_contact ac ON a.id = ac.agent_id
        LEFT JOIN jira_issue ji ON ji.agent_id = a.id AND LOWER(ji.project) = 'crossgoal'
        WHERE (
            (:archived AND a.archived_at IS NOT NULL)
            OR ((NOT :archived) AND a.disabled = :disabled AND a.archived_at IS NULL)
            )
            AND (
                :search IS NULL OR
                LOWER(a.agent_name) LIKE LOWER(CONCAT('%', :search, '%')) OR
                LOWER(a.agent_id) LIKE LOWER(CONCAT('%', :search, '%')) OR
                LOWER(a.agent_jira_url) LIKE LOWER(CONCAT('%', :search, '%')) OR
                LOWER(ji.jira_key) LIKE LOWER(CONCAT('%', :search, '%'))
            )
          AND (:terbankIds IS NULL OR a.terbank_id IN (:terbankIds))
          AND (COALESCE(:programCodes) IS NULL OR prgm.code IN (:programCodes))
          AND (COALESCE(:agentStatusCodes) IS NULL OR s.code IN (:agentStatusCodes))
          AND (COALESCE(:blockCodes) IS NULL OR (b2.code IN (:blockCodes) OR b1.code IN (:blockCodes)))
          AND (COALESCE(:divisionCodes) IS NULL OR d.code IN (:divisionCodes))
          AND (COALESCE(:initiativeTypes) IS NULL OR ite.code IN (:initiativeTypes))
          AND (COALESCE(:userAudiences) IS NULL OR ua.code IN (:userAudiences))
          AND (COALESCE(:platformCodes) IS NULL OR p.code IN (:platformCodes))
          AND (COALESCE(:deadlineExpiredIds) IS NULL OR a.deadline_expired IN (:deadlineExpiredIds))
          AND (:userId IS NULL OR a.owner_id = :userId OR ac.user_id = :userId)
          AND (:filterByDeviation = false OR a.id IN (:deviationInitiativeIds))
)
    SELECT * FROM filtered_agents
    ORDER BY
        CASE 
            WHEN :sortField = 'alphabet' AND :sortDirection = 'ASC' THEN LOWER(agent_name)
        END ASC,
        CASE 
            WHEN :sortField = 'alphabet' AND :sortDirection = 'DESC' THEN LOWER(agent_name)
        END DESC,
        CASE 
            WHEN :sortField = 'deadline_priority' AND :sortDirection = 'ASC' THEN deadline_priority
        END ASC NULLS LAST,
        CASE 
            WHEN :sortField = 'deadline_priority' AND :sortDirection = 'DESC' THEN deadline_priority
        END DESC NULLS LAST,
        CASE 
            WHEN :sortField = 'agent_effect_optimization' AND :sortDirection = 'ASC' THEN agent_effect_optimization
        END ASC NULLS LAST,
        CASE 
            WHEN :sortField = 'agent_effect_optimization' AND :sortDirection = 'DESC' THEN agent_effect_optimization
        END DESC NULLS LAST,
        CASE 
            WHEN :sortField = 'agent_effect_revenue' AND :sortDirection = 'ASC' THEN agent_effect_revenue
        END ASC NULLS LAST,
        CASE 
            WHEN :sortField = 'agent_effect_revenue' AND :sortDirection = 'DESC' THEN agent_effect_revenue
        END DESC NULLS LAST,
        LOWER(agent_name) ASC NULLS LAST,
        agent_id ASC
    """,
        countQuery = """
    SELECT COUNT(DISTINCT a.id)
    FROM ai_agent a
    LEFT JOIN status s ON a.agent_status_id = s.id
    LEFT JOIN division d ON a.division_id = d.id
    LEFT JOIN block b1 ON d.block_id = b1.id
    LEFT JOIN block b2 ON a.block_id = b2.id
    LEFT JOIN implemented_platform ip ON a.id = ip.ai_agent_id
    LEFT JOIN platform p ON ip.platform_id = p.id
    LEFT JOIN program prgm ON a.program_id = prgm.id
    LEFT JOIN initiative_type ite ON a.agent_initiative_type = ite.code
    LEFT JOIN user_audience ua ON a.user_audience_code = ua.code
    LEFT JOIN agent_contact ac ON a.id = ac.agent_id
    LEFT JOIN jira_issue ji ON ji.agent_id = a.id AND LOWER(ji.project) = 'crossgoal'
    WHERE (
        (:archived AND a.archived_at IS NOT NULL)
        OR ((NOT :archived) AND a.disabled = :disabled AND a.archived_at IS NULL)
        )
        AND (
            :search IS NULL OR
            LOWER(a.agent_name) LIKE LOWER(CONCAT('%', :search, '%')) OR
            LOWER(a.agent_id) LIKE LOWER(CONCAT('%', :search, '%')) OR
            LOWER(a.agent_jira_url) LIKE LOWER(CONCAT('%', :search, '%')) OR
            LOWER(ji.jira_key) LIKE LOWER(CONCAT('%', :search, '%'))
        )
      AND (:terbankIds IS NULL OR a.terbank_id IN (:terbankIds))
      AND (COALESCE(:programCodes) IS NULL OR prgm.code IN (:programCodes))
      AND (COALESCE(:agentStatusCodes) IS NULL OR s.code IN (:agentStatusCodes))
      AND (COALESCE(:blockCodes) IS NULL OR (b2.code IN (:blockCodes) OR b1.code IN (:blockCodes)))
      AND (COALESCE(:divisionCodes) IS NULL OR d.code IN (:divisionCodes))
      AND (COALESCE(:platformCodes) IS NULL OR p.code IN (:platformCodes))
      AND (COALESCE(:initiativeTypes) IS NULL OR ite.code IN (:initiativeTypes))
      AND (COALESCE(:userAudiences) IS NULL OR ua.code IN (:userAudiences))
      AND (COALESCE(:deadlineExpiredIds) IS NULL OR a.deadline_expired IN (:deadlineExpiredIds))
      AND (:userId IS NULL OR a.owner_id = :userId OR ac.user_id = :userId)
      AND (:filterByDeviation = false OR a.id IN (:deviationInitiativeIds))
    """,
        nativeQuery = true
    )
    fun findAll(
        @Param("search") search: String?,
        @Param("terbankIds") terbankIds: Collection<Long>?,
        @Param("programCodes") programCodes: Collection<String>?,
        @Param("agentStatusCodes") agentStatusCodes: Collection<String>?,
        @Param("blockCodes") blockCodes: Collection<String>?,
        @Param("divisionCodes") divisionCodes: Collection<String>?,
        @Param("platformCodes") platformCodes: Collection<String>?,
        @Param("initiativeTypes") initiativeTypes: Collection<String>?,
        @Param("userAudiences") userAudiences: Collection<String>?,
        @Param("disabled") disabled: Boolean,
        @Param("archived") archived: Boolean,
        @Param("deadlineExpiredIds") deadlineExpiredIds: Collection<String>?,
        @Param("userId") userId: Long?,
        @Param("sortField") sortField: String,
        @Param("sortDirection") sortDirection: String,
        @Param("filterByDeviation") filterByDeviation: Boolean,
        @Param("deviationInitiativeIds") deviationInitiativeIds: Collection<Long>,
        pageRequest: Pageable
    ): Page<AIAgentEntity>

    @Query(
        value = """
        SELECT DISTINCT a.id
        FROM ai_agent a
        LEFT JOIN status s ON a.agent_status_id = s.id
        LEFT JOIN division d ON a.division_id = d.id
        LEFT JOIN block b1 ON d.block_id = b1.id
        LEFT JOIN block b2 ON a.block_id = b2.id
        LEFT JOIN implemented_platform ip ON a.id = ip.ai_agent_id
        LEFT JOIN platform p ON ip.platform_id = p.id
        LEFT JOIN program prgm ON a.program_id = prgm.id
        LEFT JOIN initiative_type ite ON a.agent_initiative_type = ite.code
        LEFT JOIN user_audience ua ON a.user_audience_code = ua.code
        LEFT JOIN agent_contact ac ON a.id = ac.agent_id
        LEFT JOIN jira_issue ji ON ji.agent_id = a.id
        AND LOWER(ji.project) = 'crossgoal'
        WHERE (
            (:archived AND a.archived_at IS NOT NULL)
            OR ((NOT :archived) AND a.disabled = :disabled AND a.archived_at IS NULL)
            )
            AND (
            :search IS NULL
            OR LOWER(a.agent_name) LIKE LOWER(CONCAT('%', :search, '%'))
            OR LOWER(a.agent_id) LIKE LOWER(CONCAT('%', :search, '%'))
            OR LOWER(a.agent_jira_url) LIKE LOWER(CONCAT('%', :search, '%'))
            OR LOWER(ji.jira_key) LIKE LOWER(CONCAT('%', :search, '%'))
          )
          AND (:terbankIds IS NULL OR a.terbank_id IN (:terbankIds))
          AND (COALESCE(:programCodes) IS NULL OR prgm.code IN (:programCodes))
          AND (COALESCE(:agentStatusCodes) IS NULL OR s.code IN (:agentStatusCodes))
          AND (COALESCE(:blockCodes) IS NULL OR b2.code IN (:blockCodes) OR b1.code IN (:blockCodes))
          AND (COALESCE(:divisionCodes) IS NULL OR d.code IN (:divisionCodes))
          AND (COALESCE(:platformCodes) IS NULL OR p.code IN (:platformCodes))
          AND (COALESCE(:initiativeTypes) IS NULL OR ite.code IN (:initiativeTypes))
          AND (COALESCE(:userAudiences) IS NULL OR ua.code IN (:userAudiences))
          AND (COALESCE(:deadlineExpiredIds) IS NULL OR a.deadline_expired IN (:deadlineExpiredIds))
          AND (:userId IS NULL OR a.owner_id = :userId OR ac.user_id = :userId)
    """,
        nativeQuery = true,
    )
    fun findFilteredInitiativeIds(
        @Param("search") search: String?,
        @Param("terbankIds") terbankIds: Collection<Long>?,
        @Param("programCodes") programCodes: Collection<String>?,
        @Param("agentStatusCodes") agentStatusCodes: Collection<String>?,
        @Param("blockCodes") blockCodes: Collection<String>?,
        @Param("divisionCodes") divisionCodes: Collection<String>?,
        @Param("platformCodes") platformCodes: Collection<String>?,
        @Param("initiativeTypes") initiativeTypes: Collection<String>?,
        @Param("userAudiences") userAudiences: Collection<String>?,
        @Param("disabled") disabled: Boolean,
        @Param("archived") archived: Boolean,
        @Param("deadlineExpiredIds") deadlineExpiredIds: Collection<String>?,
        @Param("userId") userId: Long?
    ): Set<Long>

    @Query(
        """
        SELECT MAX(
                    CASE
                        WHEN (a.updated is null) or (a.created > a.updated) THEN a.created
                        ELSE a.updated
                END) 
        FROM AIAgentEntity a
    """
    )
    fun findMaxCreatedOrUpdatedDate(): LocalDateTime?

    fun findAllByDisabledIsFalse(): List<AIAgentEntity>

    @Query(
        """
        SELECT NEW ru.sber.prm.repository.AgentStatusCountDTO(
            a.division.id,
            a.agentStatus.id,
            COUNT(a.agentStatus.id),
            CAST(a.deadlineExpired AS string),
            COUNT(a.deadlineExpired))
        FROM 
            AIAgentEntity a
        WHERE a.disabled != TRUE 
            AND (((:divisionId IS NULL)) OR (a.division.id = (:divisionId)))
            AND (((:programId IS NULL)) OR (a.program.id = (:programId)))
        GROUP BY 
            a.division.id,
            a.agentStatus.id,
            a.deadlineExpired
    """
    )
    fun findAgentStatusCounts(
        @Param("divisionId") divisionId: Long?,
        @Param("programId") programId: Long?
    ): List<AgentStatusCountDTO>

    @EntityGraph(
        attributePaths = [
            "initiativeType",
            "division",
            "block",
            "agentStatus",
            "processes",
            "enablers",
            "involvedResource",
            "agentStrategies",
            "agentStrategies.strategy"
        ]
    )
    @Query(
        """
    SELECT a
        FROM AIAgentEntity a 
        WHERE a.agentId LIKE '%PULT%'
        AND a.jiraStatus = 'pending'
        AND a.disabled != true
        ORDER BY a.id
    """
    )
    fun findAllWithPultIdAndPending(): List<AIAgentEntity>

    @Modifying
    @Transactional
    @Query(
        """
        update AIAgentEntity a
        set a.jiraStatus = coalesce(:#{#dto.jiraStatus}, a.jiraStatus), 
            a.jiraErrorCount = coalesce(:#{#dto.jiraErrorCount}, a.jiraErrorCount), 
            a.jiraUpdated = coalesce(:#{#dto.jiraUpdated}, a.jiraUpdated) 
        where a.id = :#{#dto.id}
    """
    )
    fun updateJiraSyncStatus(@Param("dto") dto: JiraSyncStatusDto)

    @Query(
        """
        SELECT a
        FROM AIAgentEntity a
        WHERE a.agentId NOT LIKE '%PULT%'
        AND a.agentJiraUrl LIKE '%CROSSGOAL-%'
        AND a.disabled != true
        ORDER BY a.id
    """
    )
    fun findAllWithPultIdAndCrossgoalPageable(pageable: Pageable): Page<AIAgentEntity>

    fun findAllByAgentIdIn(agentIds: Collection<String>): List<AIAgentEntity>

    /** Отдельные запросы: одновременный fetch нескольких коллекций создаёт cartesian explosion. */
    @Query("SELECT DISTINCT a FROM AIAgentEntity a LEFT JOIN FETCH a.platforms WHERE a.id IN :ids")
    fun fetchPlatformsForExcelImport(@Param("ids") ids: Collection<Long>): List<AIAgentEntity>

    @Query("SELECT DISTINCT a FROM AIAgentEntity a LEFT JOIN FETCH a.involvedResource WHERE a.id IN :ids")
    fun fetchResourcesForExcelImport(@Param("ids") ids: Collection<Long>): List<AIAgentEntity>

    @Query("SELECT DISTINCT a FROM AIAgentEntity a LEFT JOIN FETCH a.agentContact WHERE a.id IN :ids")
    fun fetchContactsForExcelImport(@Param("ids") ids: Collection<Long>): List<AIAgentEntity>

    @EntityGraph(
        attributePaths = [
            "initiativeType",
            "division",
            "block",
            "agentStatus",
            "processes",
            "enablers",
            "involvedResource",
            "agentStrategies",
            "agentStrategies.strategy"]
    )
    @Query(
        """
    SELECT DISTINCT a
    FROM AIAgentEntity a
    WHERE a.jiraStatus = 'pendingUpdate'
    AND NOT (a.disabled = true AND a.archivedAt IS NULL)
    ORDER BY a.id
    """
    )
    fun findAllPendingJiraUpdate(): List<AIAgentEntity>

    @Query(
        """
    SELECT a
    FROM AIAgentEntity a
    WHERE a.jiraStatus = 'inProgress'
    ORDER BY a.id
    """
    )
    fun findAllWithJiraStatusInProgress(): List<AIAgentEntity>

    @Query(
        value = """
        SELECT *
        FROM ai_agent
        WHERE id = :id
        FOR UPDATE
    """, nativeQuery = true
    )
    fun findByIdForUpdate(@Param("id") id: Long): AIAgentEntity?

    @Query(
        """
        select
            agent.id as initiativeId,
            status.code as statusCode,
            status.ordering as statusOrdering
        from AIAgentEntity agent
        left join agent.agentStatus status
        where agent.id in :initiativeIds
    """
    )
    fun findInitiativeStatuses(@Param("initiativeIds") initiativeIds: Collection<Long>): List<InitiativeStatusProjection>

    @Query(
        """
    select
        a.id as id,
        a.agentId as agentId
    from AIAgentEntity a
    where a.agentId is not null
      and a.agentId not like '%PULT%'
      and (a.importStatus is null or a.importStatus <> 'blocked')
    """
    )
    fun findAllImportManagedNonPultAgentRefs(): List<AgentImportRefProjection>

    @Modifying
    @Query(
        """
        update AIAgentEntity a
        set a.disabled = true
        where a.id in :ids
        """
    )
    fun disableByIds(@Param("ids") ids: Collection<Long>): Int

    /**
     * Возвращает коды бизнес-процессов (process.shortName) выгружаемых инициатив.
     *
     * Один запрос на всю выгрузку вместо обхода ленивой коллекции processes.
     */
    @Query(
        """
        SELECT agent.id AS initiativeId,
               process.shortName AS processCode
        FROM AIAgentEntity agent
        JOIN agent.processes process
        WHERE agent.id IN :initiativeIds
    """
    )
    fun findBusinessProcessCodesForRegistryExport(
        @Param("initiativeIds") initiativeIds: Collection<Long>
    ): List<InitiativeProcessCodeExportProjection>
}


data class AgentStatusCountDTO(
    val divisionId: Long?,
    val agentStatusId: Long?,
    val statusCount: Long,
    val deadlineExpired: String?,
    val expiredCount: Long?
)

interface InitiativeStatusProjection {
    val initiativeId: Long
    val statusCode: String?
    val statusOrdering: Long?
}

interface AgentImportRefProjection {
    val id: Long
    val agentId: String
}

interface InitiativeProcessCodeExportProjection {
    val initiativeId: Long
    val processCode: String?
}

/**
 * Минимальные данные инициативы, необходимые для определения её CROSSGOAL.
 */
interface InitiativeCrossgoalSourceProjection {
    val initiativeId: Long
    val agentJiraUrl: String?
}

=====================================================================================
7. repositories/JiraIssueRepository.kt
=====================================================================================

@Repository
interface JiraIssueRepository : JpaRepository<JiraIssueEntity, Long> {

    @Query("SELECT j FROM JiraIssueEntity j WHERE j.agent.id = :agentId AND j.type = :type")
    fun findByAgentIdAndType(@Param("agentId") agentId: Long, @Param("type") type: String): JiraIssueEntity?

    @Query("SELECT j FROM JiraIssueEntity j WHERE j.agent.id = :agentId AND j.type = :type AND j.project = :project")
    fun findByAgentIdAndTypeAndProject(
        @Param("agentId") agentId: Long,
        @Param("type") type: String,
        @Param("project") project: String,
    ): List<JiraIssueEntity>

    @Query(
        """
        SELECT j
        FROM JiraIssueEntity j
        WHERE j.agent.id = :agentId
        AND j.qualityGate.type = :qualityGateType
        AND ((:qualityGateType = 'status' AND j.qualityGate.status.code = :code)
            OR (:qualityGateType = 'quality_gate' AND j.qualityGate.code = :code))
        AND j.jiraKey IS NOT NULL
    """)
    fun findByAgentIdAndTypeAndCode(
        @Param("agentId") agentId: Long,
        @Param("code") code: String,
        @Param("qualityGateType") qualityGateType: QualityGateType,
    ): List<JiraIssueEntity>

    @Query("SELECT j FROM JiraIssueEntity j WHERE j.parentId = :parentId AND j.type = :type")
    fun findAllByParentIdAndType(@Param("parentId") parentId: Long, @Param("type") type: String): List<JiraIssueEntity>

    fun findAllByAgentIdAndJiraKeyIn(
        agentId: Long,
        jiraKeys: Collection<String>,
    ): List<JiraIssueEntity>

    fun existsByAgentIdAndTypeAndProject(agentId: Long, type: String, project: String): Boolean

    fun findAllByAgentIdAndType(agentId: Long, type: String): List<JiraIssueEntity>

    @Query(
        """
        select distinct jiraIssue.agent.id
        from JiraIssueEntity jiraIssue
        where jiraIssue.agent.id in :initiativeIds
          and lower(jiraIssue.project) = 'gigausage'
          and jiraIssue.jiraKey is not null
          and trim(jiraIssue.jiraKey) <> ''
    """
    )
    fun findInitiativeIdsWithValidGigaUsage(
        @Param("initiativeIds")
        initiativeIds: Collection<Long>,
    ): Set<Long>

    @Query(
    """
    select
        jiraIssue.agent.id as agentId,
        jiraIssue.jiraUrl as jiraUrl
    from JiraIssueEntity jiraIssue
    where jiraIssue.agent.id in :initiativeIds
      and lower(jiraIssue.project) = 'crossgoal'
      and jiraIssue.type = 'initiative'
      and jiraIssue.jiraUrl is not null
      and trim(jiraIssue.jiraUrl) <> ''
    """
    )
    fun findCrossgoalJiraUrls(@Param("initiativeIds")
    initiativeIds: Collection<Long>,
    ): List<CrossgoalJiraUrlProjection>

    @Query("""
        SELECT jiraIssue.agent.id AS agentId, jiraIssue.jiraKey AS jiraKey
        FROM JiraIssueEntity jiraIssue
        WHERE LOWER(jiraIssue.project) = 'crossgoal'
          AND jiraIssue.type = 'initiative'
          AND UPPER(TRIM(jiraIssue.jiraKey)) IN :jiraKeys
          AND jiraIssue.agent.disabled = false
    """)
    fun findAgentIdsByCrossgoalKeys(
        @Param("jiraKeys") jiraKeys: Set<String>
    ): List<CrossgoalAgentIdProjection>

    /**
     * Одним запросом загружает сохранённые Task текущей страницы Jira Search.
     *
     * Вместе с Task загружает инициативу, quality gate и связанный статус:
     * обработка страницы не должна обращаться к ленивым связям по одной Task.
     */
    @Query(
        """
    select distinct issue
    from JiraIssueEntity issue
    join fetch issue.agent agent
    left join fetch issue.qualityGate qualityGate
    left join fetch qualityGate.status
    where issue.jiraKey in :jiraKeys
      and issue.type = :taskType
      and lower(issue.project) = 'crossgoal'
    """
    )
    fun findMonitoringTasksForUpdate(
        @Param("jiraKeys") jiraKeys: Collection<String>,
        @Param("taskType") taskType: String,
    ): List<JiraIssueEntity>

    /**
     * Загружает все сохранённые этапы инициативы перед повторным GET из Jira.
     *
     * Используются только Task, связанные с quality gate типа status.
     */
    @Query(
        """
    select distinct issue
    from JiraIssueEntity issue
    join fetch issue.qualityGate qualityGate
    left join fetch qualityGate.status
    where issue.agent.id = :agentId
      and issue.type = :taskType
      and lower(issue.project) = 'crossgoal'
      and qualityGate.type = :stageType
    """
    )
    fun findStageTasksForUpdate(
        @Param("agentId") agentId: Long,
        @Param("taskType") taskType: String,
        @Param("stageType") stageType: QualityGateType,
    ): List<JiraIssueEntity>

    /**
     * Возвращает CROSSGOAL-ключи инициативы.
     *
     * Используются записи Jira проекта CROSSGOAL с типом initiative.
     */
    @Query("""
    SELECT j.jiraKey
    FROM JiraIssueEntity j
    WHERE j.agent.id = :initiativeId
      AND LOWER(j.project) = 'crossgoal'
      AND j.type = 'initiative'
      AND j.jiraKey IS NOT NULL
      AND TRIM(j.jiraKey) <> ''
    ORDER BY j.id ASC
    """)
    fun findCrossgoalKeysByInitiativeId(
        @Param("initiativeId") initiativeId: Long
    ): List<String>

    /**
     * Возвращает CROSSGOAL-ключи для набора инициатив.
     *
     * Используется при определении эффективного ключа инициативы
     * в процессе синхронизации с META.
     */
    @Query("""
    SELECT j.agent.id AS initiativeId, j.jiraKey AS jiraKey
    FROM JiraIssueEntity j
    WHERE j.agent.id IN :initiativeIds
      AND LOWER(j.project) = 'crossgoal'
      AND j.type = 'initiative'
      AND j.jiraKey IS NOT NULL
      AND TRIM(j.jiraKey) <> ''
    ORDER BY j.id ASC
    """)
    fun findCrossgoalKeysByInitiativeIds(
        @Param("initiativeIds") initiativeIds: Collection<Long>
    ): List<InitiativeCrossgoalKeyProjection>

}

interface CrossgoalAgentIdProjection {
    val agentId: Long
    val jiraKey: String
}

interface CrossgoalJiraUrlProjection {
    val agentId: Long
    val jiraUrl: String
}

interface InitiativeCrossgoalKeyProjection {
    val initiativeId: Long
    val jiraKey: String
}

=====================================================================================
8. services/MetaAiObjectCrossgoalResolver.kt
=====================================================================================

package ru.sber.prm.service.meta

/** Определяет эффективный ключ инициативы по приоритету Jira, затем URL. */
object MetaAiObjectCrossgoalResolver {
    private val keyPattern = Regex("^(CROSSGOAL|CROSSGOALD)-\\d+$")
    private val browsePattern = Regex("/browse/([^/?#]+)(?:[/?#]|$)", RegexOption.IGNORE_CASE)

    /** Несколько различных Jira-ключей означают неоднозначность, а не fallback на URL. */
    fun resolve(jiraKeys: Set<String>, agentJiraUrl: String?): String? {
        val validKeys = jiraKeys.mapNotNull(::normalize).toSet()
        if (validKeys.size > 1) return null
        return validKeys.singleOrNull() ?: extractKeyFromUrl(agentJiraUrl)
    }

    /** Принимает целый ключ либо сегмент задачи стандартного Jira URL. */
    fun extractKeyFromUrl(agentJiraUrl: String?): String? {
        val value = agentJiraUrl?.trim() ?: return null
        normalize(value)?.let { return it }
        val uri = runCatching { java.net.URI(value) }.getOrNull() ?: return null
        if (uri.scheme?.lowercase() !in setOf("http", "https") || uri.host == null) return null
        return normalize(browsePattern.find(uri.path.orEmpty())?.groupValues?.get(1))
    }

    /** Префиксы CROSSGOAL и CROSSGOALD не взаимозаменяемы. */
    fun normalize(key: String?): String? = key?.trim()?.uppercase(java.util.Locale.ROOT)
        ?.takeIf { keyPattern.matches(it) }
}

=====================================================================================
9. services/MetaAiObjectSynchronizationService.kt
=====================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset
import java.util.UUID

/**
 * Пересчитывает связи по актуальным snapshots (BE 4, 9–12, 21).
 * Действующую связь агента снимает только принятая новая версия AI с изменённым ключом.
 * Отвязка ручной строки при неоднозначности не снимает связь самого агента с инициативой.
 * Вызывается внутри транзакции под общей блокировкой, до записи истории.
 */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectSynchronizationService(
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val jiraIssueRepository: JiraIssueRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService
) {
    /** Вызывать исключительно после принятия новой версии AI. */
    fun synchronizeByMetaAgentId(metaAgentGuid: UUID): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val affected = linkedSetOf<Long>()
        synchronizeAgent(metaAgentGuid, allowDetach = true, affected = affected)
        reconcileInitiatives(affected)
        return affected
    }

    /** EDAS обновляет проекции, но не переносит существующий GUID между инициативами. */
    fun synchronizeByControlObjectGuid(controlObjectGuid: UUID): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val affected = linkedSetOf<Long>()
        metaAiAgentStateRepository.findAllByModuleControlObjectId(controlObjectGuid)
            .map { it.metaAgentGuid }.distinct().sorted().forEach {
                synchronizeAgent(it, allowDetach = false, affected = affected)
            }
        reconcileInitiatives(affected)
        return affected
    }

    /** Повторный поиск для свободных GUID при изменении ключей ПУЛЬТа. */
    fun synchronizeByCrossgoals(crossgoals: Set<String>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val affected = linkedSetOf<Long>()
        findAgentsByKeys(crossgoals).forEach { synchronizeAgent(it, false, affected) }
        reconcileInitiatives(affected)
        return affected
    }

    /** Пересчитывает старые и новые группы после PATCH или изменения Jira. */
    fun synchronizeByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> {
        metaSnapshotLockService.lockSynchronization()
        val affected = linkedSetOf(initiativeId)
        val guids = initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(initiativeId) +
            findAgentsByKeys(crossgoals + listOfNotNull(resolveEffectiveCrossgoal(initiativeId)))
        guids.distinct().sorted().forEach { synchronizeAgent(it, false, affected) }
        reconcileInitiatives(affected)
        return affected
    }

    /** Инициативы, чьё отображаемое состояние может измениться при принятии AI. */
    fun affectedByAi(guid: UUID, crossgoal: String?): Set<Long> =
        (initiativeMetaAiObjectRepository.findInitiativeIdsByMetaAgentGuid(guid) + findInitiativeCandidates(crossgoal)).toSet()

    /** Учитывает ручные строки по старому и новому КЭ даже при отсутствии AI. */
    fun affectedByEdas(guid: UUID, ciSolutions: Set<String>): Set<Long> =
        (metaAiAgentStateRepository.findAllByModuleControlObjectId(guid)
            .flatMap { affectedByAi(it.metaAgentGuid, it.crossgoal) } +
            (if (ciSolutions.isEmpty()) emptyList() else initiativeMetaAiObjectRepository.findActiveLocalInitiativeIdsByCiSolutions(ciSolutions))).toSet()

    /** Область истории для изменения ключа или локального КЭ. */
    fun affectedByInitiative(initiativeId: Long, crossgoals: Set<String>): Set<Long> {
        val relatedGuids = initiativeMetaAiObjectRepository.findActiveMetaAgentGuidsByInitiativeId(initiativeId)
        val candidateGuids = findAgentsByKeys(crossgoals + listOfNotNull(resolveEffectiveCrossgoal(initiativeId)))
        return (listOf(initiativeId) + (relatedGuids + candidateGuids).distinct().flatMap { guid ->
            metaAiAgentStateRepository.findById(guid).orElse(null)
                ?.let { affectedByAi(guid, it.crossgoal) }.orEmpty()
        }).toSet()
    }

    /** Jira имеет приоритет над ссылкой; разные Jira-ключи дают неоднозначность. */
    @Transactional(readOnly = true)
    fun resolveEffectiveCrossgoal(initiativeId: Long): String? {
        val keys = jiraIssueRepository.findCrossgoalKeysByInitiativeIds(listOf(initiativeId))
            .map { it.jiraKey }.toSet()
        val url = aiAgentRepository.findCrossgoalSourcesByIds(listOf(initiativeId))
            .firstOrNull()?.agentJiraUrl
        return MetaAiObjectCrossgoalResolver.resolve(keys, url)
    }

    private fun findAgentsByKeys(keys: Set<String>): List<UUID> = keys
        .mapNotNull(MetaAiObjectCrossgoalResolver::normalize).distinct()
        .flatMap { metaAiAgentStateRepository.findAllByCrossgoal(it) }
        .map { it.metaAgentGuid }.distinct().sorted()

    /** Сначала ищет кандидатов, затем сравнивает целый вычисленный ключ. */
    private fun findInitiativeId(key: String?): Long? = findInitiativeCandidates(key).singleOrNull()

    private fun findInitiativeCandidates(key: String?): List<Long> {
        val crossgoal = MetaAiObjectCrossgoalResolver.normalize(key) ?: return emptyList()
        val candidates = jiraIssueRepository.findAgentIdsByCrossgoalKeys(setOf(crossgoal)).map { it.agentId } +
            aiAgentRepository.findEnabledIdsByCrossgoalCandidate(crossgoal)
        return candidates.distinct().filter { resolveEffectiveCrossgoal(it) == crossgoal }
    }

    /** Сохраняет существующую инициативу при пересчётах, не инициированных новой версией AI. */
    private fun synchronizeAgent(guid: UUID, allowDetach: Boolean, affected: MutableSet<Long>) {
        val agent = metaAiAgentStateRepository.findById(guid).orElse(null) ?: return
        val key = MetaAiObjectCrossgoalResolver.normalize(agent.crossgoal)
        var relation = initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(guid)
            .filter { it.isActive }.singleOrNullChecked()
        if (relation != null) {
            val initiativeId = requireNotNull(relation.initiative).id
            aiAgentRepository.findByIdForUpdate(initiativeId)
            affected.add(initiativeId)
            if (allowDetach && (key == null || key != MetaAiObjectCrossgoalResolver.normalize(relation.crossgoal))) {
                releaseRelation(relation)
                initiativeMetaAiObjectRepository.flush()
                relation = null
            }
        }
        if (relation != null) {
            val initiative = requireNotNull(relation.initiative)
            val storedKey = requireNotNull(relation.crossgoal)
            updateRelation(relation, initiative, agent, storedKey)
            return
        }
        val initiativeId = findInitiativeId(key) ?: return
        val initiative = aiAgentRepository.findByIdForUpdate(initiativeId)?.takeIf { it.disabled != true } ?: return
        affected.add(initiativeId)
        createAutomaticRelation(initiative, agent, requireNotNull(key))
    }

    /** При снятии связи локальная строка остаётся, автоматическая становится неактивной. */
    private fun releaseRelation(relation: InitiativeMetaAiObjectEntity) {
        if (relation.source == InitiativeMetaAiObjectSource.META_SYNC) {
            relation.isActive = false
            relation.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        } else {
            relation.ciSolution = requireNotNull(relation.manualCiSolution) { "Missing original local CI: ${relation.id}" }
            relation.metaAgentGuid = null
            relation.crossgoal = null
            relation.name = null
            relation.isAgent = null
            relation.gigausage = null
            relation.metaLink = null
            relation.syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        }
        relation.lastSyncAt = null
        relation.updatedBy = null
        relation.updatedAt = LocalDateTime.now()
    }

    /** Создаёт или восстанавливает автоматическую строку только в целевой инициативе. */
    private fun createAutomaticRelation(initiative: AIAgentEntity, agent: MetaAiAgentStateEntity, key: String) {
        val existing = initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(agent.metaAgentGuid)
            .firstOrNull { !it.isActive && it.initiative?.id == initiative.id && it.source == InitiativeMetaAiObjectSource.META_SYNC }
        val relation = existing ?: InitiativeMetaAiObjectEntity(
            initiative = initiative, crossgoal = key, ciSolution = null, source = InitiativeMetaAiObjectSource.META_SYNC,
            isActive = true, metaAgentGuid = agent.metaAgentGuid, syncStatus = InitiativeMetaAiObjectSyncStatus.PARTIAL, updatedAt = LocalDateTime.now()
        )
        updateRelation(relation, initiative, agent, key)
        if (existing == null) {
            relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)
            initiativeMetaAiObjectRepository.save(relation)
        }
    }

    /** Обновляет только проекционные поля; исходный локальный КЭ неизменяем при META-bound. */
    private fun updateRelation(relation: InitiativeMetaAiObjectEntity, initiative: AIAgentEntity, agent: MetaAiAgentStateEntity, key: String) {
        val ci = agent.moduleControlObjectId?.let { metaControlObjectStateRepository.findById(it).orElse(null) }
            ?.serviceDeskId?.takeIf { it.isNotBlank() }
        val status = if (ci == null) InitiativeMetaAiObjectSyncStatus.PARTIAL else InitiativeMetaAiObjectSyncStatus.SYNCED
        if (relation.initiative?.id == initiative.id && relation.crossgoal == key && relation.metaAgentGuid == agent.metaAgentGuid &&
            relation.ciSolution == ci && relation.name == agent.name && relation.isAgent == agent.isAgent &&
            relation.gigausage == agent.gigausage && relation.metaLink == null && relation.syncStatus == status && relation.isActive) return
        relation.initiative = initiative
        relation.crossgoal = key
        relation.metaAgentGuid = agent.metaAgentGuid
        relation.ciSolution = ci
        relation.name = agent.name
        relation.isAgent = agent.isAgent
        relation.gigausage = agent.gigausage
        // Ссылка МЕТА формируется в GET по GUID и конфигурации, не из старого локального значения.
        relation.metaLink = null
        relation.syncStatus = status
        relation.isActive = true
        relation.updatedBy = null
        relation.updatedAt = LocalDateTime.now()
        relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)
    }

    /** Пересчитывает обе группы КЭ через полный набор действующих строк затронутой инициативы. */
    private fun reconcileInitiatives(initiativeIds: Set<Long>) {
        initiativeMetaAiObjectRepository.flush()
        initiativeIds.sorted().forEach { initiativeId ->
            aiAgentRepository.findByIdForUpdate(initiativeId) ?: return@forEach
            reconcileLocalObjects(initiativeId)
        }
    }

    /**
     * Два этапа: освобождаем ручные строки без единственного кандидата, затем объединяем
     * единственную локальную строку и единственного агента. GUID агента не теряется.
     */
    private fun reconcileLocalObjects(initiativeId: Long) {
        var rows = initiativeMetaAiObjectRepository.findActiveByInitiativeId(initiativeId)
        val boundLocal = rows.filter { it.source != InitiativeMetaAiObjectSource.META_SYNC && it.metaAgentGuid != null }
        // Считаем кандидатов до мутаций, иначе освобождение первой строки исказит
        // оценку неоднозначности следующей строки в той же группе.
        val agentCountByCi = rows.filter { it.metaAgentGuid != null }.groupingBy { it.ciSolution }.eachCount()
        for (local in boundLocal) {
            val originalCi = requireNotNull(local.manualCiSolution)
            val count = agentCountByCi[originalCi] ?: 0
            if (local.ciSolution == originalCi && count == 1) continue
            val guid = requireNotNull(local.metaAgentGuid)
            val agent = metaAiAgentStateRepository.findById(guid).orElseThrow()
            val initiative = requireNotNull(local.initiative)
            val key = requireNotNull(local.crossgoal)
            releaseRelation(local)
            initiativeMetaAiObjectRepository.flush()
            createAutomaticRelation(initiative, agent, key)
        }
        initiativeMetaAiObjectRepository.flush()
        rows = initiativeMetaAiObjectRepository.findActiveByInitiativeId(initiativeId)
        val freeLocals = rows.filter { it.source != InitiativeMetaAiObjectSource.META_SYNC && it.metaAgentGuid == null }
        for (local in freeLocals) {
            val ci = local.ciSolution?.takeIf { it.isNotBlank() } ?: continue
            val candidates = rows.filter { it.metaAgentGuid != null && it.ciSolution == ci }
            val automatic = candidates.singleOrNull()?.takeIf { it.source == InitiativeMetaAiObjectSource.META_SYNC } ?: continue
            val guid = requireNotNull(automatic.metaAgentGuid)
            val agent = metaAiAgentStateRepository.findById(guid).orElseThrow()
            val key = requireNotNull(automatic.crossgoal)
            // Освобождаем GUID до обновления локальной строки из-за уникальных индексов.
            // Старый UNIQUE (initiative_id, meta_agent_guid) действует и для неактивных строк.
            // Поэтому при консолидации освобождаем GUID; старый индекс локального КЭ
            // также действует для неактивных строк, поэтому освобождаем и ciSolution.
            automatic.isActive = false
            automatic.metaAgentGuid = null
            automatic.ciSolution = null
            automatic.lastSyncAt = null
            automatic.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
            automatic.updatedAt = LocalDateTime.now()
            initiativeMetaAiObjectRepository.flush()
            local.manualCiSolution = ci
            updateRelation(local, requireNotNull(local.initiative), agent, key)
            initiativeMetaAiObjectRepository.flush()
        }
    }

    private fun <T> List<T>.singleOrNullChecked(): T? {
        check(size <= 1) { "More than one active relation for META GUID" }
        return singleOrNull()
    }
}

=====================================================================================
10. services/MetaAiObjectsHistoryService.kt
=====================================================================================

// Сохранить package и все существующие imports; добавить перечисленные в README.
/** Читает и записывает фактическую историю связанных AI-объектов. */
@Service
class MetaAiObjectsHistoryService(
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository,
    private val userAccountService: UserAccountService,
    private val messageProvider: MessageProvider,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val jdbcTemplate: NamedParameterJdbcTemplate
) {

    /** Отображаемое состояние строки, без технических времён обработки и raw payload. */
    data class VisibleObject(val initiativeId: Long, val objectId: Long, val data: String)

    /**
     * Снимок пользовательских данных до/после изменения. Использует текущую транзакцию
     * и предварительно flush JPA, чтобы SQL увидел сохранённые в ней изменения.
     * Только затронутые инициативы, без полного сканирования истории.
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun captureVisibleState(initiativeIds: Set<Long>): Map<Long, VisibleObject> {
        if (initiativeIds.isEmpty()) return emptyMap()
        initiativeMetaAiObjectRepository.flush()
        return jdbcTemplate.query(VISIBLE_STATE_SQL, mapOf("initiativeIds" to initiativeIds)) { rs, _ ->
            VisibleObject(rs.getLong("initiative_id"), rs.getLong("object_id"), rs.getString("visible_data"))
        }.associateBy { it.objectId }
    }

    /** Инициативы, в карточках которых используется изменившееся значение НСИ. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun affectedByNsi(directory: String, value: String): Set<Long> {
        initiativeMetaAiObjectRepository.flush()
        return jdbcTemplate.queryForList("""
            SELECT DISTINCT r.initiative_id
            FROM initiative_meta_ai_object r
            LEFT JOIN meta_ai_agent_state ai ON ai.meta_agent_guid = r.meta_agent_guid
            LEFT JOIN LATERAL (
                SELECT e.* FROM meta_control_object_state e
                WHERE (r.meta_agent_guid IS NOT NULL AND e.guid = ai.module_control_object_id)
                   OR (r.meta_agent_guid IS NULL AND e.service_desk_id = r.ci_solution
                       AND (SELECT count(*) FROM meta_control_object_state x WHERE x.service_desk_id = r.ci_solution) = 1)
            ) co ON true
            WHERE r.is_active = true AND (
                (:directory = 'ai_agent_status' AND ai.status = :value) OR
                (:directory = 'as_criticality_type' AND ai.criticality = :value) OR
                (:directory = 'as_status_type' AND co.status = :value)
            )
        """.trimIndent(), mapOf("directory" to directory, "value" to value), Long::class.javaObjectType).toSet()
    }

    /** Возвращает уникальные изменённые objectId, включая добавленные и снятые связи. */
    private fun calculateChanges(before: Map<Long, VisibleObject>, after: Map<Long, VisibleObject>): Map<Long, Set<Long>> {
        val changes = mutableMapOf<Long, MutableSet<Long>>()
        (before.keys + after.keys).forEach { objectId ->
            val old = before[objectId]
            val current = after[objectId]
            if (old != current) {
                listOfNotNull(old?.initiativeId, current?.initiativeId).distinct().forEach { initiativeId ->
                    changes.getOrPut(initiativeId) { linkedSetOf() }.add(objectId)
                }
            }
        }
        return changes
    }

    /** Сохраняет одно событие на инициативу. Обновляет время только реально изменившихся META-bound строк. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun writeMetaSyncEvents(before: Map<Long, VisibleObject>, initiativeIds: Set<Long>): Int {
        val after = captureVisibleState(initiativeIds)
        val changes = calculateChanges(before, after)
        val changedObjectIds = changes.values.flatten().toSet().intersect(after.keys)
        if (changedObjectIds.isNotEmpty()) {
            val now = OffsetDateTime.now(ZoneOffset.UTC)
            initiativeMetaAiObjectRepository.findAllById(changedObjectIds)
                .filter { it.isActive && it.metaAgentGuid != null }
                .forEach { it.lastSyncAt = now }
        }
        changes.forEach { (initiativeId, ids) ->
            saveEvent(initiativeId, ids.size, InitiativeAiObjectEventType.META_SYNC, null)
        }
        return changes.size
    }

    /** Ручное событие — только при фактическом изменении редактируемого набора. */
    @Transactional(propagation = Propagation.MANDATORY)
    fun writeManualEvent(initiativeId: Long, changedObjectsCount: Int, userId: String) {
        if (changedObjectsCount > 0) saveEvent(initiativeId, changedObjectsCount, InitiativeAiObjectEventType.MANUAL, userId)
    }

    private fun saveEvent(initiativeId: Long, count: Int, type: InitiativeAiObjectEventType, userId: String?) {
        val initiative = aiAgentRepository.findById(initiativeId).orElseThrow()
        historyRepository.save(InitiativeAiObjectHistoryEntity(
            initiative = initiative, fileUploadId = null, changedObjectsCount = count,
            eventType = type, createdBy = userId, createdByName = null
        ))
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
    fun getHistory(initiativeId: Long, page: Int, size: Int): Page<MetaAiObjectHistoryResponse> {
        if (initiativeId <= 0 || page < 0 || size !in 1..100) {
            throw AiBadRequestException(errorCode = IncorrectInputValue, message = IncorrectInputValue)
        }

        aiAgentRepository.findByIdOrNull(initiativeId)
            ?.takeIf { it.disabled != true }
            ?: throw AiNotFoundException(errorCode = INITIATIVE_NOT_FOUND, message = messageProvider[INITIATIVE_NOT_FOUND])

        val pageable = PageRequest.of(
            page,
            size,
            Sort.by(
                Sort.Order.desc("createdAt"),
                Sort.Order.desc("id")
            )
        )

        val historyPage = historyRepository.findByInitiativeId(initiativeId, pageable)

        val userIds = historyPage.content
            .mapNotNull { it.createdBy?.toLongOrNull() }
            .toSet()

        val usersById = userAccountService.getUsersByIds(userIds)

        return historyPage.map { history ->
            val userId = history.createdBy?.toLongOrNull()

            val editor = resolveEditor(history = history, userId = userId, usersById = usersById)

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
     * Для автоматической синхронизации META редактором
     * является система "META". Для файлового импорта
     * отображается исходный редактор загрузки.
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
            ?.let { userAccount -> userAccountService.getFullName(userAccount) }
            ?: history.createdByName?.takeIf { it.isNotBlank() }
            ?: history.createdBy
            ?: ""
    }

    /**
     * Формирует пользовательское описание события истории.
     */
    private fun buildMessage(history: InitiativeAiObjectHistoryEntity): String {
        val count = history.changedObjectsCount
        val objectWord = if (count % 10 == 1 && count % 100 != 11) {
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
        /**
         * Отображаемое имя редактора автоматических изменений META.
         */
        const val META_EDITOR = "META"

        // Форма сравнения должна соответствовать актуальному detail/list контракту.
        // Времена загрузки, raw_payload и скрытые атрибуты не участвуют.
        val VISIBLE_STATE_SQL = """
            SELECT r.id AS object_id, r.initiative_id,
                CAST(jsonb_build_object(
                    'guid', r.meta_agent_guid,
                    'ci', r.ci_solution,
                    'name', r.name,
                    'isAgent', r.is_agent,
                    'gigausage', r.gigausage,
                    'syncStatus', r.sync_status,
                    'metaLink', r.meta_link,
                    'agentCi', ai.ci,
                    'description', ai.description,
                    'crossgoal', ai.crossgoal,
                    'agentStatus', ai.status,
                    'agentStatusName', ast.name,
                    'criticality', ai.criticality,
                    'criticalityName', crit.name,
                    'maturity', ai.maturity,
                    'processAbsent', ai.process_absent,
                    'process', ai.process,
                    'cafo', ai.cafo_link_id,
                    'controlGuid', co.guid,
                    'controlName', COALESCE(NULLIF(co.short_name, ''), co.full_name),
                    'controlStatus', co.status,
                    'controlStatusName', ost.name,
                    'pilotDate', co.released_in_pilot_operation_date,
                    'productionDate', co.released_in_production_operation_date,
                    'releaseName', COALESCE(NULLIF(co.release_name_production, ''), NULLIF(co.release_name_trial, '')),
                    'releaseUrl', CASE WHEN NULLIF(co.release_name_production, '') IS NOT NULL THEN co.release_url_production
                                       WHEN NULLIF(co.release_name_trial, '') IS NOT NULL THEN co.release_url_trial END
                ) AS TEXT) AS visible_data
            FROM initiative_meta_ai_object r
            LEFT JOIN meta_ai_agent_state ai ON ai.meta_agent_guid = r.meta_agent_guid
            LEFT JOIN LATERAL (
                SELECT e.* FROM meta_control_object_state e
                WHERE (r.meta_agent_guid IS NOT NULL AND e.guid = ai.module_control_object_id)
                   OR (r.meta_agent_guid IS NULL AND e.service_desk_id = r.ci_solution
                       AND (SELECT count(*) FROM meta_control_object_state x WHERE x.service_desk_id = r.ci_solution) = 1)
            ) co ON true
            LEFT JOIN meta_nsi_value ast ON ast.directory = 'ai_agent_status' AND ast.value = ai.status AND ast.is_active = true
            LEFT JOIN meta_nsi_value crit ON crit.directory = 'as_criticality_type' AND crit.value = ai.criticality AND crit.is_active = true
            LEFT JOIN meta_nsi_value ost ON ost.directory = 'as_status_type' AND ost.value = co.status AND ost.is_active = true
            WHERE r.is_active = true AND r.initiative_id IN (:initiativeIds)
        """.trimIndent()
    }
}

=====================================================================================
11. services/MetaAiAgentService.kt
=====================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.meta.MetaAiAgentDto
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/** Сохраняет актуальный snapshot META и пересчитывает связь только для принятой новой версии. */
@Service
class MetaAiAgentService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaAiAgentStateRepository: MetaAiAgentStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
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
     * Повторная и более старая версия не изменяет связи или историю.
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

        val sourceChangedAt = MetaSnapshotVersionPolicy.normalize(requireNotNull(aiAgent.dateLastChange))

        metaSnapshotLockService.lockSynchronization()

        metaSnapshotLockService.lock(namespace = "meta_ai_agent_state", objectKey = metaAgentGuid.toString())

        val existingState = metaAiAgentStateRepository.findById(metaAgentGuid).orElse(null)

        if (existingState != null) {
            val sameContent = existingState.rawPayload == payload

            val shouldUpdate = MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "AI_AGENT",
                objectId = metaAgentGuid,
                incomingVersion = sourceChangedAt,
                storedVersion = existingState.sourceChangedAt,
                sameContent = sameContent)

            if (!shouldUpdate) return
        }

        val affectedInitiativeIds = metaAiObjectSynchronizationService.affectedByAi(metaAgentGuid, aiAgent.crossgoal)
        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        val state = metaPayloadMapper.toAiAgentState(
            dto = aiAgent,
            payload = payload,
            sourceChangedAt = sourceChangedAt,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )

        metaAiAgentStateRepository.saveAndFlush(state)

        metaAiObjectSynchronizationService.synchronizeByMetaAgentId(metaAgentGuid)
        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)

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

        val errorMessage = MessageFormat.format(messageProvider[META_REQUIRED_FIELD], "META AI Agent", missingField)

        log.logError(operationDetails = operationDetails, errorMessage = errorMessage)

        throw AiBadRequestException(errorCode = META_REQUIRED_FIELD, message = errorMessage, operationDetails = operationDetails)
    }
}

=====================================================================================
12. services/MetaControlObjectService.kt
=====================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.dto.meta.EdasControlObjectDto
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/** Принимает новые версии EDAS, сохраняет snapshot и пересчитывает затронутые связи. */
@Service
class MetaControlObjectService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {
    private val log by logger()

    /**
     * Snapshot, связи и история сохраняются атомарно.
     * Устаревшие, повторные и конфликтующие равные версии — NO-OP.
     * История учитывает также ручные КЭ, для которых EDAS появляется до AI.
     */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val controlObject = metaPayloadMapper.mapControlObject(payload)
        validate(controlObject)
        val guid = requireNotNull(controlObject.guid)
        val version = MetaSnapshotVersionPolicy.normalize(requireNotNull(controlObject.dateLastChange))

        metaSnapshotLockService.lockSynchronization()
        metaSnapshotLockService.lock(namespace = "meta_control_object_state", objectKey = guid.toString())
        val existingState = metaControlObjectStateRepository.findById(guid).orElse(null)

        if (existingState != null && !MetaSnapshotVersionPolicy.shouldUpdate(
                objectType = "EDAS_CONTROL_OBJECT", objectId = guid,
                incomingVersion = version, storedVersion = existingState.dateLastChange,
                sameContent = existingState.rawPayload == payload
            )) return

        val ciSolutions = listOfNotNull(existingState?.serviceDeskId, controlObject.serviceDeskId)
            .filter { it.isNotBlank() }.toSet()
        val affectedInitiativeIds = metaAiObjectSynchronizationService.affectedByEdas(guid, ciSolutions)
        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)

        val state = metaPayloadMapper.toControlObjectState(
            dto = controlObject, payload = payload, dateLastChange = version,
            receivedAt = OffsetDateTime.now(ZoneOffset.UTC)
        )
        metaControlObjectStateRepository.saveAndFlush(state)
        metaAiObjectSynchronizationService.synchronizeByControlObjectGuid(guid)
        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)
        log.info("EDAS control object state processed: guid={}, serviceDeskId={}, version={}, operation={}",
            guid, state.serviceDeskId, version, if (existingState == null) "INSERT" else "UPDATE")
    }

    /** GUID и версия обязательны, КЭ может отсутствовать. */
    private fun validate(controlObject: EdasControlObjectDto) {
        val missingField = when {
            controlObject.guid == null -> "guid"
            controlObject.dateLastChange == null -> "date_last_change"
            else -> return
        }
        val operationDetails = "Валидация сообщения объекта управления EDAS"
        val errorMessage = MessageFormat.format(messageProvider[META_REQUIRED_FIELD], "EDAS", missingField)
        log.logError(operationDetails = operationDetails, errorMessage = errorMessage)
        throw AiBadRequestException(errorCode = META_REQUIRED_FIELD, message = errorMessage, operationDetails = operationDetails)
    }
}

=====================================================================================
13. services/MetaNsiService.kt
=====================================================================================

package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.meta.MetaNsiValueEntity
import ru.sber.prm.entity.meta.MetaNsiValueId
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.logger.logError
import ru.sber.prm.logger.logger
import ru.sber.prm.mapper.meta.MetaPayloadMapper
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.meta.MetaNsiValueRepository
import ru.sber.prm.utils.Metadata.ErrorMessages.META_REQUIRED_FIELD
import tools.jackson.databind.node.ObjectNode
import java.text.MessageFormat
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Сохраняет только используемые значения НСИ. Идентификатор — directory + ck_id.
 * Удалённая запись остаётся в БД неактивной, имя в API не разрешается.
 */
@Service
class MetaNsiService(
    private val metaPayloadMapper: MetaPayloadMapper,
    private val metaNsiValueRepository: MetaNsiValueRepository,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val messageProvider: MessageProvider
) {
    private val log by logger()

    /** Пропускает нерелевантные directory, применяет строгий контроль версии используемых записей. */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    fun synchronize(payload: ObjectNode) {
        val directoryNode = payload.path("directory")
        val directory = directoryNode.takeIf { it.isTextual }?.asText()?.takeIf { it.isNotBlank() }
            ?: missingField("directory")
        if (directory !in SUPPORTED_DIRECTORIES) return

        val item = metaPayloadMapper.mapNsiItem(payload)
        val ckId = item.ckId ?: missingField("ck_id")
        val id = MetaNsiValueId(directory = directory, value = ckId.toString())
        val incomingVersion = item.ctModify?.let { MetaSnapshotVersionPolicy.normalize(it) }
        val isActive = item.clDeleted != true && item.clActive == true

        metaSnapshotLockService.lockSynchronization()
        metaSnapshotLockService.lock(namespace = "meta_nsi_value", objectKey = "$directory:$ckId")
        val stored = metaNsiValueRepository.findById(id).orElse(null)

        if (stored != null) {
            val storedVersion = stored.sourceChangedAt
            // Если версии нет, нельзя доказать, что событие новее. Первую запись без версии принимаем.
            if (incomingVersion == null || (storedVersion != null && !incomingVersion.isAfter(storedVersion))) {
                val sameVersion = incomingVersion == null && storedVersion == null ||
                    incomingVersion != null && storedVersion != null && incomingVersion.isEqual(storedVersion)
                if (sameVersion && (stored.name != item.cvName || stored.isActive != isActive)) {
                    log.warn("Conflicting NSI version: directory={}, ckId={}", directory, ckId)
                }
                return
            }
        }

        val affectedInitiativeIds = metaAiObjectsHistoryService.affectedByNsi(directory, id.value)
        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)
        val state = MetaNsiValueEntity(
            id = id, isActive = isActive, updatedAt = OffsetDateTime.now(ZoneOffset.UTC),
            name = item.cvName, sourceChangedAt = incomingVersion
        )
        metaNsiValueRepository.saveAndFlush(state)
        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)
    }

    /** Формирует бизнес-ошибку для обязательных технических полей. */
    private fun missingField(field: String): Nothing {
        val operationDetails = "Валидация сообщения справочника META НСИ"
        val errorMessage = MessageFormat.format(messageProvider[META_REQUIRED_FIELD], "META NSI", field)
        log.logError(operationDetails = operationDetails, errorMessage = errorMessage)
        throw AiBadRequestException(errorCode = META_REQUIRED_FIELD, message = errorMessage, operationDetails = operationDetails)
    }

    private companion object {
        val SUPPORTED_DIRECTORIES = setOf("ai_agent_status", "as_criticality_type", "as_status_type")
    }
}

=====================================================================================
14. services/CiSolutionsUpdater.kt
=====================================================================================

// Сохранить исходный package и импорты CiSolutionsUpdater; необходимые дополнительные imports в README.

/**
 * Заменяет только редактируемый набор локальных КЭ (UC-4, BE 15, 20, 26).
 * Авторизация всех полей PATCH и проверка архивности выполняются вызывающим сервисом
 * до любых записей. Общая блокировка должна браться вызывающим сервисом до блокировки инициативы.
 */
@Service
class CiSolutionsUpdater(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val metaSnapshotLockService: MetaSnapshotLockService,
    private val userInfoProvider: UserInfoProvider
) {
    /**
     * rawValue — полный итоговый набор. null здесь означает отсутствие изменения;
     * вызывающий PATCH должен отклонять явно переданный JSON null, если так принят контракт.
     * Пустой массив снимает только свободные локальные строки.
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun updateCiSolutions(agent: AIAgentEntity, rawValue: Any?) {
        if (rawValue == null) return
        val values = rawValue as? Collection<*> ?: invalidValue()
        val requested = values.mapNotNull { value ->
            val text = when (value) {
                is String -> value
                is Number -> value.toString()
                else -> invalidValue()
            }.trim()
            text.takeIf { it.isNotEmpty() }
        }.toSet()

        metaSnapshotLockService.lockSynchronization()
        // Старый уникальный индекс локального КЭ включает неактивные записи.
        // Загружаем их, чтобы при повторном добавлении восстановить прежний ID.
        val rows = initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(agent.id)
        val activeRows = initiativeMetaAiObjectRepository.findActiveByInitiativeId(agent.id)
        val protectedValues = activeRows.filter { it.metaAgentGuid != null || it.source == InitiativeMetaAiObjectSource.META_SYNC }
            .flatMap { listOfNotNull(it.ciSolution, it.manualCiSolution) }.toSet()
        val editable = activeRows.filter { it.metaAgentGuid == null && it.source != InitiativeMetaAiObjectSource.META_SYNC }
        val current = editable.mapNotNull { it.ciSolution }.toSet()
        // Если свободная строка существует при нескольких агентах с тем же КЭ, её можно оставить или удалить.
        // Новую локальную строку для уже защищённого КЭ не создаём.
        val desired = requested.filter { it in current || it !in protectedValues }.toSet()
        if (current == desired) return

        val userId = userInfoProvider.currentUser().id.toString()
        val removed = editable.filter { it.ciSolution !in desired }
        removed.forEach {
            it.isActive = false
            it.updatedBy = userId
            it.updatedAt = LocalDateTime.now()
        }
        initiativeMetaAiObjectRepository.flush()

        val added = desired - current
        for (ci in added) {
            val inactive = rows.filter { !it.isActive && it.metaAgentGuid == null &&
                it.source != InitiativeMetaAiObjectSource.META_SYNC && it.ciSolution == ci }.minByOrNull { it.id }
            if (inactive != null) {
                inactive.isActive = true
                inactive.manualCiSolution = ci
                inactive.crossgoal = null
                inactive.syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
                inactive.updatedBy = userId
                inactive.updatedAt = LocalDateTime.now()
            } else {
                initiativeMetaAiObjectRepository.save(InitiativeMetaAiObjectEntity(
                    initiative = agent, crossgoal = null, ciSolution = ci, manualCiSolution = ci,
                    source = InitiativeMetaAiObjectSource.MANUAL, isActive = true,
                    syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,
                    createdBy = userId, updatedBy = userId, updatedAt = LocalDateTime.now()
                ))
            }
        }
        initiativeMetaAiObjectRepository.flush()
        metaAiObjectsHistoryService.writeManualEvent(agent.id, removed.size + added.size, userId)

        val keys = setOfNotNull(metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(agent.id))
        val scope = metaAiObjectSynchronizationService.affectedByInitiative(agent.id, keys)
        val before = metaAiObjectsHistoryService.captureVisibleState(scope)
        metaAiObjectSynchronizationService.synchronizeByInitiative(agent.id, keys)
        metaAiObjectsHistoryService.writeMetaSyncEvents(before, scope)
    }

    /** Не допускает частичного изменения при некорректном типе входного значения. */
    private fun invalidValue(): Nothing = throw AiBadRequestException(
        errorCode = IncorrectInputValue, message = IncorrectInputValue
    )
}

=====================================================================================
15. services/JiraNewInitiativeCreationService.kt
=====================================================================================

// Сохранить package и существующие imports; заменить импорт старого сервиса истории.
@Service
class JiraNewInitiativeCreationService(
    private val agentRepository: AIAgentRepository,
    private val agentStrategyRepository: AgentStrategyRepository,
    private val involvedResourceRepository: InvolvedResourceRepository,

    private val organizationResolver: JiraInitiativeOrganizationResolver,
    private val initiativeTypeResolver: JiraInitiativeTypeResolver,
    private val strategyResolver: JiraStrategyResolver,
    private val involvedResourceResolver: JiraInvolvedResourceResolver,

    private val contactCreator: JiraInitiativeContactCreator,
    private val enablerCreator: JiraInitiativeEnablerCreator,
    private val qualityGateCreator: JiraInitiativeQualityGateCreator,
    private val issueRelationCreator: JiraInitiativeIssueRelationCreator,

    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val metaSnapshotLockService: MetaSnapshotLockService,
) {

    companion object {
        private const val ANALYSIS_STATUS_CODE = "analysis"

        private const val IMPORT_STATUS_BLOCKED = "blocked"
        private const val JIRA_FROM_STATUS_IN_PROGRESS = "inProgress"
        private const val JIRA_LINK_DONE = "done"

        private const val MAX_AGENT_NAME_LENGTH = 255
        private const val MAX_AGENT_DESCRIPTION_LENGTH = 1000

        private val log by logger()
    }

    /**
     * Создаёт новую инициативу Пульта на основании данных Jira.
     *
     * В рамках одной транзакции:
     * 1. создаёт AIAgentEntity;
     * 2. создаёт связи со стратегиями;
     * 3. сохраняет involved_resource;
     * 4. создаёт developer/customer контакты;
     * 5. создаёт связи с энейблерами;
     * 6. инициализирует quality gates;
     * 7. создаёт связь с основной CROSSGOAL initiative;
     * 8. создаёт связи с GIGAUSAGE issues.
     *
     * Если определить block/division не удалось,
     * инициатива не создаётся.
     *
     * Monitoring epic и связанные Task обрабатываются
     * отдельным этапом после завершения текущей транзакции.
     *
     * @param issue исходная Jira-инициатива
     * @param referenceData справочники текущего запуска scheduler
     * @return id созданной инициативы или null, если инициатива была пропущена
     */
    @Transactional(
        propagation = Propagation.REQUIRES_NEW,
        rollbackFor = [Exception::class],
    )
    fun createInitiativeFromJira(issue: SearchIssueDto, referenceData: JiraImportReferenceData): Long? {
        val jiraKey = requireNotNull(issue.key) { "Jira initiative key must not be null" }

        log.debug("Started creating new Jira initiative in Pult: jiraKey={}", jiraKey)

        val analysisStatus = requireNotNull(referenceData.statusesByCode[ANALYSIS_STATUS_CODE]) {
            "Active status '$ANALYSIS_STATUS_CODE' is not configured"
        }

        val organization = organizationResolver.resolveOrganization(
            initiatorUnits = issue.fields?.customfield_30000,
            executorUnits = issue.fields?.customfield_30001,
            referenceData = referenceData,
        )

        if (organization.block == null && organization.division == null) {
            log.warn(
                "Skipping new Jira initiative because block and division were not resolved: " +
                        "jiraKey={}, customfield_30000={}, customfield_30001={}",
                jiraKey,
                issue.fields?.customfield_30000,
                issue.fields?.customfield_30001,
            )

            return null
        }

        val initiativeType = initiativeTypeResolver.resolveInitiativeType(
            labels = issue.fields?.labels,
            initiativeTypesByCode = referenceData.initiativeTypesByCode,
        )

        val currentDateTime = LocalDateTime.now()

        val agent = AIAgentEntity(
            agentId = jiraKey,
            agentName = truncate(
                jiraKey = jiraKey,
                jiraFieldName = "summary",
                value = issue.fields?.summary,
                maxLength = MAX_AGENT_NAME_LENGTH,
            ),
            agentDescription = truncate(
                jiraKey = jiraKey,
                jiraFieldName = "description",
                value = issue.fields?.description,
                maxLength = MAX_AGENT_DESCRIPTION_LENGTH,
            ),
            agentJiraUrl = jiraKey,
            initiativeType = initiativeType,
            block = organization.block,
            division = organization.division,
            agentStatus = analysisStatus,
            importStatus = IMPORT_STATUS_BLOCKED,
            jiraFromStatus = JIRA_FROM_STATUS_IN_PROGRESS,
        ).apply {
            created = currentDateTime
        }

        // Общая блокировка должна предшествовать записи инициативы и Jira-связей.
        metaSnapshotLockService.lockSynchronization()
        val savedAgent = agentRepository.save(agent)

        log.debug(
            "Created ai_agent from Jira: jiraKey={}, agentId={}, block={}, division={}, initiativeType={}",
            jiraKey,
            savedAgent.id,
            savedAgent.block?.code,
            savedAgent.division?.code,
            savedAgent.initiativeType?.code,
        )

        createStrategies(agent = savedAgent, issue = issue, referenceData = referenceData)

        createInvolvedResources(
            agent = savedAgent,
            issue = issue,
            jiraKey = jiraKey,
            currentDateTime = currentDateTime,
        )

        contactCreator.createContacts(agent = savedAgent, issue = issue)

        enablerCreator.createEnablers(agent = savedAgent, issue = issue, referenceData = referenceData)

        qualityGateCreator.createQualityGates(
            agent = savedAgent,
            referenceData = referenceData,
            currentDateTime = currentDateTime,
        )

        issueRelationCreator.createIssueRelations(
            agent = savedAgent,
            issue = issue,
            currentDateTime = currentDateTime,
        )

        synchronizeMetaAiObjects(agentId = savedAgent.id, jiraKey = jiraKey)

        log.info("Successfully created new Jira initiative in Pult: jiraKey={}, agentId={}", jiraKey, savedAgent.id)

        return savedAgent.id
    }

    /**
     * Подбирает для новой инициативы уже сохранённые данные META.
     *
     * Сведения META могут поступить раньше инициативы,
     * поэтому после создания ключа выполняется их повторная проверка.
     */
    private fun synchronizeMetaAiObjects(agentId: Long, jiraKey: String) {
        val crossgoals = setOf(jiraKey)
        val affectedInitiativeIds = metaAiObjectSynchronizationService.affectedByInitiative(agentId, crossgoals)
        val before = metaAiObjectsHistoryService.captureVisibleState(affectedInitiativeIds)
        metaAiObjectSynchronizationService.synchronizeByInitiative(agentId, crossgoals)
        metaAiObjectsHistoryService.writeMetaSyncEvents(before, affectedInitiativeIds)
    }

    /**
     * Создаёт связи новой инициативы со стратегиями.
     *
     * Для найденных Jira-связей создаётся agent_strategy
     * со значением jira_link=done.
     */
    private fun createStrategies(agent: AIAgentEntity, issue: SearchIssueDto, referenceData: JiraImportReferenceData) {
        val strategies = strategyResolver.resolveStrategies(
            issue = issue,
            strategiesByJiraKey = referenceData.strategiesByJiraKey,
        )

        if (strategies.isEmpty()) {
            log.debug("No strategies found for Jira initiative: jiraKey={}", issue.key)
            return
        }

        val agentStrategies = strategies.map { strategy ->
            AgentStrategyEntity(agent = agent, strategy = strategy, jiraLink = JIRA_LINK_DONE)
        }

        agentStrategyRepository.saveAll(agentStrategies)

        log.debug(
            "Created agent strategies: jiraKey={}, agentId={}, strategyIds={}",
            issue.key,
            agent.id,
            strategies.map { strategy -> strategy.id },
        )
    }

    /**
     * Создаёт involved_resource для новой инициативы.
     *
     * Каждое успешно распарсенное Jira-поле ресурсов
     * сохраняется отдельной записью.
     */
    private fun createInvolvedResources(
        agent: AIAgentEntity,
        issue: SearchIssueDto,
        jiraKey: String,
        currentDateTime: LocalDateTime,
    ) {
        val resources = involvedResourceResolver.resolveInvolvedResources(jiraKey = jiraKey, issue = issue)

        if (resources.isEmpty()) {
            log.debug("No involved resources found for Jira initiative: jiraKey={}", jiraKey)
            return
        }

        val involvedResourceEntities = resources.map { resource ->
            InvolvedResourceEntity().apply {
                id = InvolvedResourceEmbeddedId(
                    aiAgentId = agent.id,
                    source = resource.source,
                    type = resource.type,
                )
                value = resource.value
                timeAllocated = null
                created = currentDateTime
                updated = currentDateTime
                aiAgent = agent
            }
        }

        involvedResourceRepository.saveAll(involvedResourceEntities)

        log.debug(
            "Created involved resources: jiraKey={}, agentId={}, resources={}",
            jiraKey,
            agent.id,
            resources.map { resource -> "${resource.source}/${resource.type}=${resource.value}" },
        )
    }

    /**
     * Ограничивает строковое значение максимально допустимой длиной.
     *
     * Если значение превышает допустимый размер,
     * оно обрезается и операция фиксируется в DEBUG-логе.
     */
    private fun truncate(jiraKey: String, jiraFieldName: String, value: String?, maxLength: Int): String? {
        if (value == null || value.length <= maxLength) {
            return value
        }

        log.debug(
            "Jira field was truncated while creating initiative: jiraKey={}, field={}, originalLength={}, maxLength={}",
            jiraKey,
            jiraFieldName,
            value.length,
            maxLength,
        )

        return value.take(maxLength)
    }
}

=====================================================================================
16. tests/MetaAiObjectCrossgoalResolverTest.kt
=====================================================================================

package ru.sber.prm.service.meta

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertNull
import org.junit.jupiter.api.Test

class MetaAiObjectCrossgoalResolverTest {
    @Test
    fun `Jira key wins over different URL key`() {
        assertEquals("CROSSGOAL-1", MetaAiObjectCrossgoalResolver.resolve(setOf("CROSSGOAL-1"), "CROSSGOAL-2"))
    }

    @Test
    fun `different Jira keys do not fall back to URL`() {
        assertNull(MetaAiObjectCrossgoalResolver.resolve(setOf("CROSSGOAL-1", "CROSSGOAL-2"), "CROSSGOAL-3"))
    }

    @Test
    fun `fallback takes entire browse key and ignores query and fragment`() {
        assertEquals("CROSSGOALD-12", MetaAiObjectCrossgoalResolver.resolve(emptySet(), "https://jira.example.org/browse/CROSSGOALD-12?x=CROSSGOAL-5#fragment"))
    }

    @Test
    fun `unsupported URL path and plain numbers are rejected`() {
        assertNull(MetaAiObjectCrossgoalResolver.extractKeyFromUrl("https://jira.example.org/search?q=CROSSGOAL-12"))
        assertNull(MetaAiObjectCrossgoalResolver.extractKeyFromUrl("12"))
        assertNull(MetaAiObjectCrossgoalResolver.extractKeyFromUrl("CROSSGOALS-12"))
    }
}

=====================================================================================
17. tests/MetaAiObjectSynchronizationServiceTest.kt
=====================================================================================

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
import ru.sber.prm.repository.JiraIssueRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaAiAgentStateRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import java.util.Optional
import java.util.UUID

/** Unit-проверки бизнес-алгоритма; блокировки и индексы проверять отдельно на PostgreSQL. */
class MetaAiObjectSynchronizationServiceTest {
    private val agents = mockk<MetaAiAgentStateRepository>(relaxed = true)
    private val edas = mockk<MetaControlObjectStateRepository>(relaxed = true)
    private val relations = mockk<InitiativeMetaAiObjectRepository>(relaxed = true)
    private val initiatives = mockk<AIAgentRepository>(relaxed = true)
    private val jira = mockk<JiraIssueRepository>(relaxed = true)
    private val lock = mockk<MetaSnapshotLockService>(relaxed = true)
    private val rows = mutableListOf<InitiativeMetaAiObjectEntity>()
    private val snapshots = mutableMapOf<UUID, MetaAiAgentStateEntity>()
    private val initiative = AIAgentEntity().apply { id = 42L }
    private var initiativeKey = "CROSSGOAL-1"
    private val moduleGuid = UUID.randomUUID()
    private var ci: String? = "CI100"
    private val service = MetaAiObjectSynchronizationService(agents, edas, relations, initiatives, jira, lock)

    @BeforeEach
    fun setup() {
        every { agents.findById(any()) } answers { Optional.ofNullable(snapshots[firstArg<UUID>()]) }
        every { agents.findAllByCrossgoal(any()) } answers { snapshots.values.filter { it.crossgoal == firstArg<String>() } }
        every { agents.findAllByModuleControlObjectId(moduleGuid) } answers { snapshots.values.toList() }
        every { edas.findById(moduleGuid) } answers {
            Optional.of(mockk<MetaControlObjectStateEntity>().also { entity -> every { entity.serviceDeskId } returns ci })
        }
        every { relations.findAllByMetaAgentGuid(any()) } answers { rows.filter { it.metaAgentGuid == firstArg<UUID>() } }
        every { relations.findActiveByInitiativeId(42L) } answers { rows.filter { it.isActive } }
        every { relations.findActiveMetaAgentGuidsByInitiativeId(42L) } answers { rows.filter { it.isActive }.mapNotNull { it.metaAgentGuid } }
        every { relations.save(any<InitiativeMetaAiObjectEntity>()) } answers { firstArg<InitiativeMetaAiObjectEntity>().also { rows.add(it) } }
        every { initiatives.findByIdForUpdate(42L) } returns initiative
        every { initiatives.findEnabledIdsByCrossgoalCandidate(any()) } answers { if (firstArg<String>() == initiativeKey) listOf(42L) else emptyList() }
        every { initiatives.findCrossgoalSourcesByIds(any()) } answers {
            listOf(mockk<ru.sber.prm.repository.InitiativeCrossgoalSourceProjection>().also { projection ->
                every { projection.initiativeId } returns 42L
                every { projection.agentJiraUrl } returns initiativeKey
            })
        }
        every { jira.findCrossgoalKeysByInitiativeIds(any()) } returns emptyList()
        every { jira.findAgentIdsByCrossgoalKeys(any()) } returns emptyList()
    }

    private fun agent(key: String? = "CROSSGOAL-1", guid: UUID = UUID.randomUUID()): UUID {
        snapshots[guid] = mockk<MetaAiAgentStateEntity>(relaxed = true).also {
            every { it.metaAgentGuid } returns guid
            every { it.crossgoal } returns key
            every { it.moduleControlObjectId } returns moduleGuid
            every { it.name } returns "agent-$guid"
            every { it.isAgent } returns true
            every { it.gigausage } returns "GIGA"
        }
        return guid
    }

    private fun manual() = InitiativeMetaAiObjectEntity(
        initiative = initiative, crossgoal = null, ciSolution = "CI100", manualCiSolution = "CI100",
        source = InitiativeMetaAiObjectSource.MANUAL, isActive = true,
        syncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
    ).also { rows.add(it) }

    @Test
    fun `second agent preserves both GUIDs and releases manual row then rebinds after ambiguity resolves`() {
        val local = manual()
        val first = agent()
        service.synchronizeByMetaAgentId(first)
        assertEquals(first, local.metaAgentGuid)
        val second = agent()
        service.synchronizeByMetaAgentId(second)
        assertNull(local.metaAgentGuid)
        assertEquals(setOf(first, second), rows.filter { it.isActive }.mapNotNull { it.metaAgentGuid }.toSet())
        assertEquals(3, rows.count { it.isActive })
        agent(key = null, guid = second)
        service.synchronizeByMetaAgentId(second)
        assertEquals(first, local.metaAgentGuid)
        assertEquals(1, rows.count { it.isActive })
    }

    @Test
    fun `Jira key changes do not detach bound agent`() {
        val guid = agent()
        service.synchronizeByMetaAgentId(guid)
        initiativeKey = "CROSSGOAL-2"
        service.synchronizeByInitiative(42L, setOf("CROSSGOAL-1", "CROSSGOAL-2"))
        service.synchronizeByControlObjectGuid(moduleGuid)
        assertEquals(guid, rows.single { it.isActive }.metaAgentGuid)
        assertEquals("CROSSGOAL-1", rows.single { it.isActive }.crossgoal)
    }

    @Test
    fun `changing EDAS CI keeps original manual CI and preserves agent as separate row`() {
        val local = manual()
        val guid = agent()
        service.synchronizeByMetaAgentId(guid)
        ci = "CI200"
        service.synchronizeByControlObjectGuid(moduleGuid)
        assertEquals("CI100", local.ciSolution)
        assertNull(local.metaAgentGuid)
        assertEquals("CI200", rows.single { it.isActive && it.metaAgentGuid == guid }.ciSolution)
    }
}

=====================================================================================
18. tests/CiSolutionsUpdaterTest.kt
=====================================================================================

// Сохранить исходные package/imports теста. Добавить MetaAiObjectsHistoryService, MetaSnapshotLockService и io.mockk.* при необходимости.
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
        every { metaAiObjectsHistoryService.writeManualEvent(any(), any(), any()) } just Runs

        every { userInfoProvider.currentUser() } returns UserDto(
            id = 1L,
            roles = emptySet(),
            email = null,
            login = null,
            firstName = null,
            lastName = null,
            patronymic = null,
            phoneNumber = null,
            position = null,
            sberbankEmployee = null,
            companyId = null
        )

        every { initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(any()) } returns emptyList()
        every { initiativeMetaAiObjectRepository.findActiveByInitiativeId(any()) } returns emptyList()
        every { initiativeMetaAiObjectRepository.save(any<InitiativeMetaAiObjectEntity>()) } answers { firstArg<InitiativeMetaAiObjectEntity>() }
    }

    @Test
    fun `updateCiSolutions should create new local records preserving original ci`() {
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-2"))

        val created = captureSavedObjects()
        assertEquals(2, created.size)
        assertTrue(created.any { it.ciSolution == "CI-1" && it.isActive && it.source == InitiativeMetaAiObjectSource.MANUAL })
        assertTrue(created.any { it.ciSolution == "CI-2" && it.isActive && it.source == InitiativeMetaAiObjectSource.MANUAL })
        assertTrue(created.all { it.initiative === agent && it.createdBy == "1" })
        assertTrue(created.all { it.crossgoal == null && it.manualCiSolution == it.ciSolution })
        assertTrue(agent.ciSolutions.isEmpty())
    }

    @Test
    fun `updateCiSolutions should leave crossgoal empty until agent matching`() {
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY).apply {
            jiraIssues.add(0, JiraIssueEntity(type = "story", jiraKey = "SOME-1"))
            jiraIssues.add(JiraIssueEntity(type = "initiative", project = "other", jiraKey = "OTHER-1"))
        }

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        assertNull(captureSavedObjects().single().crossgoal)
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
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should deactivate all records when raw value is empty list`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, emptyList<String>())

        assertFalse(existingRecord.isActive)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should reactivate previously deactivated records keeping source`() {
        val deactivatedRecord = createObject("CI-1", isActive = false, source = InitiativeMetaAiObjectSource.FILE_IMPORT)
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, deactivatedRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        assertTrue(deactivatedRecord.isActive)
        assertEquals(InitiativeMetaAiObjectSource.FILE_IMPORT, deactivatedRecord.source)
        assertEquals("1", deactivatedRecord.updatedBy)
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
        assertEquals(null, existingRecord1.updatedBy)
        assertEquals("1", existingRecord2.updatedBy)
    }

    @Test
    fun `updateCiSolutions should not create duplicates for same ci solution`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)
        mockExistingObjects(agent.id, existingRecord)

        // Запрашиваем тот же CI несколько раз (дубли в запросе)
        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-1", "CI-1"))

        assertTrue(existingRecord.isActive)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should handle duplicate ci in request and add new ones`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-1", "CI-2"))

        assertTrue(existingRecord.isActive)
        val created = captureSavedObjects()
        assertEquals(listOf("CI-2"), created.map { it.ciSolution })
        assertTrue(created.single().isActive)
    }

    @Test
    fun `updateCiSolutions should parse numeric ci values`() {
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf(123, 456))

        val created = captureSavedObjects()
        assertEquals(2, created.size)
        assertTrue(created.any { it.ciSolution == "123" })
        assertTrue(created.any { it.ciSolution == "456" })
    }

    @Test
    fun `updateCiSolutions should skip empty and blank values`() {
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "", "  ", "CI-2"))

        val created = captureSavedObjects()
        assertEquals(2, created.size)
        assertTrue(created.all { it.ciSolution?.isNotBlank() ?: false })
    }

    @Test
    fun `updateCiSolutions should keep records received from META`() {
        val metaRecord = createObject("CI-META").apply { metaAgentGuid = UUID.randomUUID() }
        val freeRecord = createObject("CI-FREE")
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)
        mockExistingObjects(agent.id, metaRecord, freeRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-FREE"))

        assertTrue(metaRecord.isActive)
        assertNull(metaRecord.updatedBy)
        assertTrue(freeRecord.isActive)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    @Test
    fun `updateCiSolutions should recalculate meta matching after change`() {
        val agent = createAgentWithCrossgoal(1L, CROSSGOAL_KEY)
        mockExistingObjects(agent.id, createObject("CI-1"))

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1", "CI-2"))

        verify(exactly = 2) { initiativeMetaAiObjectRepository.flush() }
        verify(exactly = 1) {
            metaAiObjectSynchronizationService.synchronizeByInitiative(1L, setOf(CROSSGOAL_KEY))
        }
    }

    @Test
    fun `updateCiSolutions should load objects of given initiative`() {
        val agent = createAgentWithCrossgoal(42L, CROSSGOAL_KEY)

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
        val bound = createObject("CI-BOUND").apply { metaAgentGuid = UUID.randomUUID() }
        val free = createObject("CI-FREE")
        mockExistingObjects(agent.id, bound, free)
        ciSolutionsUpdater.updateCiSolutions(agent, emptyList<String>())
        assertTrue(bound.isActive)
        assertFalse(free.isActive)
        verify(exactly = 1) { metaAiObjectsHistoryService.writeManualEvent(1L, 1, "1") }
    }

    @Test
    fun `updateCiSolutions should not require crossgoal when nothing to create`() {
        val existingRecord = createObject("CI-1")
        val agent = createAgentWithId(1L)
        mockExistingObjects(agent.id, existingRecord)

        ciSolutionsUpdater.updateCiSolutions(agent, listOf("CI-1"))

        assertTrue(existingRecord.isActive)
        verify(exactly = 0) { initiativeMetaAiObjectRepository.save(any()) }
    }

    private fun createAgentWithId(id: Long): AIAgentEntity {
        return AIAgentEntity().apply {
            this.id = id
        }
    }

    private fun createAgentWithCrossgoal(id: Long, crossgoal: String): AIAgentEntity {
        return createAgentWithId(id).apply {
            jiraIssues.add(JiraIssueEntity(type = "initiative", project = "crossgoal", jiraKey = crossgoal))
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

=====================================================================================
19. patches/IntegrationPoints.md
=====================================================================================

# Точки интеграции, исходники которых не представлены полностью

## PATCH /api/ai/v1/ai-agent/{id}

1. До записи проверить право редактирования инициативы, архивность и права **на все** переданные поля.
   Для ciSolutions нужен TRANSFORMATION_OFFICE. При отказе 403, без частичного изменения.
2. Различать отсутствие поля, массив и явно переданный null. В предложенном updater отсутствие/null — NO-OP;
   явно переданный null рекомендуется отклонить на границе API как неподдерживаемое значение, если это согласуется с действующим контрактом.
3. До любых блокировок строк взять `metaSnapshotLockService.lockSynchronization()` в общей транзакции.
4. Вызывать `ciSolutionsUpdater.updateCiSolutions(agent, rawValue)` только для переданного массива.
5. Не удалять защищённые строки, не обрабатывать `ciSolutions` как полную замену всех объектов.
6. Отклонения считать по всем действующим связям, не по фильтру. При отсутствии изменений не писать историю.

## Изменение ключей инициативы (Jira FR2, ручное редактирование, импорт)

В существующей транзакции до записи и до row lock:

```kotlin
metaSnapshotLockService.lockSynchronization()
val oldKey = metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(initiativeId)
```

Сохранить существующую бизнес-логику изменения `jira_issue` / `agent_jira_url`.
Вызвать flush существующего репозитория, после чего:

```kotlin
val newKey = metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(initiativeId)
if (oldKey != newKey) {
    val keys = setOfNotNull(oldKey, newKey)
    val scope = metaAiObjectSynchronizationService.affectedByInitiative(initiativeId, keys)
    val before = metaAiObjectsHistoryService.captureVisibleState(scope)
    metaAiObjectSynchronizationService.synchronizeByInitiative(initiativeId, keys)
    metaAiObjectsHistoryService.writeMetaSyncEvents(before, scope)
}
```

Общая блокировка обязательна для всех писателей, в том числе XLSX, иначе частичные индексы предотвратят дубли, но возможны ошибки транзакций и гонки выбора кандидатов.

## FILE_IMPORT

При создании/восстановлении самостоятельной локальной строки заполнить `manualCiSolution = ciSolution`. Учитывать все неактивные локальные строки: сохранённый unique index включает их. Если найдено совпадение, восстанавливать прежнюю строку, а не INSERT. Не создавать локальный КЭ, который является исходным `manualCiSolution` уже защищённой ручной строки.
META-bound строки (`metaAgentGuid != null`) не изменять вручную и импортом. Обновлять только однозначную свободную запись, не брать первую запись среди совпадений по КЭ. Не восстанавливать удалённые строки из события EDAS. Если импорт ещё действует в текущем релизе, он должен использовать ту же блокировку, повторный пересчёт и события FILE_IMPORT, а при автоматическом изменении — META_SYNC. Полного класса импорта нет.

## Первоначальное наполнение

После подтверждённого завершения initial load по всем необходимым партициям нужно переводить проверенные несопоставленные локальные строки в NOT_FOUND_IN_META. Новые локальные строки и отвязанные записи после завершения загрузки должны получать NOT_FOUND_IN_META, если повторная проверка не нашла подходящего агента. Сейчас сервисы оставляют их PENDING_SYNC, если не найден кандидат: источник устойчивого признака завершения в backend в последнем комплекте отсутствует. Не подменять этот признак наличием любой строки snapshot. Не восстанавливать снятые связи дублями событий. Интеграционный вызов/хранилище признака должны использовать фактическую реализацию initial load (не создаются вслепую в этом комплекте).

## GET и XLSX

- GET инициативы / XLSX используют `findActiveCiSolutionValuesByInitiativeId` / `findActiveCiSolutionsForExport` из обновлённого repository. Проверить расхождения с legacy `initiative_ci_solution` до её отключения; не удалять старую таблицу автоматически.
- List GET выбирает `findActiveByInitiativeId`; возвращает все активные строки, фильтр на фронте. `agentStatus.code` — исходный AI.status, `name` — активное значение NSI (может быть null). Код нельзя подменять именем или флагом активности НСИ. Для режима «Активные» исключить коды трёх бизнес-статусов из последнего макета; реальные UUID этих статусов должны быть настроены по фактическому справочнику, не угадывать по названиям.
- Detail GET: для привязанного агента EDAS по GUID модуля; для самостоятельного локального КЭ — EDAS по service_desk_id только при единственном совпадении. Отсутствие соответствия не является 404, если relation активна. Проверка доступа и принадлежности по ID обязательна. Ссылка META строится из GUID и URL-template; `ci` — КЭ, `agentCi`/`metaAgentCi` — номер агента согласно актуальному контракту.
- Сверить SQL сравнения в `MetaAiObjectsHistoryService` с финальным DTO list/detail, особенно точный состав отображаемых полей и fallback. Класс зрелости и ответственные исключены из этапа.
- Контроллеры и мапперы пользовательских API не представлены полностью, поэтому комплект не заменяет их исходники.

=====================================================================================
20. patches/MetaAiAgentStateRepository.md
=====================================================================================

# MetaAiAgentStateRepository

Сохранить существующий интерфейс. Заменить derived query `findAllByCrossgoal` (нормализация поиска совпадает с resolver):

```kotlin
@Query("""
    SELECT agent FROM MetaAiAgentStateEntity agent
    WHERE UPPER(TRIM(agent.crossgoal)) = :crossgoal
""")
fun findAllByCrossgoal(@Param("crossgoal") crossgoal: String): List<MetaAiAgentStateEntity>
```

Импорты: `org.springframework.data.jpa.repository.Query`, `org.springframework.data.repository.query.Param`.
`countByCrossgoalAndCiSolution` больше не используется новым алгоритмом; не удалять, если есть другие вызовы.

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
