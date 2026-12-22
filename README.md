```java

MetaAiObjectHistoryResponse.kt — заменить полностью
Меняем LocalDateTime на Instant, чтобы возвращать дату в формате 2026-11-09T12:30:00Z, как в документации.
package ru.sber.prm.dto.metaaiobjects

import io.swagger.v3.oas.annotations.media.Schema
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import java.time.Instant

/**
 * Запись истории изменений связанных AI-объектов инициативы.
 */
@Schema(description = "История изменений связанных ИИ-агентов и LLM-решений")
data class MetaAiObjectHistoryResponse(

    @field:Schema(description = "ID записи истории")
    val id: Long,

    @field:Schema(description = "Дата и время события в UTC")
    val eventAt: Instant,

    @field:Schema(description = "Тип события")
    val eventType: InitiativeAiObjectEventType,

    @field:Schema(description = "Количество уникальных изменённых объектов")
    val changedObjectsCount: Int,

    @field:Schema(description = "Описание события")
    val message: String,

    @field:Schema(description = "Редактор импорта или META")
    val editor: String
)

2. InitiativeAiObjectHistoryRepository.kt — заменить полностью
Добавляем фильтрацию по типам событий непосредственно в запросе к БД.

Это важно для корректного расчёта totalElements, totalPages и заполнения страниц.
package ru.sber.prm.repository

import org.springframework.data.domain.Page
import org.springframework.data.domain.Pageable
import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType

/**
 * Репозиторий истории изменений связанных AI-объектов инициатив.
 */
@Repository
interface InitiativeAiObjectHistoryRepository : JpaRepository<InitiativeAiObjectHistoryEntity, Long> {

    /** Возвращает страницу событий инициативы указанных типов. */
    @Query("""
        SELECT h
        FROM InitiativeAiObjectHistoryEntity h
        WHERE h.initiative.id = :initiativeId
          AND h.eventType IN :eventTypes
    """)
    fun findByInitiativeIdAndEventTypeIn(
        @Param("initiativeId") initiativeId: Long,
        @Param("eventTypes") eventTypes: Collection<InitiativeAiObjectEventType>,
        pageable: Pageable
    ): Page<InitiativeAiObjectHistoryEntity>
}

Старый метод findByInitiativeId() в предоставленном коде использовался только в MetaAiObjectHistoryReader. Если в проекте остались другие его вызовы, можешь сохранить оба метода.
3. MetaAiObjectHistoryReader.kt — заменить полностью
Основные изменения находятся здесь.
package ru.sber.prm.service.metaaiobjects.history

import org.springframework.data.domain.Page
import org.springframework.data.domain.PageRequest
import org.springframework.data.domain.Sort
import org.springframework.data.repository.findByIdOrNull
import org.springframework.stereotype.Service
import ru.sber.prm.dto.auth.UserAccountDto
import ru.sber.prm.dto.metaaiobjects.MetaAiObjectHistoryResponse
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiNotFoundException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.service.auth.UserAccountService
import ru.sber.prm.utils.Metadata.ErrorMessages.INITIATIVE_NOT_FOUND
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import java.time.ZoneId

/** Загружает историю инициативы и формирует ответ для пользователя. */
@Service
class MetaAiObjectHistoryReader(
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository,
    private val userAccountService: UserAccountService,
    private val messageProvider: MessageProvider
) {

    /** Возвращает события в порядке убывания даты и идентификатора. */
    fun getHistory(initiativeId: Long, page: Int, size: Int): Page<MetaAiObjectHistoryResponse> {
        validateRequest(initiativeId, page, size)
        validateInitiative(initiativeId)

        val pageable = PageRequest.of(page, size, Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id")))

        val events = historyRepository.findByInitiativeIdAndEventTypeIn(initiativeId, VISIBLE_EVENTS, pageable)

        val users = loadUsers(events.content)

        return events.map { event ->
            val createdAt = requireNotNull(event.createdAt) {
                "Не указана дата события истории ${event.id}"
            }

            MetaAiObjectHistoryResponse(
                id = event.id,
                eventAt = createdAt.atZone(ZoneId.systemDefault()).toInstant(),
                eventType = event.eventType,
                changedObjectsCount = event.changedObjectsCount,
                message = buildMessage(event.changedObjectsCount),
                editor = resolveEditor(event, users)
            )
        }
    }

    private fun validateRequest(initiativeId: Long, page: Int, size: Int) {
        if (initiativeId <= 0 || page < 0 || size !in 1..100) {
            throw AiBadRequestException(
                errorCode = IncorrectInputValue,
                message = messageProvider[IncorrectInputValue]
            )
        }
    }

    private fun validateInitiative(initiativeId: Long) {
        aiAgentRepository.findByIdOrNull(initiativeId)
            ?.takeIf { it.disabled != true }
            ?: throw AiNotFoundException(
                errorCode = INITIATIVE_NOT_FOUND,
                message = messageProvider[INITIATIVE_NOT_FOUND]
            )
    }

    /** Автоматическим событиям не требуется запрос учётных записей. */
    private fun loadUsers(events: List<InitiativeAiObjectHistoryEntity>): Map<Long, UserAccountDto> {
        val userIds = events.asSequence()
            .filter { it.eventType != InitiativeAiObjectEventType.META_SYNC }
            .mapNotNull { it.createdBy?.toLongOrNull() }
            .toSet()

        return if (userIds.isEmpty()) emptyMap() else userAccountService.getUsersByIds(userIds)
    }

    /** Для автоматических событий возвращает META, для импорта — исходного редактора. */
    private fun resolveEditor(event: InitiativeAiObjectHistoryEntity, users: Map<Long, UserAccountDto>): String {
        if (event.eventType == InitiativeAiObjectEventType.META_SYNC) return "META"

        return event.createdBy?.toLongOrNull()
            ?.let { users[it] }
            ?.let { userAccountService.getFullName(it) }
            ?.takeIf { it.isNotBlank() }
            ?: event.createdByName?.takeIf { it.isNotBlank() }
            ?: event.createdBy.orEmpty()
    }

    /** Формирует пользовательское сообщение с учётом количества объектов. */
    private fun buildMessage(count: Int): String {
        val word = if (count % 10 == 1 && count % 100 != 11) "объекту" else "объектам"

        return "Получены новые сведения по $count $word инициативы"
    }

    private companion object {
        val VISIBLE_EVENTS = setOf(
            InitiativeAiObjectEventType.FILE_IMPORT,
            InitiativeAiObjectEventType.META_SYNC
        )
    }
}

/** Возвращает историю изменений инициативы от новых событий к старым. */
@GetMapping("/{initiativeId}/meta-ai-objects/history")
@PlatformAudit(dataType = GetIiAgentHistory, actionType = GetMetaAiObject, value = "Получение истории по связанным ии агентам")
@PreAuthorize("hasAnyAuthority('TRANSFORMATION_OFFICE', 'CMS_ADMIN', 'PROJECT_OFFICE')")
@Operation(summary = "Получение истории изменений связанных ИИ-агентов и LLM-решений")
fun getMetaAiObjectsHistory(
    @PathVariable("initiativeId") initiativeId: Long,
    @RequestParam(name = "page", defaultValue = "0") page: Int,
    @RequestParam(name = "size", defaultValue = "20") size: Int
): Page<MetaAiObjectHistoryResponse> {
    return metaAiObjectsHistoryService.getHistory(initiativeId, page, size)
}

```
