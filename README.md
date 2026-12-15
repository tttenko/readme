```java

Выбираем вариант №1.

Исправь master-changelog.xml:
- Замени ссылку на несуществующий файл актуальным alter_initiative_meta_ai_object_01.xml.
- Подключи alter_initiative_meta_ai_object_02.xml.
- Проверь последовательность применения миграций и зависимости между ними.
- Проверь, не применялись ли переименованные changeSet ранее под старым путём. Если применялись, необходимо сохранить их идентичность через logicalFilePath.
- Не изменяй содержимое существующих changeSet и бизнес-логику приложения.

После этого продолжай реализацию и запуск интеграционного теста Happy Path согласно предыдущей инструкции.
# Реализация интеграционного теста META — Happy Path

## 1. Цель задачи

Необходимо реализовать интеграционный тест Happy Path для функциональности автоматической синхронизации ИИ-агентов META, объектов управления EDAS и справочников META НСИ с инициативами в микросервисе `prm-ai-backend`.

Основная бизнес-логика уже реализована. Необходимо проверить её фактическую работоспособность на Embedded PostgreSQL без подключения к DEV БД, реальной Kafka, СберМоку и микросервису `prm-integr`.

## 2. Предварительное изучение проекта

Перед написанием теста изучи:

- AGENTS.md и действующие инструкции проекта.
- AbstractJUnitIntegrationTest.
- IntegrationTestConfig.
- Существующие интеграционные тесты Jira FR1 и FR2.
- Способы создания тестовых инициатив и связанных Jira-задач.
- Реализацию SqlExecutor.
- Существующие SQL-скрипты очистки.
- InternalMetaIntegrationController.
- MetaAiAgentService.
- MetaControlObjectService.
- MetaNsiService.
- MetaAiObjectSynchronizationService.
- MetaAiObjectsHistoryService.
- MetaSnapshotLockService.
- MetaSnapshotVersionPolicy.
- MetaPayloadMapper.
- Сущности и репозитории, участвующие в синхронизации.
- Актуальные Liquibase-миграции.

Не придумывай названия методов, пакетов, полей сущностей и сигнатуры конструкторов. Используй фактический код проекта.

Придерживайся существующего стиля написания интеграционных тестов.

## 3. Общие требования

Создай интеграционный тест `MetaAiObjectSynchronizationIntegrationTest`, наследующийся от `AbstractJUnitIntegrationTest`.

Используй существующую инфраструктуру:

- SpringBootTest;
- Embedded PostgreSQL ZONKY;
- Liquibase;
- JUnit 5;
- MockMvc;
- MockK только для необходимых внешних зависимостей;
- существующий ObjectMapper;
- существующие Repository и Entity.

Не создавай новую базовую конфигурацию интеграционных тестов без объективной необходимости.

Запрещено мокировать сервисы синхронизации, репозитории, мапперы META, транзакционную логику и PostgreSQL.

Не добавляй Embedded Kafka, Testcontainers и новые Maven-зависимости без необходимости.

Не используй @Transactional на тестовом методе или классе, если это приводит к объединению отдельных операций в одну тестовую транзакцию. Необходимо проверить реальные границы транзакций и сохранение данных после их завершения.

## 4. Точка входа тестирования

Предпочтительно отправлять JSON через MockMvc в существующие endpoints:

- POST /internal/v1/meta/ai-agents
- POST /internal/v1/meta/edas/control-objects
- POST /internal/v1/meta/nsi/items

Использовать существующие механизмы авторизации интеграционных тестов.

При необходимости настроить `prm-auth.introspect-integration-enabled=true` в свойствах теста.

Если вызов внутренних endpoints требует недоступной внешней инфраструктуры авторизации, используй прямой вызов реальных сервисов с передачей ObjectNode. Не отключай проверки безопасности в production-коде.

Если используется прямой вызов сервисов, явно укажи это в итоговом отчёте.

## 5. Подготовка тестовых данных

Создай тестовую инициативу средствами существующей инфраструктуры интеграционных тестов.

Используй следующие бизнес-идентификаторы:

- CROSSGOAL инициативы: CROSSGOAL-12345.
- Исходный ручной КЭ: CI00000001.
- GUID агента META: 550e8400-e29b-41d4-a716-446655440001.
- GUID объекта EDAS: 550e8400-e29b-41d4-a716-446655440000.
- Номер агента META: AG-00000001.
- GigaUsage ID: GIGAUSAGE-001.

Подготовь корректную Jira-связь инициативы согласно существующей модели данных.

Создай локальную запись initiative_meta_ai_object:

- source = MANUAL;
- ci_solution = CI00000001;
- manual_ci_solution = CI00000001;
- meta_agent_guid = null;
- sync_status = PENDING_SYNC;
- is_active = true.

Сохрани ID инициативы и ID ручной записи для последующих assertions.

Убедись, что тестовые snapshots META, EDAS и НСИ отсутствуют перед началом сценария.

## 6. JSON-сообщения

Размести JSON-файлы в `src/test/resources/integration/json/meta/`.

Сообщения должны соответствовать согласованным контрактам Kafka.

### Файл ai-agent.json

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "ci": "AG-00000001",
  "crossgoal": "CROSSGOAL-12345",
  "name": "Тестовый ИИ-агент META",
  "description": "Проверка автоматической синхронизации",
  "is_agent": true,
  "gigausage": "GIGAUSAGE-001",
  "maturity": 500,
  "status": "550e8400-e29b-41d4-a716-446655440002",
  "criticality": "550e8400-e29b-41d4-a716-446655440003",
  "module_control_object_id": "550e8400-e29b-41d4-a716-446655440000",
  "process_absent": true,
  "process": [],
  "g1_llm_usage": true,
  "g2_external_sources": true,
  "g3_tools_select": true,
  "g4_agent_cycle": true,
  "g5_reproducibility": true,
  "date_last_change": "2026-12-04T09:00:00Z"
}
```

