```java

<changeSet id="meta-integration-partition-completed-at" author="prm">
    <addColumn tableName="meta_integration_partition_state">
        <column name="completed_at" type="TIMESTAMP WITH TIME ZONE"/>
    </addColumn>
</changeSet>

/** Время первого достижения первоначальной границы партиции. */
@Column(
    name = "completed_at",
    columnDefinition = "TIMESTAMP WITH TIME ZONE"
)
var completedAt: OffsetDateTime? = null

package ru.sber.prm.sdex.repository

import jakarta.persistence.LockModeType
import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Lock
import org.springframework.data.jpa.repository.Modifying
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateEntity
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateId
import java.time.OffsetDateTime

/**
 * Доступ к техническому состоянию партиций Kafka
 * интеграции с META.
 */
@Repository
interface MetaIntegrationPartitionStateRepository :
    JpaRepository<MetaIntegrationPartitionStateEntity, MetaIntegrationPartitionStateId> {

    /**
     * Создаёт состояние партиции либо обновляет подтверждённый offset.
     *
     * При повторном назначении сохраняет первоначальные границы
     * и ранее зафиксированное время завершения загрузки.
     */
    @Modifying
    @Query(
        value = """
            INSERT INTO meta_integration_partition_state AS s (
                consumer_name,
                topic,
                partition,
                initial_start_offset,
                initial_end_offset,
                committed_offset,
                created_at,
                updated_at,
                completed_at
            )
            VALUES (
                :consumerName,
                :topic,
                :partition,
                :initialStartOffset,
                :initialEndOffset,
                CAST(:committedOffset AS bigint),
                :now,
                :now,
                CASE
                    WHEN :initialStartOffset = :initialEndOffset
                      OR CAST(:committedOffset AS bigint) >= :initialEndOffset
                    THEN CAST(:now AS timestamptz)
                    ELSE NULL
                END
            )
            ON CONFLICT (consumer_name, topic, partition)
            DO UPDATE SET
                committed_offset = EXCLUDED.committed_offset,
                updated_at = EXCLUDED.updated_at,
                completed_at = COALESCE(
                    s.completed_at,
                    CASE
                        WHEN s.initial_start_offset = s.initial_end_offset
                          OR EXCLUDED.committed_offset >= s.initial_end_offset
                        THEN EXCLUDED.updated_at
                        ELSE NULL
                    END
                )
        """,
        nativeQuery = true
    )
    fun initializePartition(
        @Param("consumerName") consumerName: String,
        @Param("topic") topic: String,
        @Param("partition") partition: Int,
        @Param("initialStartOffset") initialStartOffset: Long,
        @Param("initialEndOffset") initialEndOffset: Long,
        @Param("committedOffset") committedOffset: Long?,
        @Param("now") now: OffsetDateTime
    ): Int

    /**
     * Блокирует состояние партиции перед обновлением
     * подтверждённого offset.
     */
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT s
        FROM MetaIntegrationPartitionStateEntity s
        WHERE s.id = :id
    """)
    fun findByIdForUpdate(
        @Param("id") id: MetaIntegrationPartitionStateId
    ): MetaIntegrationPartitionStateEntity?
}

MetaIntegrationStorageService
В существующем классе заменить два метода. Остальные методы оставляем без изменений.
Метод initializePartition()
/**
 * Регистрирует техническое состояние партиции.
 *
 * При повторном назначении сохраняет первоначальные границы
 * и зафиксированное время завершения первоначальной загрузки.
 */
@Transactional
fun initializePartition(
    consumerName: String,
    topic: String,
    partition: Int,
    initialStartOffset: Long,
    initialEndOffset: Long,
    committedOffset: Long?
) {
    metaIntegrationPartitionStateRepository.initializePartition(
        consumerName = consumerName,
        topic = topic,
        partition = partition,
        initialStartOffset = initialStartOffset,
        initialEndOffset = initialEndOffset,
        committedOffset = committedOffset,
        now = OffsetDateTime.now()
    )
}


Метод updateCommittedOffset()
/**
 * Обновляет подтверждённую позицию чтения партиции.
 *
 * При первом достижении первоначальной границы
 * фиксирует время завершения её загрузки.
 *
 * @return true, если первоначальная граница достигнута
 * в результате текущего обновления
 */
@Transactional
fun updateCommittedOffset(
    consumerName: String,
    topic: String,
    partition: Int,
    committedOffset: Long
): Boolean {
    val id = MetaIntegrationPartitionStateId(
        consumerName = consumerName,
        topic = topic,
        partition = partition
    )

    val state = metaIntegrationPartitionStateRepository.findByIdForUpdate(id)
        ?: error(
            "META partition state not found: consumerName=$consumerName, topic=$topic, partition=$partition"
        )

    val previousOffset = state.committedOffset ?: state.initialStartOffset

    val reachedInitialEnd =
        previousOffset < state.initialEndOffset &&
            committedOffset >= state.initialEndOffset

    val now = OffsetDateTime.now()

    state.committedOffset = committedOffset
    state.updatedAt = now

    if (state.completedAt == null &&
        (state.initialStartOffset == state.initialEndOffset ||
            committedOffset >= state.initialEndOffset)
    ) {
        state.completedAt = now
    }

    metaIntegrationPartitionStateRepository.save(state)

    return reachedInitialEnd
}

MetaPartitionProgress
Добавить один метод в существующий класс.
/**
 * Возвращает полный известный состав партиций трёх топиков META.
 *
 * Ключом является пара consumer group и topic,
 * значением — множество номеров партиций.
 */
fun expectedPartitions(): Map<Pair<String, String>, Set<Int>> = expected


Он нужен для того, чтобы статистика не показывала завершение первоначальной загрузки, пока в БД ещё отсутствует состояние какой-либо ожидаемой партиции.
6. MetaIntegrationErrorResponse.kt
Создать DTO.

Этот код будет одинаковым в обоих микросервисах. Для бэкенда ниже укажу другой package.
package ru.sber.prm.sdex.dto.meta

import com.fasterxml.jackson.annotation.JsonInclude
import java.time.OffsetDateTime

/**
 * Краткая информация об ошибке обработки Kafka-сообщения.
 */
@JsonInclude(JsonInclude.Include.ALWAYS)
data class MetaIntegrationErrorResponse(
    val id: Long,
    val consumerName: String,
    val topic: String,
    val partition: Int,
    val offset: Long,
    val retryCount: Int,
    val errorCode: String?,
    val errorDescription: String,
    val createdAt: OffsetDateTime
)

/**
 * Страница журнала ошибок интеграции с META.
 */
data class MetaIntegrationErrorPage(
    val items: List<MetaIntegrationErrorResponse>,
    val page: Int,
    val size: Int,
    val totalItems: Long,
    val totalPages: Int
)

/**
 * Статус первоначальной загрузки данных META.
 */
enum class MetaInitialLoadStatus {
    NOT_STARTED,
    IN_PROGRESS,
    COMPLETED,
    COMPLETED_WITH_ERRORS
}

/**
 * Статистика первоначальной загрузки META.
 */
@JsonInclude(JsonInclude.Include.ALWAYS)
data class MetaIntegrationStatisticsResponse(
    val status: MetaInitialLoadStatus,
    val startedAt: OffsetDateTime?,
    val completedAt: OffsetDateTime?,
    val consumers: List<MetaConsumerStatisticsResponse>
)

/**
 * Статистика чтения топика группой потребителей.
 */
data class MetaConsumerStatisticsResponse(
    val consumerName: String,
    val topic: String,
    val errorCount: Long,
    val partitions: List<MetaPartitionStatisticsResponse>
)

/**
 * Статистика первоначального чтения партиции Kafka.
 */
@JsonInclude(JsonInclude.Include.ALWAYS)
data class MetaPartitionStatisticsResponse(
    val partition: Int,
    val initialEndOffset: Long,
    val committedOffset: Long?,
    val completed: Boolean
)


7. MetaIntegrationErrorRepository.kt
Заменить полностью. Существующие методы регистрации и закрытия ошибок сохраняются.
package ru.sber.prm.sdex.repository

import org.springframework.data.domain.Page
import org.springframework.data.domain.Pageable
import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.data.jpa.repository.Modifying
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import org.springframework.stereotype.Repository
import ru.sber.prm.sdex.dto.meta.MetaIntegrationErrorResponse
import ru.sber.prm.sdex.entity.MetaIntegrationErrorEntity
import ru.sber.prm.sdex.enumerator.MetaIntegrationErrorStatus
import java.time.OffsetDateTime

/**
 * Доступ к журналу ошибок обработки Kafka-сообщений META.
 */
@Repository
interface MetaIntegrationErrorRepository :
    JpaRepository<MetaIntegrationErrorEntity, Long> {

    /**
     * Возвращает ранее зарегистрированную ошибку Kafka-сообщения.
     */
    fun findByConsumerNameAndTopicAndPartitionAndMessageOffset(
        consumerName: String,
        topic: String,
        partition: Int,
        messageOffset: Long
    ): MetaIntegrationErrorEntity?

    /**
     * Закрывает ранее зарегистрированную ошибку
     * при успешной повторной обработке сообщения.
     */
    @Modifying
    @Query("""
        UPDATE MetaIntegrationErrorEntity error
        SET error.status = :resolvedStatus,
            error.resolvedAt = :resolvedAt,
            error.updatedAt = :resolvedAt
        WHERE error.consumerName = :consumerName
          AND error.topic = :topic
          AND error.partition = :partition
          AND error.messageOffset = :messageOffset
          AND error.status = :pendingStatus
    """)
    fun markResolved(
        @Param("consumerName") consumerName: String,
        @Param("topic") topic: String,
        @Param("partition") partition: Int,
        @Param("messageOffset") messageOffset: Long,
        @Param("pendingStatus") pendingStatus: MetaIntegrationErrorStatus,
        @Param("resolvedStatus") resolvedStatus: MetaIntegrationErrorStatus,
        @Param("resolvedAt") resolvedAt: OffsetDateTime
    ): Int

    /**
     * Возвращает страницу зарегистрированных ошибок
     * от новых к старым без загрузки содержимого payload.
     */
    @Query(
        value = """
            SELECT new ru.sber.prm.sdex.dto.meta.MetaIntegrationErrorResponse(
                e.id,
                e.consumerName,
                e.topic,
                e.partition,
                e.messageOffset,
                e.retryCount,
                e.errorCode,
                e.errorDescription,
                e.createdAt
            )
            FROM MetaIntegrationErrorEntity e
            ORDER BY e.createdAt DESC, e.id DESC
        """,
        countQuery = """
            SELECT COUNT(e)
            FROM MetaIntegrationErrorEntity e
        """
    )
    fun findErrors(pageable: Pageable): Page<MetaIntegrationErrorResponse>

    /**
     * Количество зарегистрированных ошибок
     * по группе потребителей и топику.
     */
    interface ErrorCount {
        val consumerName: String
        val topic: String
        val errorCount: Long
    }

    /**
     * Подсчитывает количество записей журнала ошибок
     * для каждого consumer и topic.
     */
    @Query("""
        SELECT e.consumerName AS consumerName,
               e.topic AS topic,
               COUNT(e) AS errorCount
        FROM MetaIntegrationErrorEntity e
        GROUP BY e.consumerName, e.topic
    """)
    fun countErrorsByConsumerAndTopic(): List<ErrorCount>
}


8. MetaIntegrationAdminService.kt
Новый сервис для получения списка ошибок, детализации и статистики.
package ru.sber.prm.sdex.service.meta

import com.fasterxml.jackson.databind.DeserializationFeature
import com.fasterxml.jackson.databind.JsonNode
import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.databind.node.NullNode
import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.core.env.Environment
import org.springframework.data.domain.PageRequest
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import org.springframework.web.server.ResponseStatusException
import ru.sber.prm.sdex.dto.meta.*
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateEntity
import ru.sber.prm.sdex.entity.MetaIntegrationPartitionStateId
import ru.sber.prm.sdex.kafka.meta.MetaMessageSource
import ru.sber.prm.sdex.kafka.meta.MetaPartitionProgress
import ru.sber.prm.sdex.repository.MetaIntegrationErrorRepository
import ru.sber.prm.sdex.repository.MetaIntegrationPartitionStateRepository
import java.io.IOException
import java.time.ZoneOffset
import java.util.ArrayDeque
import java.util.Base64
import java.util.Locale

/**
 * Предоставляет административные сведения об интеграции с META.
 *
 * Выполняет чтение журнала ошибок, диагностических данных
 * и статистики первоначальной загрузки Kafka-топиков.
 */
@Service
class MetaIntegrationAdminService(
    private val errorRepository: MetaIntegrationErrorRepository,
    private val partitionRepository: MetaIntegrationPartitionStateRepository,
    private val progress: MetaPartitionProgress,
    private val environment: Environment,
    private val objectMapper: ObjectMapper
) {

    private val reader = objectMapper.reader()
        .with(DeserializationFeature.FAIL_ON_TRAILING_TOKENS)

    /**
     * Возвращает страницу зарегистрированных ошибок
     * с сортировкой по времени создания от новых к старым.
     *
     * @param page номер страницы
     * @param size количество записей на странице
     * @return страница журнала ошибок
     */
    @Transactional(readOnly = true)
    fun getErrors(page: Int, size: Int): MetaIntegrationErrorPage {
        if (page < 0 || size !in 1..100 || page.toLong() * size > Int.MAX_VALUE) {
            throw ResponseStatusException(
                HttpStatus.BAD_REQUEST,
                "Некорректные параметры пагинации"
            )
        }

        val result = errorRepository.findErrors(
            PageRequest.of(page, size)
        )

        val items = result.content.map {
            it.copy(
                errorDescription = it.errorDescription.lineSequence().first(),
                createdAt = it.createdAt.withOffsetSameInstant(ZoneOffset.UTC)
            )
        }

        return MetaIntegrationErrorPage(
            items = items,
            page = result.number,
            size = result.size,
            totalItems = result.totalElements,
            totalPages = result.totalPages
        )
    }

    /**
     * Возвращает разрешённое содержимое диагностического сообщения.
     *
     * Декодирует сохранённое содержимое Base64 и исключает
     * запрещённые атрибуты К2 и stack trace.
     *
     * @param errorId идентификатор ошибки
     * @return диагностическое JSON-сообщение или JSON null
     */
    @Transactional(readOnly = true)
    fun getErrorPayload(errorId: Long): JsonNode {
        val error = errorRepository.findById(errorId).orElseThrow {
            ResponseStatusException(
                HttpStatus.NOT_FOUND,
                "Ошибка интеграции не найдена"
            )
        }

        val stored = error.payload as? ObjectNode
            ?: return NullNode.getInstance()

        val payload = if (stored.has("rawBase64")) {
            val encoded = stored.get("rawBase64")?.textValue()
                ?: return NullNode.getInstance()

            try {
                reader.readTree(
                    Base64.getDecoder().decode(encoded)
                ) as? ObjectNode
            } catch (ex: IllegalArgumentException) {
                null
            } catch (ex: IOException) {
                null
            }
        } else {
            stored.deepCopy()
        } ?: return NullNode.getInstance()

        excludeRestrictedFields(payload)

        return payload
    }

    /**
     * Возвращает статистику первоначальной загрузки трёх топиков META.
     *
     * Учитывает сохранённые состояния всех ожидаемых партиций,
     * включая партиции других экземпляров prm-integr.
     *
     * @return текущее состояние первоначальной загрузки
     */
    @Transactional(
        readOnly = true,
        isolation = Isolation.REPEATABLE_READ
    )
    fun getStatistics(): MetaIntegrationStatisticsResponse {
        val sources = MetaPartitionProgress.BINDINGS.map { binding ->
            val prefix = "spring.cloud.stream.bindings.$binding"

            environment.getRequiredProperty("$prefix.group") to
                environment.getRequiredProperty("$prefix.destination")
        }.toSet()

        val expected = progress.expectedPartitions()

        val states = partitionRepository.findAll()
            .filter { (it.id.consumerName to it.id.topic) in sources }

        val statesById = states.associateBy { it.id }

        val expectedIds = expected.flatMap { (source, partitions) ->
            partitions.map { partition ->
                MetaIntegrationPartitionStateId(
                    consumerName = source.first,
                    topic = source.second,
                    partition = partition
                )
            }
        }

        val allCompleted =
            expected.keys == sources &&
                expected.values.all { it.isNotEmpty() } &&
                expectedIds.all { id ->
                    statesById[id]?.let(::isCompleted) == true
                }

        val counts = errorRepository.countErrorsByConsumerAndTopic()
            .associate {
                (it.consumerName to it.topic) to it.errorCount
            }

        val groupedStates = states.groupBy {
            it.id.consumerName to it.id.topic
        }

        val consumers = sources
            .sortedWith(compareBy({ it.first }, { it.second }))
            .map { source ->
                MetaConsumerStatisticsResponse(
                    consumerName = source.first,
                    topic = source.second,
                    errorCount = counts[source] ?: 0L,
                    partitions = groupedStates[source].orEmpty()
                        .sortedBy { it.id.partition }
                        .map {
                            MetaPartitionStatisticsResponse(
                                partition = it.id.partition,
                                initialEndOffset = it.initialEndOffset,
                                committedOffset = it.committedOffset,
                                completed = isCompleted(it)
                            )
                        }
                )
            }

        val status = when {
            states.isEmpty() -> MetaInitialLoadStatus.NOT_STARTED

            !allCompleted -> MetaInitialLoadStatus.IN_PROGRESS

            consumers.any { it.errorCount > 0 } ->
                MetaInitialLoadStatus.COMPLETED_WITH_ERRORS

            else -> MetaInitialLoadStatus.COMPLETED
        }

        val completedAt = if (allCompleted) {
            expectedIds.map { id ->
                requireNotNull(statesById.getValue(id).completedAt)
            }.maxOrNull()?.withOffsetSameInstant(ZoneOffset.UTC)
        } else {
            null
        }

        return MetaIntegrationStatisticsResponse(
            status = status,
            startedAt = states.mapNotNull { it.createdAt }
                .minOrNull()
                ?.withOffsetSameInstant(ZoneOffset.UTC),
            completedAt = completedAt,
            consumers = consumers
        )
    }

    /**
     * Проверяет достижение первоначальной границы партиции.
     *
     * Пустая на момент начала загрузки партиция
     * считается завершённой.
     */
    private fun isCompleted(
        state: MetaIntegrationPartitionStateEntity
    ): Boolean =
        state.initialStartOffset == state.initialEndOffset ||
            state.committedOffset?.let { it >= state.initialEndOffset } == true

    /**
     * Исключает запрещённые атрибуты и stack trace
     * из всех вложенных объектов диагностического сообщения.
     */
    private fun excludeRestrictedFields(payload: ObjectNode) {
        val pending = ArrayDeque<JsonNode>()

        pending.add(payload)

        while (pending.isNotEmpty()) {
            val node = pending.removeFirst()

            if (node is ObjectNode) {
                val keys = node.fieldNames()
                    .asSequence()
                    .filter { normalizeField(it) in RESTRICTED_FIELDS }
                    .toList()

                node.remove(keys)
            }

            if (node.isContainerNode) {
                node.elements().forEachRemaining {
                    pending.add(it)
                }
            }
        }
    }

    private companion object {

        /** Атрибуты, исключаемые из диагностических данных. */
        val RESTRICTED_FIELDS = (
            MetaMessageSource.entries.flatMap { it.excludedFields } +
                listOf("stackTrace", "rawBase64")
            ).map(::normalizeField).toSet()

        /** Приводит наименование атрибута к единому формату. */
        fun normalizeField(value: String): String =
            value.lowercase(Locale.ROOT)
                .replace("_", "")
                .replace("-", "")
    }
}


9. InternalMetaIntegrationAdminController.kt
Новый внутренний контроллер интегра. Используем существующий механизм межсервисной авторизации @IntrospectApiKey.
package ru.sber.prm.sdex.controller.meta

import com.fasterxml.jackson.databind.JsonNode
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RequestParam
import org.springframework.web.bind.annotation.RestController
import ru.sber.prm.auth.aspect.IntrospectApiKey
import ru.sber.prm.sdex.dto.meta.MetaIntegrationErrorPage
import ru.sber.prm.sdex.dto.meta.MetaIntegrationStatisticsResponse
import ru.sber.prm.sdex.service.meta.MetaIntegrationAdminService

/**
 * Внутренний контроллер получения административных
 * данных интеграции с META.
 */
@RestController
@RequestMapping("/internal/v1/meta")
class InternalMetaIntegrationAdminController(
    private val service: MetaIntegrationAdminService
) {

    /** Возвращает страницу зарегистрированных ошибок. */
    @IntrospectApiKey
    @GetMapping("/errors")
    fun getErrors(
        @RequestParam(name = "page", defaultValue = "0") page: Int,
        @RequestParam(name = "size", defaultValue = "20") size: Int
    ): MetaIntegrationErrorPage =
        service.getErrors(page, size)

    /** Возвращает разрешённое содержимое payload ошибки. */
    @IntrospectApiKey
    @GetMapping("/errors/{errorId}")
    fun getErrorPayload(
        @PathVariable("errorId") errorId: Long
    ): JsonNode =
        service.getErrorPayload(errorId)

    /** Возвращает статистику первоначальной загрузки META. */
    @IntrospectApiKey
    @GetMapping("/statistics")
    fun getStatistics(): MetaIntegrationStatisticsResponse =
        service.getStatistics()
}


/**
     * Получает признак завершения первоначальной загрузки META.
     */
    @GetMapping("/internal/v1/meta/initial-load/completed")
    fun isInitialLoadComplete(): Boolean

    /**
     * Получает страницу журнала ошибок интеграции.
     */
    @GetMapping("/internal/v1/meta/errors")
    fun getErrors(
        @RequestParam("page") page: Int,
        @RequestParam("size") size: Int
    ): MetaIntegrationErrorPage

    /**
     * Получает диагностическое содержимое сообщения
     * по идентификатору ошибки.
     */
    @GetMapping("/internal/v1/meta/errors/{errorId}")
    fun getErrorPayload(
        @PathVariable("errorId") errorId: Long
    ): JsonNode?

    /**
     * Получает статистику первоначальной загрузки META.
     */
    @GetMapping("/internal/v1/meta/statistics")
    fun getStatistics(): MetaIntegrationStatisticsResponse

    package ru.sber.prm.service.meta

import feign.FeignException
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import ru.sber.prm.client.meta.InternalMetaInitialLoadFeignClient
import ru.sber.prm.dto.meta.MetaIntegrationErrorPage
import ru.sber.prm.dto.meta.MetaIntegrationStatisticsResponse
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.exception.AiResponseException
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import tools.jackson.databind.JsonNode
import tools.jackson.databind.node.NullNode

/**
 * Предоставляет административные сведения
 * об интеграции с META.
 *
 * Получает данные из prm-integr через внутренний REST API.
 */
@Service
class MetaIntegrationAdminService(
    private val client: InternalMetaInitialLoadFeignClient
) {

    /**
     * Возвращает страницу зарегистрированных ошибок интеграции.
     *
     * @param page номер страницы
     * @param size количество записей на странице
     * @return страница ошибок
     */
    fun getErrors(
        page: Int,
        size: Int
    ): MetaIntegrationErrorPage {
        if (page < 0 || size !in 1..100 || page.toLong() * size > Int.MAX_VALUE) {
            throw AiBadRequestException(
                errorCode = IncorrectInputValue,
                message = "Некорректные параметры пагинации"
            )
        }

        return readIntegr {
            client.getErrors(page, size)
        }
    }

    /**
     * Возвращает разрешённое содержимое диагностического сообщения.
     *
     * @param errorId идентификатор ошибки
     * @return диагностическое содержимое сообщения
     * @throws AiResponseException если ошибка не найдена
     */
    fun getErrorPayload(errorId: Long): JsonNode =
        readIntegr(errorDetails = true) {
            client.getErrorPayload(errorId)
                ?: NullNode.getInstance()
        }

    /**
     * Возвращает статистику первоначальной загрузки META.
     */
    fun getStatistics(): MetaIntegrationStatisticsResponse =
        readIntegr {
            client.getStatistics()
        }

    /**
     * Выполняет обращение к prm-integr и преобразует
     * ошибки межсервисного взаимодействия в исключения публичного API.
     *
     * @param errorDetails признак запроса детализации ошибки
     * @param action операция получения данных
     * @return результат выполнения операции
     */
    private fun <T> readIntegr(
        errorDetails: Boolean = false,
        action: () -> T
    ): T = try {
        action()
    } catch (ex: FeignException) {
        if (errorDetails && ex.status() == 404) {
            throw AiResponseException(
                status = HttpStatus.NOT_FOUND,
                errorCode = "META_INTEGRATION_ERROR_NOT_FOUND",
                message = "Ошибка интеграции не найдена"
            )
        }

        throw AiResponseException(
            status = HttpStatus.INTERNAL_SERVER_ERROR,
            errorCode = "META_INTEGRATION_READ_ERROR",
            message = "Не удалось получить данные интеграции с META"
        )
    }
}

package ru.sber.prm.controller

import io.swagger.v3.oas.annotations.Operation
import org.springframework.security.access.prepost.PreAuthorize
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RequestParam
import org.springframework.web.bind.annotation.RestController
import ru.sber.prm.audit.PlatformAudit
import ru.sber.prm.dto.meta.MetaIntegrationErrorPage
import ru.sber.prm.dto.meta.MetaIntegrationStatisticsResponse
import ru.sber.prm.service.meta.MetaIntegrationAdminService
import tools.jackson.databind.JsonNode

/**
 * Административный REST-контроллер интеграции с META.
 *
 * Предоставляет журнал ошибок обработки Kafka-сообщений,
 * диагностические данные и статистику первоначальной загрузки.
 */
@RestController
@RequestMapping("/api/v1/admin/meta-integration")
class AdminMetaIntegrationController(
    private val service: MetaIntegrationAdminService
) {

    /**
     * Возвращает страницу ошибок обработки Kafka-сообщений
     * с сортировкой от новых к старым.
     */
    @GetMapping("/errors")
    @PreAuthorize("hasAuthority('TRANSFORMATION_OFFICE')")
    @PlatformAudit(
        dataType = "get_ii_agent_export_error",
        actionType = "get",
        value = "Получение данных по связанным ии агентам"
    )
    @Operation(summary = "Получение списка ошибок интеграции с META")
    fun getErrors(
        @RequestParam(name = "page", defaultValue = "0") page: Int,
        @RequestParam(name = "size", defaultValue = "20") size: Int
    ): MetaIntegrationErrorPage =
        service.getErrors(page, size)

    /**
     * Возвращает разрешённое содержимое диагностического
     * сообщения по идентификатору ошибки.
     */
    @GetMapping("/errors/{errorId}")
    @PreAuthorize("hasAuthority('TRANSFORMATION_OFFICE')")
    @PlatformAudit(
        dataType = "get_ii_agent_export_error_detail",
        actionType = "get",
        value = "Получение данных по связанным ии агентам"
    )
    @Operation(summary = "Получение диагностических данных ошибки интеграции")
    fun getErrorPayload(
        @PathVariable("errorId") errorId: Long
    ): JsonNode =
        service.getErrorPayload(errorId)

    /**
     * Возвращает статус первоначальной загрузки META,
     * прогресс чтения партиций и количество ошибок.
     */
    @GetMapping("/statistics")
    @PreAuthorize("hasAuthority('TRANSFORMATION_OFFICE')")
    @PlatformAudit(
        dataType = "get_ii_agent_export",
        actionType = "get",
        value = "Получение данных по связанным ии агентам"
    )
    @Operation(summary = "Получение статистики интеграции с META")
    fun getStatistics(): MetaIntegrationStatisticsResponse =
        service.getStatistics()
}

```
