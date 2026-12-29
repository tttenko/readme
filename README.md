```java

SELECT id,
       agent_id,
       agent_jira_url,
       created,
       updated,
       jira_updated,
       jira_from_status,
       disabled
FROM ai_agent
WHERE id = 2464;

SELECT id,
       agent_id,
       jira_key,
       project,
       type
FROM jira_issue
WHERE agent_id = 2464;
```
