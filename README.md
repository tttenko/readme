```java

Выполни в prm-ai-backend:
-- 1. Проверяем тестовые GUID агентов
SELECT *
FROM meta_ai_agent_state
WHERE meta_agent_guid IN (
    '550e8400-e29b-41d4-a716-446655440001'::uuid,
    '550e8400-e29b-41d4-a716-446655440005'::uuid
);

-- 2. Проверяем EDAS по GUID и выбранным КЭ
SELECT *
FROM meta_control_object_state
WHERE guid = '550e8400-e29b-41d4-a716-446655440000'::uuid
   OR service_desk_id IN ('CI10148966', 'CI14058298');

-- 3. Проверяем существующие справочники
SELECT *
FROM meta_nsi_value
WHERE value IN (
    '550e8400-e29b-41d4-a716-446655440002',
    '550e8400-e29b-41d4-a716-446655440003',
    '550e8400-e29b-41d4-a716-446655440004'
);

-- 4. Проверяем существующие привязки тестовых GUID
SELECT *
FROM initiative_meta_ai_object
WHERE meta_agent_guid IN (
    '550e8400-e29b-41d4-a716-446655440001'::uuid,
    '550e8400-e29b-41d4-a716-446655440005'::uuid
);

-- 5. Фиксируем исходное состояние истории
SELECT *
FROM initiative_ai_object_history
WHERE ai_agent_id IN (455, 150)
ORDER BY id DESC;

И отдельно в БД prm-integr:
-- Текущее состояние партиций
SELECT *
FROM meta_integration_partition_state
ORDER BY consumer_name, topic, partition;

-- Последние ошибки интеграции
SELECT id,
       consumer_name,
       topic,
       partition,
       message_offset,
       retry_count,
       error_code,
       error_description,
       status,
       created_at
FROM meta_integration_error
ORDER BY id DESC
LIMIT 20;

```