### Файл edas-control-object.json

```json
{
  "guid": "550e8400-e29b-41d4-a716-446655440000",
  "kafka_id": 1001,
  "code": "TEST-MODULE-001",
  "service_desk_id": "CI00000001",
  "short_name": "Тестовый модуль EDAS",
  "full_name": "Тестовый объект управления EDAS",
  "status": "550e8400-e29b-41d4-a716-446655440004",
  "ai_technologies": true,
  "released_in_pilot_operation_date": "2026-10-01T10:00:00Z",
  "released_in_production_operation_date": "2026-11-01T10:00:00Z",
  "release_name_production": "release-1",
  "release_url_production": "https://example.org/release-1",
  "date_create": "2026-09-01T10:00:00Z",
  "date_last_change": "2026-12-04T09:00:00Z"
}
```

### Файл nsi-ai-agent-status.json

```json
{
  "directory": "ai_agent_status",
  "ck_id": "550e8400-e29b-41d4-a716-446655440002",
  "ck_code": "DESIGN",
  "cv_name": "Проектирование",
  "cl_active": true,
  "cl_deleted": false,
  "ct_modify": "2026-12-04T09:00:00Z"
}
```

### Файл nsi-criticality.json

```json
{
  "directory": "as_criticality_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440003",
  "ck_code": "MISSION_CRITICAL",
  "cv_name": "Mission Critical",
  "cl_active": true,
  "cl_deleted": false,
  "ct_modify": "2026-12-04T09:00:00Z"
}
```

### Файл nsi-control-object-status.json

```json
{
  "directory": "as_status_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440004",
  "ck_code": "EXPLOIT",
  "cv_name": "Промышленная эксплуатация",
  "cl_active": true,
  "cl_deleted": false,
  "ct_modify": "2026-12-04T09:00:00Z"
}
```

Обрати внимание: AI.ci является номером агента META, а не КЭ. КЭ получается исключительно из EDAS.service_desk_id.

Связь AI и EDAS определяется по module_control_object_id = guid.

Связь со справочниками определяется по directory и ck_id, а не ck_code.

## 7. Основной сценарий Happy Path

Реализуй один последовательный тест, проверяющий полный жизненный цикл первичного сопоставления агента.

### Шаг 1. Получение сообщения AI Agent

Передай сообщение ai-agent.json в приложение.

Проверь:

- HTTP 200, если используется MockMvc.
- В meta_ai_agent_state появилась ровно одна запись с тестовым GUID.
- Все переданные атрибуты корректно сохранены.
- Сохранена версия source_changed_at.
- Сохранён полный raw_payload.
- В initiative_meta_ai_object появилась действующая автоматическая связь с агентом.
- Статус автоматической связи равен PARTIAL.
- КЭ автоматической записи отсутствует, поскольку EDAS ещё не получен.
- Исходная ручная запись не удалена и не привязана к агенту преждевременно.
- В инициативе существуют две действующие строки: ручная и автоматическая.

Нельзя сопоставлять ручную запись с агентом только по CROSSGOAL.

### Шаг 2. Получение сообщения EDAS

Передай edas-control-object.json.

Проверь:

- Объект управления сохранён в meta_control_object_state.
- Сохранены GUID, версия, КЭ, статус, даты эксплуатации и сведения о релизах.
- Сохранён raw_payload.
- Выполнено автоматическое сопоставление агента с ранее созданной ручной записью.
- ID первоначальной ручной записи сохранился.
- source остался MANUAL.
- meta_agent_guid содержит GUID агента META.
- ci_solution равен EDAS.service_desk_id.
- manual_ci_solution содержит первоначальный ручной КЭ.
- sync_status = SYNCED.
- last_sync_at заполнен.
- name, is_agent, gigausage соответствуют данным META.
- Автоматическая PARTIAL-запись больше не является действующей.
- У инициативы осталась ровно одна действующая запись.
- Отсутствуют дубли действующих связей по GUID.

