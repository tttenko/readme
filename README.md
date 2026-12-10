```java

SELECT id,
       initiative_id,
       crossgoal,
       ci_solution,
       source,
       is_active,
       sync_status,
       meta_agent_guid
FROM initiative_meta_ai_object
WHERE is_active = true
  AND meta_agent_guid IS NULL
  AND ci_solution IS NOT NULL
  AND crossgoal IS NOT NULL
ORDER BY id DESC
LIMIT 10;

```
