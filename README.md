```java

/**
 * Формирует снимок состояния тестовых данных в PostgreSQL.
 *
 * Используется для проверки идемпотентности обработки сообщений,
 * игнорирования устаревших версий и отсутствия изменений
 * при ошибках валидации.
 *
 * Сравниваются все поля записей, включая raw_payload,
 * технические даты и неактивные связи.
 */
private fun databaseState(): Map<String, List<String>> {
    return linkedMapOf(
        "AI" to querySnapshot(
            """
            SELECT to_jsonb(a)::text
            FROM meta_ai_agent_state a
            WHERE meta_agent_guid IN (?, ?)
            ORDER BY meta_agent_guid
            """.trimIndent(),
            META_AGENT_GUID,
            SECOND_AGENT_GUID,
        ),

        "EDAS" to querySnapshot(
            """
            SELECT to_jsonb(e)::text
            FROM meta_control_object_state e
            WHERE guid = ?
            """.trimIndent(),
            CONTROL_OBJECT_GUID,
        ),

        "NSI" to querySnapshot(
            """
            SELECT to_jsonb(n)::text
            FROM meta_nsi_value n
            WHERE value IN (?, ?, ?)
            ORDER BY directory, value
            """.trimIndent(),
            AGENT_STATUS_GUID.toString(),
            CRITICALITY_GUID.toString(),
            CONTROL_OBJECT_STATUS_GUID.toString(),
        ),

        "Связи" to querySnapshot(
            """
            SELECT to_jsonb(r)::text
            FROM initiative_meta_ai_object r
            WHERE initiative_id IN (
                SELECT id
                FROM ai_agent
                WHERE agent_id IN (?, ?, ?)
            )
            OR meta_agent_guid IN (?, ?)
            ORDER BY id
            """.trimIndent(),
            CROSSGOAL_KEY,
            SECOND_KEY,
            UNKNOWN_KEY,
            META_AGENT_GUID,
            SECOND_AGENT_GUID,
        ),

        "История" to testMetaSyncEvents().map { it.toString() },
    )
}

/**
 * Выполняет SQL-запрос и возвращает каждую найденную
 * запись в виде JSON-строки.
 *
 * @param sql SQL-запрос для получения снимка данных
 * @param parameters параметры SQL-запроса
 * @return список сериализованных записей
 */
private fun querySnapshot(
    sql: String,
    vararg parameters: Any,
): List<String> {
    return jdbcTemplate.query(
        sql,
        RowMapper<String> { resultSet, _ ->
            requireNotNull(resultSet.getString(1))
        },
        *parameters,
    )
}

```
