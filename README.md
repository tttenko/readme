```java

/*
 * Очистка данных интеграционных сценариев META. Выполнять только в тестовой PostgreSQL.
 * Удаляем записи двух тестовых инициатив и snapshots с тестовыми GUID.
 * Общие справочники и записи других инициатив с таким же КЭ не удаляем.
 */

-- История и связи удаляются до инициативы и snapshots.
delete from initiative_ai_object_history
where ai_agent_id in (
    select id
    from ai_agent
    where agent_id in ('CROSSGOAL-12345', 'CROSSGOAL-9234567')
      and agent_jira_url = agent_id
      and agent_name = 'Инициатива ручного ведения'
);

delete from initiative_meta_ai_object
where initiative_id in (
    select id
    from ai_agent
    where agent_id in ('CROSSGOAL-12345', 'CROSSGOAL-9234567')
      and agent_jira_url = agent_id
      and agent_name = 'Инициатива ручного ведения'
);

delete from jira_issue
where agent_id in (
    select id
    from ai_agent
    where agent_id in ('CROSSGOAL-12345', 'CROSSGOAL-9234567')
      and agent_jira_url = agent_id
      and agent_name = 'Инициатива ручного ведения'
);

delete from ai_agent
where agent_id in ('CROSSGOAL-12345', 'CROSSGOAL-9234567')
  and agent_jira_url = agent_id
  and agent_name = 'Инициатива ручного ведения';

delete from meta_ai_agent_state
where meta_agent_guid in (
    '550e8400-e29b-41d4-a716-446655440001'::uuid,
    '550e8400-e29b-41d4-a716-446655440005'::uuid
);

delete from meta_control_object_state
where guid = '550e8400-e29b-41d4-a716-446655440000'::uuid;

delete from meta_nsi_value
where (directory, value) in (
    ('ai_agent_status', '550e8400-e29b-41d4-a716-446655440002'),
    ('as_criticality_type', '550e8400-e29b-41d4-a716-446655440003'),
    ('as_status_type', '550e8400-e29b-41d4-a716-446655440004')
);


```
