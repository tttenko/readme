```java

SELECT
    a.id,
    a.agent_id,
    a.agent_name,
    a.agent_jira_url,
    a.disabled,
    COUNT(m.id) FILTER (
        WHERE m.is_active = TRUE
    ) AS active_meta_objects
FROM ai_agent a
LEFT JOIN initiative_meta_ai_object m
    ON m.initiative_id = a.id
WHERE a.disabled IS NOT TRUE
  AND a.agent_jira_url IS NOT NULL
  AND a.agent_jira_url ILIKE '%CROSSGOAL-%'
GROUP BY
    a.id,
    a.agent_id,
    a.agent_name,
    a.agent_jira_url,
    a.disabled
ORDER BY active_meta_objects ASC, a.id DESC
LIMIT 20;

```
