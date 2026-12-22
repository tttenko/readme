```java

/**
 * Возвращает уникальные непустые КЭ активных связей инициативы.
 *
 * Для локальных строк использует сохранённый КЭ.
 * Для связанных агентов получает актуальный КЭ модуля из ЕДАС.
 */
@Query(
    value = """
        SELECT DISTINCT resolved.ci
        FROM (
            SELECT CASE
                WHEN r.meta_agent_guid IS NULL THEN r.ci_solution
                ELSE c.service_desk_id
            END AS ci
            FROM initiative_meta_ai_object r
            LEFT JOIN meta_ai_agent_state a ON a.meta_agent_guid = r.meta_agent_guid
            LEFT JOIN meta_control_object_state c ON c.guid = a.module_control_object_id
            WHERE r.initiative_id = :initiativeId
              AND r.is_active = TRUE
        ) resolved
        WHERE resolved.ci ~ '[^[:space:]]'
        ORDER BY resolved.ci
    """,
    nativeQuery = true
)
fun findActiveCiSolutionValuesByInitiativeId(@Param("initiativeId") initiativeId: Long): List<String>




```
