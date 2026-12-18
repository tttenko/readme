```java

-- 1. Проверяем применение changeSet
SELECT id, author, dateexecuted, exectype, filename
FROM databasechangelog
WHERE id = 'extend-initiative-meta-ai-object-matching';

-- 2. Проверяем nullable для crossgoal и наличие manual_ci_solution
SELECT column_name,
       data_type,
       character_maximum_length,
       is_nullable
FROM information_schema.columns
WHERE table_schema = current_schema()
  AND table_name = 'initiative_meta_ai_object'
  AND column_name IN ('crossgoal', 'manual_ci_solution');

-- 3. Проверяем создание уникального индекса
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = current_schema()
  AND tablename = 'initiative_meta_ai_object'
  AND indexname = 'uq_initiative_meta_active_guid';

-- 4. Проверяем корректность переноса исходных КЭ
SELECT COUNT(*) AS incorrect_records
FROM initiative_meta_ai_object
WHERE source IN ('MANUAL', 'FILE_IMPORT')
  AND meta_agent_guid IS NULL
  AND manual_ci_solution IS DISTINCT FROM ci_solution;


-- 1. Проверяем применение changeSet
SELECT id, author, dateexecuted, exectype, filename
FROM databasechangelog
WHERE id = 'remove-meta-k2-fields';

-- 2. Проверяем существование таблиц
SELECT table_name
FROM information_schema.tables
WHERE table_schema = current_schema()
  AND table_name IN (
      'meta_ai_agent_state',
      'meta_control_object_state'
  );

-- 3. Проверяем отсутствие удалённых колонок
SELECT table_name, column_name
FROM information_schema.columns
WHERE table_schema = current_schema()
  AND (
      (
          table_name = 'meta_ai_agent_state'
          AND column_name IN (
              'block_owner',
              'execution_aef'
          )
      )
      OR
      (
          table_name = 'meta_control_object_state'
          AND column_name IN (
              'centralization_level',
              'block_owner',
              'block_owner_name',
              'technological_status',
              'outside_sbergile'
          )
      )
  );

```
