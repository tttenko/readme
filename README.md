```java

1.1. PrmAiBackendFeignClient.kt
Заменить существующий класс.
package ru.sber.prm.sdex.client.meta.feign

import com.fasterxml.jackson.databind.node.ObjectNode
import org.springframework.cloud.openfeign.FeignClient
import org.springframework.http.MediaType
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import ru.sber.prm.sdex.client.meta.config.PrmAiBackendFeignClientConfiguration

/**
 * Клиент взаимодействия с AI Backend для синхронизации данных META.
 */
@FeignClient(
    name = "prm-ai-backend",
    url = "\${subsystems.prm-ai-backend.base-url}",
    configuration = [PrmAiBackendFeignClientConfiguration::class]
)
interface PrmAiBackendFeignClient {

    /**
     * Передаёт сведения об объекте управления ЕДАС.
     *
     * @param request содержимое сообщения Kafka
     */
    @PostMapping(
        value = ["/internal/v1/meta/edas/control-objects"],
        consumes = [MediaType.APPLICATION_JSON_VALUE]
    )
    fun receiveEdasControlObject(@RequestBody request: ObjectNode)

    /**
     * Передаёт элемент нормативно-справочной информации META.
     *
     * @param request содержимое сообщения Kafka
     */
    @PostMapping(
        value = ["/internal/v1/meta/nsi/items"],
        consumes = [MediaType.APPLICATION_JSON_VALUE]
    )
    fun receiveMetaNsiItem(@RequestBody request: ObjectNode)

    /**
     * Передаёт сведения об AI-агенте META.
     *
     * @param request содержимое сообщения Kafka
     */
    @PostMapping(
        value = ["/internal/v1/meta/ai-agents"],
        consumes = [MediaType.APPLICATION_JSON_VALUE]
    )
    fun receiveMetaAiAgent(@RequestBody request: ObjectNode)

    /**
     * Уведомляет AI Backend о завершении первоначальной загрузки
     * данных по всем трём топикам META.
     */
    @PostMapping("/internal/v1/meta/initial-load/complete")
    fun completeInitialLoad()
}

1.2. MetaPartitionProgress.kt
Заменить существующий класс.
package ru.sber.prm.sdex.kafka.meta

import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.common.TopicPartition
import org.slf4j.LoggerFactory
import org.springframework.beans.factory.DisposableBean
import org.springframework.context.ApplicationListener
import org.springframework.core.env.Environment
import org.springframework.kafka.event.ListenerContainerIdleEvent
import org.springframework.stereotype.Component
import ru.sber.prm.sdex.client.meta.feign.PrmAiBackendFeignClient
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.Executors
import java.util.concurrent.RejectedExecutionException
import java.util.concurrent.TimeUnit
import java.util.concurrent.atomic.AtomicBoolean

/**
 * Контролирует завершение первоначальной загрузки данных META.
 *
 * Отслеживает достижение первоначальных границ всех партиций трёх топиков,
 * обновляет подтверждённые offsets и уведомляет AI Backend
 * о завершении первоначальной загрузки.
 */
@Component
class MetaPartitionProgress(
    private val storage: MetaIntegrationStorageService,
    private val environment: Environment,
    private val backend: PrmAiBackendFeignClient
) : ApplicationListener<ListenerContainerIdleEvent>, DisposableBean {

    private val log = LoggerFactory.getLogger(javaClass)

    private val executor = Executors.newSingleThreadExecutor { task ->
        Thread(task, "meta-initial-load")
    }

    private val failedOffsets = ConcurrentHashMap.newKeySet<Pair<String, TopicPartition>>()
    private val retry = AtomicBoolean(false)

    /** Признак успешного уведомления AI Backend в рамках текущего экземпляра приложения. */
    private var notified = false

    /** Полный состав ожидаемых партиций по группам потребителей и топикам. */
    @Volatile
    private var expected: Map<Pair<String, String>, Set<Int>> = emptyMap()

    /**
     * Получает полный состав партиций всех трёх топиков META
     * и инициирует проверку завершения первоначальной загрузки.
     *
     * Вызывается после назначения партиций Kafka, включая повторное
     * назначение при перезапуске приложения или ребалансировке.
     *
     * @param consumer текущий Kafka Consumer
     */
    fun reportInitialLoad(consumer: Consumer<*, *>) {
        try {
            val partitions = BINDINGS.associate { binding ->
                val prefix = "spring.cloud.stream.bindings.$binding"

                val group = environment.getRequiredProperty("$prefix.group")
                val topic = environment.getRequiredProperty("$prefix.destination")

                val partitionNumbers = consumer.partitionsFor(topic)
                    .map { it.partition() }
                    .toSet()

                (group to topic) to partitionNumbers
            }

            check(partitions.size == BINDINGS.size && partitions.values.none { it.isEmpty() })

            expected = partitions

            checkCompletion()
        } catch (ex: RuntimeException) {
            expected = emptyMap()

            log.warn("META partition metadata unavailable", ex)
        }
    }

    /**
     * Обновляет подтверждённый offset партиции после успешного ACK.
     *
     * При достижении первоначальной границы партиции инициирует
     * проверку завершения загрузки по всем топикам META.
     *
     * @param consumer текущий Kafka Consumer
     * @param group наименование группы потребителей
     * @param partition обработанная партиция Kafka
     */
    fun afterAck(consumer: Consumer<*, *>, group: String, partition: TopicPartition) {
        try {
            val offset = checkNotNull(
                consumer.committed(setOf(partition))[partition]?.offset()
            )

            val reached = storage.updateCommittedOffset(
                consumerName = group,
                topic = partition.topic(),
                partition = partition.partition(),
                committedOffset = offset
            )

            val recovered = failedOffsets.remove(group to partition)

            when {
                expected.isEmpty() -> reportInitialLoad(consumer)
                reached || recovered || retry.getAndSet(false) -> checkCompletion()
            }
        } catch (ex: RuntimeException) {
            failedOffsets.add(group to partition)

            log.warn("Cannot save META offset for {} / {}", group, partition, ex)
        }
    }

    /**
     * Проверяет завершение первоначальной загрузки по всем ожидаемым
     * партициям META, включая партиции других экземпляров приложения.
     *
     * @return true, если достигнуты первоначальные границы всех партиций
     */
    fun isInitialLoadComplete(): Boolean {
        val partitions = expected

        return partitions.isNotEmpty() && storage.isInitialLoadComplete(partitions)
    }

    /**
     * Передаёт проверку завершения загрузки в выделенный поток.
     */
    private fun checkCompletion() {
        try {
            executor.execute { notifyIfReady() }
        } catch (ex: RejectedExecutionException) {
            log.warn("META executor is shutting down", ex)
        }
    }

    /**
     * Проверяет готовность первоначальной загрузки и уведомляет AI Backend.
     *
     * После успешного уведомления повторные вызовы пропускаются
     * в рамках текущего экземпляра приложения.
     *
     * При ошибке сохраняется необходимость повторного вызова.
     */
    private fun notifyIfReady() {
        if (notified) return

        try {
            if (!isInitialLoadComplete()) return

            backend.completeInitialLoad()

            notified = true
            retry.set(false)

            log.info("META initial load completed successfully")
        } catch (ex: RuntimeException) {
            retry.set(true)

            log.warn("META completion check failed: {}", ex.javaClass.simpleName)
        }
    }

    /**
     * Обеспечивает синхронную обработку события в потоке Kafka Consumer.
     */
    override fun supportsAsyncExecution(): Boolean = false

    /**
     * Повторяет незавершённые операции при отсутствии новых сообщений Kafka.
     *
     * Восстанавливает метаданные партиций, повторяет сохранение
     * подтверждённых offsets и уведомление AI Backend после ошибок.
     *
     * @param event событие простоя Kafka-контейнера
     */
    override fun onApplicationEvent(event: ListenerContainerIdleEvent) {
        if (failedOffsets.isEmpty() && expected.isNotEmpty() && !retry.get()) return

        val consumer = event.consumer ?: return
        val group = consumer.groupMetadata().groupId()

        if (BINDINGS.none { environment.getProperty("spring.cloud.stream.bindings.$it.group") == group }) {
            return
        }

        if (expected.isEmpty()) {
            reportInitialLoad(consumer)
        } else if (retry.getAndSet(false)) {
            checkCompletion()
        }

        consumer.assignment()
            .filter { (group to it) in failedOffsets }
            .forEach { afterAck(consumer, group, it) }
    }

    /**
     * Завершает работу выделенного потока при остановке приложения.
     */
    override fun destroy() {
        executor.shutdown()

        try {
            if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
                executor.shutdownNow()
            }
        } catch (ex: InterruptedException) {
            executor.shutdownNow()
            Thread.currentThread().interrupt()
        }
    }

    companion object {

        /** Привязки Kafka Consumer, участвующие в первоначальной загрузке META. */
        val BINDINGS = setOf(
            "edasControlObjectConsumer-in-0",
            "metaNsiItemConsumer-in-0",
            "metaAiAgentConsumer-in-0"
        )
    }
}

1.3. MetaKafkaConsumerConfiguration.kt
Заменить существующий класс.
package ru.sber.prm.sdex.client.meta.config

import org.apache.kafka.common.TopicPartition
import org.springframework.cloud.stream.binder.kafka.KafkaBindingRebalanceListener
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import org.springframework.kafka.listener.CommonContainerStoppingErrorHandler
import org.springframework.kafka.listener.CommonErrorHandler
import org.springframework.messaging.Message
import ru.sber.prm.sdex.client.meta.feign.PrmAiBackendFeignClient
import ru.sber.prm.sdex.kafka.meta.MetaKafkaMessageProcessor
import ru.sber.prm.sdex.kafka.meta.MetaMessageSource
import ru.sber.prm.sdex.kafka.meta.MetaPartitionProgress
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import java.util.function.Consumer

/**
 * Конфигурация потребителей Kafka для интеграции с META.
 *
 * Регистрирует обработчики сообщений AI, ЕДАС и НСИ,
 * обработчик назначения партиций и обработчик непредвиденных ошибок.
 */
@Configuration
class MetaKafkaConsumerConfiguration(
    private val metaKafkaMessageProcessor: MetaKafkaMessageProcessor,
    private val prmAiBackendFeignClient: PrmAiBackendFeignClient,
    private val progress: MetaPartitionProgress,
    private val metaIntegrationStorageService: MetaIntegrationStorageService
) {

    /**
     * Регистрирует потребителя сообщений об объектах управления ЕДАС.
     */
    @Bean
    fun edasControlObjectConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                MetaMessageSource.EDAS,
                prmAiBackendFeignClient::receiveEdasControlObject
            )
        }

    /**
     * Регистрирует потребителя сообщений нормативно-справочной информации META.
     */
    @Bean
    fun metaNsiItemConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                MetaMessageSource.NSI,
                prmAiBackendFeignClient::receiveMetaNsiItem
            )
        }

    /**
     * Регистрирует потребителя сообщений об AI-агентах META.
     */
    @Bean
    fun metaAiAgentConsumer(): Consumer<Message<*>> =
        Consumer { message ->
            metaKafkaMessageProcessor.process(
                message,
                MetaMessageSource.AI,
                prmAiBackendFeignClient::receiveMetaAiAgent
            )
        }

    /**
     * Регистрирует обработчик назначения партиций Kafka
     * для контроля первоначальной загрузки данных META.
     */
    @Bean
    fun metaKafkaRebalanceListener(): KafkaBindingRebalanceListener =
        object : KafkaBindingRebalanceListener {

            /**
             * Фиксирует первоначальные границы партиций и подтверждённые offsets.
             * Инициирует проверку завершения первоначальной загрузки.
             */
            override fun onPartitionsAssigned(
                bindingName: String,
                consumer: org.apache.kafka.clients.consumer.Consumer<*, *>,
                partitions: Collection<TopicPartition>,
                initial: Boolean
            ) {
                if (bindingName !in MetaPartitionProgress.BINDINGS) return

                if (partitions.isEmpty()) {
                    progress.reportInitialLoad(consumer)
                    return
                }

                val consumerName = consumer.groupMetadata().groupId()
                val beginningOffsets = consumer.beginningOffsets(partitions)
                val endOffsets = consumer.endOffsets(partitions)
                val committedOffsets = consumer.committed(partitions.toSet())

                partitions.forEach { partition ->
                    metaIntegrationStorageService.initializePartition(
                        consumerName = consumerName,
                        topic = partition.topic(),
                        partition = partition.partition(),
                        initialStartOffset = beginningOffsets.getValue(partition),
                        initialEndOffset = endOffsets.getValue(partition),
                        committedOffset = committedOffsets[partition]?.offset()
                    )
                }

                progress.reportInitialLoad(consumer)
            }
        }

    /**
     * Останавливает Kafka-контейнер при непредвиденной ошибке,
     * не обработанной процессором сообщений.
     */
    @Bean
    fun metaKafkaUnexpectedErrorHandler(): CommonErrorHandler =
        CommonContainerStoppingErrorHandler()
}

package ru.sber.prm.sdex.controller.meta

import io.swagger.v3.oas.annotations.tags.Tag
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController
import ru.sber.prm.auth.aspect.IntrospectApiKey
import ru.sber.prm.sdex.kafka.meta.MetaPartitionProgress

/**
 * Внутренний REST-контроллер получения информации
 * о состоянии первоначальной загрузки данных META.
 */
@RestController
@RequestMapping("/internal/v1/meta")
@Tag(description = "Запросы к META", name = "Requests to META")
@ConditionalOnProperty(
    prefix = "prm-auth",
    name = ["introspect-integration-enabled"],
    havingValue = "true"
)
open class InternalMetaInitialLoadController @Autowired constructor(
    private val metaPartitionProgress: MetaPartitionProgress
) {

    /**
     * Возвращает признак завершения первоначальной загрузки
     * данных META по всем партициям топиков AI, ЕДАС и НСИ.
     *
     * @return true, если первоначальная загрузка завершена
     */
    @GetMapping("/initial-load/completed")
    @PlatformAudit(
        dataType = META,
        actionType = GET_META_INITIAL_LOAD_STATUS,
        value = "Получение статуса первоначальной загрузки данных META",
        unauthorized = true
    )
    @IntrospectApiKey
    open fun isInitialLoadComplete(): Boolean {
        return metaPartitionProgress.isInitialLoadComplete()
    }
}

1.5. application.yml
Дополнить существующие настройки каждого консьюмера параметром idle-event-interval. Остальные параметры сохранить.
spring:
  cloud:
    stream:
      kafka:
        bindings:
          edasControlObjectConsumer-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
              idle-event-interval: 30000

          metaNsiItemConsumer-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
              idle-event-interval: 30000

          metaAiAgentConsumer-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
              idle-event-interval: 30000

Добавить при отсутствии.
prm-auth:
  introspect-integration-enabled: true

1.6. Оставить без изменений
- MetaIntegrationStorageService
- MetaKafkaMessageProcessor
- MetaIntegrationPartitionStateEntity
- MetaIntegrationPartitionStateRepository
- MetaIntegrationPartitionStateId
- PrmAiBackendFeignClientConfiguration
- MetaIntegrationErrorRepository
- MetaIntegrationErrorEntity
- Liquibase.
Часть 2. prm-ai-backend
Класс	Действие
InternalMetaInitialLoadFeignClient	Создать
MetaLocalSyncStatusResolver	Создать
InitiativeMetaAiObjectRepository	Дополнить
MetaInitialLoadCompletionService	Создать
InternalMetaIntegrationController	Заменить
CiSolutionsUpdater	Заменить
MetaAiObjectRelationService	Заменить
application.yml	Дополнить
2.1. InternalMetaInitialLoadFeignClient.kt
Создать новый класс. Импорт AiFeignConfig использовать тот же, что в существующем InternalJiraFeignClient.
package ru.sber.prm.client.meta

import org.springframework.cloud.openfeign.FeignClient
import org.springframework.web.bind.annotation.GetMapping
import ru.sber.prm.config.AiFeignConfig

/**
 * Клиент взаимодействия с prm-integr для получения
 * состояния первоначальной загрузки данных META.
 */
@FeignClient(
    name = "internal-meta-initial-load",
    url = "\${rest.integr.base-url}",
    configuration = [AiFeignConfig::class]
)
interface InternalMetaInitialLoadFeignClient {

    /**
     * Получает признак завершения первоначальной загрузки
     * по всем партициям трёх топиков META.
     *
     * @return true, если первоначальная загрузка завершена
     */
    @GetMapping("/internal/v1/meta/initial-load/completed")
    fun isInitialLoadComplete(): Boolean
}

2.2. MetaLocalSyncStatusResolver.kt
Создать новый класс.
package ru.sber.prm.service.meta

import org.slf4j.LoggerFactory
import org.springframework.stereotype.Service
import ru.sber.prm.client.meta.InternalMetaInitialLoadFeignClient
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus

/**
 * Определяет статус синхронизации локальных AI-объектов
 * в зависимости от завершения первоначальной загрузки META.
 *
 * Сохраняет подтверждённое завершение загрузки в памяти
 * текущего экземпляра приложения.
 */
@Service
class MetaLocalSyncStatusResolver(
    private val integr: InternalMetaInitialLoadFeignClient
) {

    private val log = LoggerFactory.getLogger(javaClass)

    @Volatile
    private var completed = false

    /**
     * Фиксирует подтверждённое завершение первоначальной загрузки META.
     */
    fun confirmCompletion() {
        completed = true
    }

    /**
     * Определяет статус локальной записи без привязанного агента META.
     *
     * До завершения первоначальной загрузки устанавливает PENDING_SYNC.
     * После подтверждения завершения устанавливает NOT_FOUND_IN_META.
     *
     * При недоступности prm-integr и отсутствии ранее полученного
     * подтверждения сохраняет статус ожидания синхронизации.
     *
     * @return актуальный статус синхронизации локальной записи
     */
    fun resolve(): InitiativeMetaAiObjectSyncStatus {
        if (!completed) {
            try {
                if (integr.isInitialLoadComplete()) {
                    confirmCompletion()
                }
            } catch (ex: RuntimeException) {
                log.warn(
                    "META initial load status unknown, keeping pending. type={}",
                    ex.javaClass.simpleName
                )
            }
        }

        return if (completed) {
            InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        } else {
            InitiativeMetaAiObjectSyncStatus.PENDING_SYNC
        }
    }
}

2.3. InitiativeMetaAiObjectRepository.kt
Дополнить существующий репозиторий. Остальные методы сохранить.

Добавить импорты при отсутствии.
import org.springframework.data.jpa.repository.Query
import org.springframework.data.repository.query.Param
import java.time.LocalDateTime

Внутрь интерфейса InitiativeMetaAiObjectRepository добавить следующий код.
/**
 * Результат обновления статусов локальных AI-объектов инициативы
 * после завершения первоначальной загрузки META.
 */
interface InitialLoadChange {

    /** Идентификатор инициативы. */
    val initiativeId: Long

    /** Количество фактически изменённых записей. */
    val changedCount: Int
}

/**
 * Переводит активные локальные записи без привязанного агента META
 * из статуса PENDING_SYNC в NOT_FOUND_IN_META.
 *
 * Обрабатывает записи, созданные вручную или посредством файлового импорта.
 * Возвращает количество фактически изменённых записей по каждой инициативе
 * для формирования истории синхронизации.
 *
 * @param updatedAt время изменения записей
 * @return количество изменённых записей в разрезе инициатив
 */
@Query(
    value = """
        WITH changed AS (
            UPDATE initiative_meta_ai_object
            SET sync_status = 'NOT_FOUND_IN_META',
                updated_at = :updatedAt,
                updated_by = NULL
            WHERE is_active = TRUE
              AND source IN ('MANUAL', 'FILE_IMPORT')
              AND meta_agent_guid IS NULL
              AND sync_status = 'PENDING_SYNC'
            RETURNING initiative_id
        )
        SELECT initiative_id AS "initiativeId",
               CAST(COUNT(*) AS integer) AS "changedCount"
        FROM changed
        GROUP BY initiative_id
        ORDER BY initiative_id
    """,
    nativeQuery = true
)
fun completePendingSync(
    @Param("updatedAt") updatedAt: LocalDateTime
): List<InitialLoadChange>

2.4. MetaInitialLoadCompletionService.kt
Создать новый класс.
package ru.sber.prm.service.meta

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Isolation
import org.springframework.transaction.annotation.Transactional
import org.springframework.transaction.support.TransactionSynchronization
import org.springframework.transaction.support.TransactionSynchronizationManager
import ru.sber.prm.entity.InitiativeAiObjectHistoryEntity
import ru.sber.prm.entity.enums.InitiativeAiObjectEventType
import ru.sber.prm.repository.AIAgentRepository
import ru.sber.prm.repository.InitiativeAiObjectHistoryRepository
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import java.time.LocalDateTime

/**
 * Обрабатывает завершение первоначальной загрузки данных META.
 *
 * Обновляет статусы оставшихся локальных записей без привязанного
 * AI-агента и формирует историю фактических изменений.
 */
@Service
class MetaInitialLoadCompletionService(
    private val lockService: MetaSnapshotLockService,
    private val localSyncStatusResolver: MetaLocalSyncStatusResolver,
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val aiAgentRepository: AIAgentRepository,
    private val historyRepository: InitiativeAiObjectHistoryRepository
) {

    /**
     * Переводит ожидающие локальные записи в статус NOT_FOUND_IN_META.
     *
     * Создаёт одно событие META_SYNC на каждую изменённую инициативу
     * с указанием количества фактически изменённых записей.
     *
     * Подтверждает завершение первоначальной загрузки после успешного
     * завершения транзакции.
     *
     * Повторный вызов при отсутствии ожидающих записей
     * не создаёт дополнительных событий истории.
     */
    @Transactional(
        isolation = Isolation.READ_COMMITTED,
        rollbackFor = [Exception::class]
    )
    fun completeInitialLoad() {
        lockService.lockSynchronization()

        val now = LocalDateTime.now()

        val changes = initiativeMetaAiObjectRepository.completePendingSync(now)

        if (changes.isNotEmpty()) {
            val events = changes.map { change ->
                InitiativeAiObjectHistoryEntity(
                    initiative = aiAgentRepository.getReferenceById(change.initiativeId),
                    eventType = InitiativeAiObjectEventType.META_SYNC,
                    changedObjectsCount = change.changedCount,
                    createdAt = now
                )
            }

            historyRepository.saveAll(events)
        }

        TransactionSynchronizationManager.registerSynchronization(
            object : TransactionSynchronization {

                /**
                 * Подтверждает завершение загрузки после фиксации
                 * изменений статусов и истории в БД.
                 */
                override fun afterCommit() {
                    localSyncStatusResolver.confirmCompletion()
                }
            }
        )
    }
}

2.5. InternalMetaIntegrationController.kt
Заменить существующий класс.
package ru.sber.prm.controller.meta

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController
import ru.sber.prm.auth.aspect.IntrospectApiKey
import ru.sber.prm.service.meta.MetaAiAgentService
import ru.sber.prm.service.meta.MetaControlObjectService
import ru.sber.prm.service.meta.MetaInitialLoadCompletionService
import ru.sber.prm.service.meta.MetaNsiService
import tools.jackson.databind.node.ObjectNode

/**
 * Внутренний REST-контроллер интеграции с META.
 *
 * Принимает сведения об объектах управления ЕДАС, элементах НСИ,
 * AI-агентах и завершении первоначальной загрузки данных.
 */
@RestController
@RequestMapping("/internal/v1/meta")
@ConditionalOnProperty(
    prefix = "prm-auth",
    name = ["introspect-integration-enabled"],
    havingValue = "true"
)
class InternalMetaIntegrationController(
    private val metaControlObjectService: MetaControlObjectService,
    private val metaNsiService: MetaNsiService,
    private val metaAiAgentService: MetaAiAgentService,
    private val initialLoadCompletionService: MetaInitialLoadCompletionService
) {

    /**
     * Синхронизирует сведения об объекте управления ЕДАС.
     *
     * @param request содержимое сообщения Kafka
     */
    @IntrospectApiKey
    @PostMapping("/edas/control-objects")
    fun synchronizeControlObject(
        @RequestBody request: ObjectNode
    ) {
        metaControlObjectService.synchronize(request)
    }

    /**
     * Синхронизирует элемент нормативно-справочной информации META.
     *
     * @param request содержимое сообщения Kafka
     */
    @IntrospectApiKey
    @PostMapping("/nsi/items")
    fun synchronizeNsiItem(
        @RequestBody request: ObjectNode
    ) {
        metaNsiService.synchronize(request)
    }

    /**
     * Синхронизирует сведения об AI-агенте META
     * и его связях с инициативами.
     *
     * @param request содержимое сообщения Kafka
     */
    @IntrospectApiKey
    @PostMapping("/ai-agents")
    fun synchronizeAiAgent(
        @RequestBody request: ObjectNode
    ) {
        metaAiAgentService.synchronize(request)
    }

    /**
     * Обрабатывает уведомление от prm-integr о завершении
     * первоначальной загрузки данных META по всем трём топикам.
     */
    @IntrospectApiKey
    @PostMapping("/initial-load/complete")
    fun completeInitialLoad() {
        initialLoadCompletionService.completeInitialLoad()
    }
}

2.6. CiSolutionsUpdater.kt
Заменить существующий класс.
package ru.sber.prm.service.aiagent

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.exception.AiBadRequestException
import ru.sber.prm.messageprovider.MessageProvider
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.service.meta.MetaAiObjectSynchronizationService
import ru.sber.prm.service.meta.MetaLocalSyncStatusResolver
import ru.sber.prm.service.metaaiobjects.MetaAiObjectsHistoryService
import ru.sber.prm.service.metaaiobjects.history.MetaAiObjectVisibleStateService
import ru.sber.prm.utils.Metadata.ErrorMessages.IncorrectInputValue
import java.time.LocalDateTime

/**
 * Управляет редактируемым набором КЭ инициативы.
 *
 * Выполняет валидацию входных данных, создание, восстановление
 * и деактивацию локальных записей с сохранением защищённых КЭ,
 * полученных в результате синхронизации с META.
 */
@Service
class CiSolutionsUpdater(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaAiObjectSynchronizationService: MetaAiObjectSynchronizationService,
    private val metaAiObjectsHistoryService: MetaAiObjectsHistoryService,
    private val visibleStateService: MetaAiObjectVisibleStateService,
    private val messageProvider: MessageProvider,
    private val localSyncStatusResolver: MetaLocalSyncStatusResolver
) {

    /**
     * Заменяет редактируемый набор КЭ инициативы.
     *
     * Сравнивает значения без учёта порядка и повторов.
     * Сохраняет КЭ, защищённые от удаления данными META.
     *
     * Вызывается после проверки прав пользователя, блокировки
     * синхронизации META и строки инициативы.
     *
     * @param agent редактируемая инициатива
     * @param rawValue значение поля ciSolutions из PATCH-запроса
     * @param userId идентификатор пользователя
     * @return true, если редактируемый набор КЭ изменился
     * @throws AiBadRequestException при некорректном формате входных данных
     */
    @Transactional(propagation = Propagation.MANDATORY)
    fun updateCiSolutions(agent: AIAgentEntity, rawValue: Any?, userId: Long): Boolean {
        if (rawValue == null) return false

        val requested = parseCiSolutions(rawValue)
        val active = initiativeMetaAiObjectRepository.findActiveByInitiativeId(agent.id)

        val linked = active.filter { it.metaAgentGuid != null }

        val protectedCis = visibleStateService.resolveRelations(linked)
            .mapNotNull { it.ci }
            .toSet()

        val editable = active.filter {
            it.metaAgentGuid == null &&
                    it.source != InitiativeMetaAiObjectSource.META_SYNC &&
                    !it.ciSolution.isNullOrBlank() &&
                    it.ciSolution !in protectedCis
        }

        val current = editable.mapNotNull { it.ciSolution }.toSet()
        val desired = requested - protectedCis

        if (current == desired) return false

        val added = desired - current
        val removed = editable.filter { it.ciSolution !in desired }
        val editor = userId.toString()

        if (added.isNotEmpty()) {
            val rows = initiativeMetaAiObjectRepository.findAllWithCiSolutionByInitiativeId(agent.id)

            restoreOrCreate(agent, rows, added, editor)
        }

        removed.forEach {
            it.isActive = false
            it.updatedBy = editor
            it.updatedAt = LocalDateTime.now()
        }

        initiativeMetaAiObjectRepository.flush()

        synchronizeAfterPatch(agent.id)

        return true
    }

    /**
     * Валидирует и нормализует переданный набор КЭ.
     *
     * Удаляет пробелы по краям строк и исключает повторяющиеся значения.
     * Допускает пустой массив для очистки редактируемого набора.
     *
     * @param rawValue входное значение поля ciSolutions
     * @return уникальный набор непустых строк
     * @throws AiBadRequestException при некорректном типе или пустом значении
     */
    private fun parseCiSolutions(rawValue: Any): Set<String> {
        val values = rawValue as? List<*> ?: invalidValue()

        return values.mapTo(linkedSetOf()) { value ->
            (value as? String)?.trim()?.takeIf { it.isNotEmpty() } ?: invalidValue()
        }
    }

    /**
     * Восстанавливает ранее деактивированные локальные записи
     * или создаёт новые для добавленных КЭ.
     *
     * Определяет первоначальный статус записей с учётом завершения
     * первоначальной загрузки данных META.
     *
     * @param agent редактируемая инициатива
     * @param rows существующие записи инициативы, включая неактивные
     * @param added добавляемые КЭ
     * @param userId идентификатор пользователя
     */
    private fun restoreOrCreate(
        agent: AIAgentEntity,
        rows: List<InitiativeMetaAiObjectEntity>,
        added: Set<String>,
        userId: String
    ) {
        val localStatus = localSyncStatusResolver.resolve()

        val inactiveByCi = rows.asSequence()
            .filter {
                !it.isActive &&
                        it.metaAgentGuid == null &&
                        it.source != InitiativeMetaAiObjectSource.META_SYNC
            }
            .filter { it.ciSolution in added }
            .groupBy { it.ciSolution }

        for (ci in added) {
            val inactive = inactiveByCi[ci]?.minByOrNull { it.id }

            if (inactive != null) {
                inactive.isActive = true
                inactive.manualCiSolution = ci
                inactive.crossgoal = null
                inactive.syncStatus = localStatus
                inactive.updatedBy = userId
                inactive.updatedAt = LocalDateTime.now()
            } else {
                initiativeMetaAiObjectRepository.save(
                    InitiativeMetaAiObjectEntity(
                        initiative = agent,
                        crossgoal = null,
                        ciSolution = ci,
                        manualCiSolution = ci,
                        source = InitiativeMetaAiObjectSource.MANUAL,
                        isActive = true,
                        syncStatus = localStatus,
                        createdBy = userId,
                        updatedBy = userId,
                        updatedAt = LocalDateTime.now()
                    )
                )
            }
        }
    }

    /**
     * Выполняет повторное сопоставление AI-объектов инициативы
     * с актуальными данными META после изменения набора КЭ.
     *
     * Формирует историю фактических автоматических изменений,
     * произошедших после применения ручного набора.
     *
     * @param initiativeId идентификатор инициативы
     */
    private fun synchronizeAfterPatch(initiativeId: Long) {
        val keys = setOfNotNull(metaAiObjectSynchronizationService.resolveEffectiveCrossgoal(initiativeId))

        val scope = metaAiObjectSynchronizationService.affectedByInitiative(initiativeId, keys)

        val before = metaAiObjectsHistoryService.captureVisibleState(scope)

        metaAiObjectSynchronizationService.synchronizeByInitiative(initiativeId, keys)

        metaAiObjectsHistoryService.writeMetaSyncEvents(before, scope)
    }

    /**
     * Формирует исключение при некорректном значении поля ciSolutions.
     *
     * @throws AiBadRequestException ошибка валидации входных данных
     */
    private fun invalidValue(): Nothing = throw AiBadRequestException(
        errorCode = IncorrectInputValue,
        message = messageProvider[IncorrectInputValue]
    )
}

2.7. MetaAiObjectRelationService.kt
Заменить существующий класс.
package ru.sber.prm.service.meta.synchronization

import org.springframework.stereotype.Service
import org.springframework.transaction.annotation.Propagation
import org.springframework.transaction.annotation.Transactional
import ru.sber.prm.entity.AIAgentEntity
import ru.sber.prm.entity.InitiativeMetaAiObjectEntity
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSource
import ru.sber.prm.entity.enums.InitiativeMetaAiObjectSyncStatus
import ru.sber.prm.entity.meta.MetaAiAgentStateEntity
import ru.sber.prm.repository.InitiativeMetaAiObjectRepository
import ru.sber.prm.repository.meta.MetaControlObjectStateRepository
import ru.sber.prm.service.meta.MetaLocalSyncStatusResolver
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.time.ZoneOffset

/**
 * Управляет связями инициатив с AI-агентами META.
 *
 * Создаёт, восстанавливает, обновляет и деактивирует связи
 * на основании актуальных данных AI-агентов и объектов управления ЕДАС.
 */
@Service
@Transactional(propagation = Propagation.MANDATORY)
class MetaAiObjectRelationService(
    private val initiativeMetaAiObjectRepository: InitiativeMetaAiObjectRepository,
    private val metaControlObjectStateRepository: MetaControlObjectStateRepository,
    private val localSyncStatusResolver: MetaLocalSyncStatusResolver
) {

    /**
     * Освобождает связь инициативы с AI-агентом META.
     *
     * Для локальной записи восстанавливает исходное значение КЭ
     * и определяет статус с учётом завершения первоначальной загрузки.
     *
     * Автоматически созданную запись переводит в неактивное состояние.
     *
     * @param relation освобождаемая связь инициативы с AI-агентом
     */
    fun releaseRelation(relation: InitiativeMetaAiObjectEntity) {
        if (relation.source == InitiativeMetaAiObjectSource.META_SYNC) {
            relation.isActive = false
            relation.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        } else {
            relation.ciSolution = requireNotNull(relation.manualCiSolution) {
                "Не указан исходный КЭ локального объекта ${relation.id}"
            }

            relation.metaAgentGuid = null
            relation.crossgoal = null
            relation.name = null
            relation.isAgent = null
            relation.gigausage = null
            relation.metaLink = null
            relation.syncStatus = localSyncStatusResolver.resolve()
        }

        relation.lastSyncAt = null
        relation.updatedBy = null
        relation.updatedAt = LocalDateTime.now()
    }

    /**
     * Создаёт автоматическую связь инициативы с AI-агентом META
     * или восстанавливает ранее деактивированную автоматическую запись.
     *
     * @param initiative инициатива для привязки AI-агента
     * @param agent актуальное состояние AI-агента META
     * @param key ключ CROSSGOAL инициативы
     */
    fun createAutomaticRelation(
        initiative: AIAgentEntity,
        agent: MetaAiAgentStateEntity,
        key: String
    ) {
        val existing = initiativeMetaAiObjectRepository.findAllByMetaAgentGuid(agent.metaAgentGuid)
            .firstOrNull {
                !it.isActive &&
                        it.initiative?.id == initiative.id &&
                        it.source == InitiativeMetaAiObjectSource.META_SYNC
            }

        val relation = existing ?: InitiativeMetaAiObjectEntity(
            initiative = initiative,
            crossgoal = key,
            ciSolution = null,
            source = InitiativeMetaAiObjectSource.META_SYNC,
            isActive = true,
            metaAgentGuid = agent.metaAgentGuid,
            syncStatus = InitiativeMetaAiObjectSyncStatus.PARTIAL,
            updatedAt = LocalDateTime.now()
        )

        updateRelation(relation, initiative, agent, key)

        if (existing == null) {
            relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)

            initiativeMetaAiObjectRepository.save(relation)
        }
    }

    /**
     * Деактивирует автоматическую запись перед объединением
     * с существующей локальной записью инициативы.
     *
     * Освобождает идентификатор AI-агента и значение КЭ.
     *
     * @param automatic автоматически созданная связь
     */
    fun deactivateMergedRelation(automatic: InitiativeMetaAiObjectEntity) {
        automatic.isActive = false
        automatic.metaAgentGuid = null
        automatic.ciSolution = null
        automatic.lastSyncAt = null
        automatic.syncStatus = InitiativeMetaAiObjectSyncStatus.NOT_FOUND_IN_META
        automatic.updatedAt = LocalDateTime.now()
    }

    /**
     * Обновляет связь инициативы на основании актуального состояния
     * AI-агента META и связанного объекта управления ЕДАС.
     *
     * При отсутствии фактических изменений сохраняет предыдущие
     * значения времени обновления и синхронизации.
     *
     * @param relation обновляемая связь
     * @param initiative связанная инициатива
     * @param agent актуальное состояние AI-агента META
     * @param key ключ CROSSGOAL инициативы
     */
    fun updateRelation(
        relation: InitiativeMetaAiObjectEntity,
        initiative: AIAgentEntity,
        agent: MetaAiAgentStateEntity,
        key: String
    ) {
        val ci = resolveCiSolution(agent)

        val status = if (ci == null) {
            InitiativeMetaAiObjectSyncStatus.PARTIAL
        } else {
            InitiativeMetaAiObjectSyncStatus.SYNCED
        }

        if (matchesProjection(relation, initiative, agent, key, ci, status)) return

        relation.initiative = initiative
        relation.crossgoal = key
        relation.metaAgentGuid = agent.metaAgentGuid
        relation.ciSolution = ci
        relation.name = agent.name
        relation.isAgent = agent.isAgent
        relation.gigausage = agent.gigausage
        relation.metaLink = null
        relation.syncStatus = status
        relation.isActive = true
        relation.updatedBy = null
        relation.updatedAt = LocalDateTime.now()
        relation.lastSyncAt = OffsetDateTime.now(ZoneOffset.UTC)
    }

    /**
     * Получает актуальное значение КЭ из объекта управления ЕДАС,
     * связанного с модулем AI-агента META.
     *
     * @param agent актуальное состояние AI-агента META
     * @return значение serviceDeskId или null при отсутствии данных
     */
    private fun resolveCiSolution(agent: MetaAiAgentStateEntity): String? {
        val guid = agent.moduleControlObjectId ?: return null

        return metaControlObjectStateRepository.findById(guid)
            .orElse(null)
            ?.serviceDeskId
            ?.takeIf { it.isNotBlank() }
    }

    /**
     * Проверяет соответствие текущей связи актуальным данным META.
     *
     * @param relation проверяемая связь
     * @param initiative связанная инициатива
     * @param agent актуальное состояние AI-агента META
     * @param key ключ CROSSGOAL инициативы
     * @param ci актуальное значение КЭ
     * @param status актуальный статус синхронизации
     * @return true, если обновление связи не требуется
     */
    private fun matchesProjection(
        relation: InitiativeMetaAiObjectEntity,
        initiative: AIAgentEntity,
        agent: MetaAiAgentStateEntity,
        key: String,
        ci: String?,
        status: InitiativeMetaAiObjectSyncStatus
    ): Boolean {
        return relation.initiative?.id == initiative.id &&
                relation.crossgoal == key &&
                relation.metaAgentGuid == agent.metaAgentGuid &&
                relation.ciSolution == ci &&
                relation.name == agent.name &&
                relation.isAgent == agent.isAgent &&
                relation.gigausage == agent.gigausage &&
                relation.metaLink == null &&
                relation.syncStatus == status &&
                relation.isActive
    }
}

2.8. application.yml
Дополнить существующие настройки Feign-клиентов.
spring:
  cloud:
    openfeign:
      client:
        config:
          internal-meta-initial-load:
            connectTimeout: 1000
            readTimeout: 2000

Проверить наличие существующих настроек.
rest:
  integr:
    base-url: ${INTEGR_URL}

prm-auth:
  introspect-integration-enabled: true



```
