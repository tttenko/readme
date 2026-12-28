```java
SELECT a.id,
       a.agent_id,
       a.agent_jira_url,
       a.updated,
       a.jira_updated,
       a.jira_from_status,
       a.disabled
FROM ai_agent a
WHERE a.id IN (
    SELECT ji.agent_id
    FROM jira_issue ji
    WHERE ji.jira_key = 'CROSSGOAL-XXXXX'
      AND ji.project = 'crossgoal'
      AND ji.type = 'initiative'
);
```
