```java

SELECT
    id,
    agent_id,
    agent_name,
    disabled,
    updated,
    updated_by,
    archived_at,
    archived_by,
    jira_status,
    jira_from_status,
    jira_updated,
    jira_from_updated,
    jira_error_count,
    import_status
FROM ai_agent
WHERE disabled = true
  AND archived_at IS NULL
  AND jira_status = 'pendingUpdate';



```
