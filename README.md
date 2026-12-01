```java
/**
 * Получает активные КЭ инициатив для выгрузки портфеля.
 */
@Query("""
    SELECT
        obj.initiative.id AS initiativeId,
        obj.ciSolution AS ciSolution
    FROM InitiativeMetaAiObjectEntity obj
    WHERE obj.initiative.id IN :initiativeIds
      AND obj.isActive = true
      AND obj.ciSolution IS NOT NULL
    ORDER BY obj.initiative.id, obj.ciSolution
""")
fun findActiveCiSolutionsForExport(
    @Param("initiativeIds") initiativeIds: Collection<Long>
): List<InitiativeCiSolutionExportProjection>

interface InitiativeCiSolutionExportProjection {
    val initiativeId: Long
    val ciSolution: String
}

/**
 * Пакетно загружает активные КЭ инициатив из initiative_meta_ai_object.
 */
private fun loadActiveCiSolutionsByInitiativeId(
    initiativeIds: Collection<Long>
): Map<Long, List<String>> {
    if (initiativeIds.isEmpty()) return emptyMap()

    return initiativeIds.chunked(500)
        .flatMap { ids ->
            initiativeMetaAiObjectRepository.findActiveCiSolutionsForExport(ids)
        }
        .groupBy { it.initiativeId }
        .mapValues { (_, rows) ->
            rows.map { it.ciSolution.trim() }
                .filter { it.isNotEmpty() }
                .distinct()
                .sorted()
        }
}


```
