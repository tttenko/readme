```java

SELECT
    COUNT(updated) AS to_migrate,
    COUNT(*) FILTER (
        WHERE updated IS NULL
    ) AS missing_updated,
    COUNT(*) FILTER (
        WHERE updated IS NOT NULL
          AND jira_status = 'pendingUpdate'
    ) AS pending_jira
FROM ai_agent
WHERE disabled = true
  AND archived_at IS NULL;



```
