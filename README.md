```java

1. Проверяем связанные Jira-задачи
SELECT *
FROM jira_issue
WHERE agent_id IN (455, 150);

2. Проверяем существующие связи META
SELECT *
FROM initiative_meta_ai_object
WHERE initiative_id IN (455, 150)
ORDER BY initiative_id, id;

3. Проверяем существующие снимки агентов
SELECT *
FROM meta_ai_agent_state
WHERE UPPER(TRIM(crossgoal)) IN (
    'CROSSGOAL-28517',
    'CROSSGOAL-75601'
);

```
