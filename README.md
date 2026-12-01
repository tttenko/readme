```java
SELECT
    initiative_id,
    STRING_AGG(ci_solution, ';' ORDER BY ci_solution) AS ci_solutions
FROM initiative_meta_ai_object
WHERE initiative_id = 1647
  AND is_active = true
  AND ci_solution IS NOT NULL
GROUP BY initiative_id;
```
