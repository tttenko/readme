```java
import org.springframework.stereotype.Component
import org.springframework.transaction.annotation.Transactional
import java.text.MessageFormat

/**
 * Обновляет связанные AI-объекты инициативы записями КЭ (initiative_meta_ai_object).
 *
 * Новые значения добавляются с source = MANUAL и CROSSGOAL инициативы,
 * ранее деактивированные значения реактивируются без изменения источника,
 * отсутствующие в запросе записи деактивируются.
 */
@Component
class CiSolutionsUpdater(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val userInfoProvider: UserInfoProvider,
    private val messageProvider: MessageProvider
) {

    /**
     * Синхронизирует КЭ инициативы с переданным списком значений.
     *
     * @param agent сущность инициативы
     * @param rawCiSolutionsValue входное значение (список строк или null)
     */
    @Transactional
    fun updateCiSolutions(agent: AIAgentEntity, rawCiSolutionsValue: Any?) {
        val requestedCiValues = parseCiSolutions(rawCiSolutionsValue)

        val existingObjects =
            initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(agent.id)

        val existingByCi = existingObjects.associateBy { it.ciSolution }
        val currentUserId = userInfoProvider.currentUser().id.toString()

        // CROSSGOAL запрашивается только при создании нового КЭ.
        val crossgoal by lazy { getCrossgoal(agent) }

        requestedCiValues.forEach { ciValue ->
            val existing = existingByCi[ciValue]

            when {
                existing == null -> {
                    createNewCiSolution(
                        agent = agent,
                        crossgoal = crossgoal,
                        ciValue = ciValue,
                        currentUserId = currentUserId
                    )
                }

                !existing.isActive -> {
                    existing.isActive = true
                    existing.updatedBy = currentUserId
                }
            }
        }

        existingObjects.forEach { obj ->
            if (obj.isActive && obj.ciSolution !in requestedCiValues) {
                obj.isActive = false
                obj.updatedBy = currentUserId
            }
        }
    }

    /**
     * Создаёт новую связь КЭ с инициативой.
     */
    private fun createNewCiSolution(
        agent: AIAgentEntity,
        crossgoal: String,
        ciValue: String,
        currentUserId: String
    ) {
        val newObject = InitiativeMetaAiObjectEntity(
            initiative = agent,
            crossgoal = crossgoal,
            ciSolution = ciValue,
            source = InitiativeMetaAiObjectSource.MANUAL,
            isActive = true,
            createdBy = currentUserId
        )

        initiativeMetaAiObjectRepository.save(newObject)
    }

    /**
     * Получает CROSSGOAL инициативы из связанной записи Jira.
     *
     * Если CROSSGOAL отсутствует, возвращается контролируемая
     * бизнес-ошибка HTTP 400 вместо Internal Server Error.
     */
    private fun getCrossgoal(agent: AIAgentEntity): String {
        return agent.jiraIssues
            .firstOrNull {
                it.project.equals("crossgoal", ignoreCase = true) &&
                    it.type.equals("initiative", ignoreCase = true)
            }
            ?.jiraKey
            ?.trim()
            ?.takeIf { it.isNotEmpty() }
            ?: throw AiBadRequestException(
                errorCode = INITIATIVE_CROSSGOAL_NOT_FOUND,
                message = MessageFormat.format(
                    messageProvider[INITIATIVE_CROSSGOAL_NOT_FOUND],
                    agent.id
                )
            )
    }

    /**
     * Преобразует входное значение в уникальный набор строк.
     */
    private fun parseCiSolutions(rawCiSolutionsValue: Any?): Set<String> {
        if (rawCiSolutionsValue == null) return emptySet()

        val rawList = rawCiSolutionsValue as? List<*>
            ?: return emptySet()

        return rawList
            .mapNotNull { value ->
                when (value) {
                    is String -> value.trim().takeIf { it.isNotEmpty() }
                    is Number -> value.toString()
                    else -> null
                }
            }
            .toSet()
    }
}

```