### Шаг 3. Получение сообщений META НСИ

Последовательно передай три JSON-сообщения справочников.

Проверь:

- В meta_nsi_value сохранены три ожидаемые записи.
- directory соответствует каждому справочнику.
- value соответствует ck_id.
- name соответствует cv_name.
- source_changed_at соответствует ct_modify.
- is_active = true.
- Статусы и критичность агента и EDAS разрешаются в соответствующие человекочитаемые значения по сохранённым идентификаторам.
- Действующая связь агента осталась в статусе SYNCED.
- Дополнительные связи и дубли не появились.

Не используй ещё не реализованные пользовательские GET-методы для проверки справочников. Проверяй сохранённые данные через существующие Repository либо SQL.

### Шаг 4. Проверка истории

Проверь таблицу initiative_ai_object_history.

Необходимо убедиться, что:

- История относится к тестовой инициативе.
- Созданы события META_SYNC для фактических изменений.
- changed_objects_count больше нуля.
- События не создаются для других инициатив.
- История сохранена вместе с прикладными изменениями.

Проверяй историю относительно исходного состояния. Не задавай произвольное ожидаемое количество событий без сверки с актуальной документацией и бизнес-правилами.

### Шаг 5. Проверка итогового состояния БД

Выполни повторное чтение данных из PostgreSQL и убедись, что конечное состояние содержит:

- один snapshot AI;
- один snapshot EDAS;
- три тестовые записи НСИ;
- одну действующую связь агента с инициативой;
- сохранённый ID исходной ручной записи;
- статус SYNCED;
- историю автоматической синхронизации.

Проверяй количество записей в рамках тестовых идентификаторов, а не всей БД.

Не ограничивай assertions проверкой HTTP-ответов. Основная цель теста — доказать корректность сохранённого состояния PostgreSQL.

## 8. Очистка тестовых данных

Создай отдельный SQL-скрипт:

`src/test/resources/integration/sql/clearMetaIntegrationData.sql`

Используй существующий метод executeSqlScript из AbstractJUnitIntegrationTest.

Очистка должна учитывать:

- initiative_ai_object_history;
- initiative_meta_ai_object;
- meta_ai_agent_state;
- meta_control_object_state;
- meta_nsi_value;
- созданные тестовые инициативы;
- связанные тестовые Jira-записи.

Учитывай внешние ключи и правильную последовательность удаления.

По возможности удаляй только тестовые данные по выделенным идентификаторам.

Не удаляй общие справочники, используемые остальными интеграционными тестами.

Не изменяй существующие clearTables.sql и clearJiraFr2Data.sql без необходимости.

Тест должен быть повторяемым и не зависеть от порядка запуска других тестов.

## 9. Требования к качеству кода

- Добавить KDoc на русском языке к тестовому классу и вспомогательным методам.
- Использовать читаемые имена переменных без лишних сокращений.
- Разделить подготовку данных, выполнение сценария и проверку результата.
- Не дублировать существующие вспомогательные методы.
- Не использовать Thread.sleep для ожидания сохранения данных.
- Не подменять проверяемую бизнес-логику моками.
- Не ослаблять assertions для искусственного прохождения теста.

## 10. Ограничения задачи

На данном этапе НЕ реализовывать:

- новые пользовательские REST API;
- первоначальное наполнение Kafka;
- управление offset;
- retry;
- обработку ошибок Kafka;
- изменения prm-integr;
- дополнительные бизнес-сценарии;
- новые Liquibase-миграции.

Не исправляй production-код самостоятельно, если тест обнаружит несоответствие документации.

Если возникнет ошибка, сначала определи, связана ли она с некорректной подготовкой тестовых данных, тестовой конфигурацией или реальным дефектом приложения.

Реальные дефекты зафиксируй в итоговом отчёте с указанием класса, метода, причины и ожидаемого поведения.

## 11. Запуск и результат

После реализации запусти созданный интеграционный тест через существующую Maven-конфигурацию проекта.

В итоговом отчёте предоставь:

1. Полный список созданных и изменённых файлов.
2. Полный код интеграционного теста.
3. SQL-скрипт очистки.
4. JSON-файлы тестовых сообщений.
5. Перечень проверяемых бизнес-требований.
6. Команду запуска теста.
7. Фактический результат выполнения.
8. Обнаруженные ошибки и их причины.
9. Перечень требований, которые данный тест не покрывает.

Не объявляй тест успешно пройденным, если он фактически не запускался.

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
