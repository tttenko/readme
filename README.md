```java

```
package ru.sber.prm.sdex.integration.meta

import com.fasterxml.jackson.databind.ObjectMapper
import feign.FeignException
import io.mockk.clearMocks
import io.mockk.every
import io.mockk.mockk
import io.mockk.verify
import io.mockk.verifyOrder
import jakarta.persistence.EntityManager
import org.apache.kafka.clients.consumer.Consumer
import org.apache.kafka.clients.consumer.ConsumerGroupMetadata
import org.apache.kafka.common.TopicPartition
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest
import org.springframework.dao.DataAccessResourceFailureException
import org.springframework.kafka.support.Acknowledgment
import org.springframework.kafka.support.KafkaHeaders
import org.springframework.messaging.support.MessageBuilder
import org.springframework.mock.env.MockEnvironment
import org.springframework.test.context.ActiveProfiles
import org.springframework.web.server.ResponseStatusException
import ru.sber.prm.sdex.dto.meta.MetaInitialLoadStatus
import ru.sber.prm.sdex.kafka.meta.MetaKafkaMessageProcessor
import ru.sber.prm.sdex.kafka.meta.MetaMessageSource
import ru.sber.prm.sdex.kafka.meta.MetaPartitionProgress
import ru.sber.prm.sdex.repository.MetaIntegrationErrorRepository
import ru.sber.prm.sdex.repository.MetaIntegrationPartitionStateRepository
import ru.sber.prm.sdex.service.meta.MetaIntegrationAdminService
import ru.sber.prm.sdex.service.meta.MetaIntegrationStorageService
import java.time.Duration
import java.time.OffsetDateTime
import java.util.Base64
import java.util.Optional

/**
 * Проверяет сохранение ошибок интеграции,
 * обработку Kafka-сообщений и статистику загрузки META.
 *
 * Использует реальные JPA-репозитории и PostgreSQL.
 * Kafka Consumer и уведомления AI Backend замещены MockK.
 *
 * Все изменения БД выполняются в тестовой транзакции
 * с последующим откатом.
 */
@DataJpaTest
@ActiveProfiles("integration-test")
@AutoConfigureTestDatabase(
    replace = AutoConfigureTestDatabase.Replace.NONE
)
class MetaIntegrationStorageIntegrationTest {

    @Autowired
    private lateinit var errorRepository: MetaIntegrationErrorRepository

    @Autowired
    private lateinit var partitionRepository: MetaIntegrationPartitionStateRepository

    @Autowired
    private lateinit var entityManager: EntityManager

    private val mapper = ObjectMapper()

    private val progress = mockk<MetaPartitionProgress>(
        relaxUnitFun = true
    )

    private lateinit var storage: MetaIntegrationStorageService
    private lateinit var adminService: MetaIntegrationAdminService

    private lateinit var expected: Map<Pair<String, String>, Set<Int>>

    /**
     * Настраивает три источника META и ожидаемые
     * партиции каждого тестового топика.
     */
    @BeforeEach
    fun setUp() {
        val environment = MockEnvironment()

        expected = MetaPartitionProgress.BINDINGS
            .mapIndexed { index, binding ->
                val prefix = "spring.cloud.stream.bindings.$binding"

                environment.setProperty("$prefix.group", "group$index")
                environment.setProperty("$prefix.destination", "topic$index")

                ("group$index" to "topic$index") to setOf(0)
            }
            .toMap()

        every {
            progress.expectedPartitions()
        } returns expected

        storage = MetaIntegrationStorageService(
            errorRepository,
            partitionRepository,
            mapper
        )

        adminService = MetaIntegrationAdminService(
            errorRepository,
            partitionRepository,
            progress,
            environment,
            mapper
        )

        assertEquals(0L, errorRepository.count())
        assertEquals(0L, partitionRepository.count())
    }

    /**
     * До создания состояния партиций загрузка
     * находится в статусе NOT_STARTED.
     */
    @Test
    fun `initial load is not started without partition states`() {
        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.NOT_STARTED,
            statistics.status
        )

        assertNull(statistics.startedAt)
        assertNull(statistics.completedAt)

        assertEquals(3, statistics.consumers.size)

        statistics.consumers.forEach {
            assertEquals(0L, it.errorCount)
            assertTrue(it.partitions.isEmpty())
        }

        assertFalse(storage.isInitialLoadComplete(expected))
    }

    /**
     * Первоначальная загрузка не считается завершённой,
     * пока отсутствует состояние хотя бы одного топика.
     */
    @Test
    fun `missing consumer prevents initial load completion`() {
        initializePartition(0, 100, 100)
        initializePartition(1, 200, 200)

        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.IN_PROGRESS,
            statistics.status
        )

        assertNotNull(statistics.startedAt)
        assertNull(statistics.completedAt)

        assertFalse(storage.isInitialLoadComplete(expected))
    }

    /**
     * Партиция с offset меньше первоначальной границы
     * остаётся незавершённой.
     */
    @Test
    fun `incomplete partition keeps initial load in progress`() {
        initializePartition(0, 1000, 850)
        initializePartition(1, 1000, 1000)
        initializePartition(2, 1000, 1000)

        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.IN_PROGRESS,
            statistics.status
        )

        val partition = statistics.consumers
            .single { it.consumerName == "group0" }
            .partitions.single()

        assertEquals(1000L, partition.initialEndOffset)
        assertEquals(850L, partition.committedOffset)
        assertFalse(partition.completed)

        assertNull(statistics.completedAt)
        assertFalse(storage.isInitialLoadComplete(expected))
    }

    /**
     * Изначально пустой топик не блокирует
     * завершение первоначальной загрузки.
     */
    @Test
    fun `empty partition is completed without committed offset`() {
        storage.initializePartition(
            "group0",
            "topic0",
            0,
            500L,
            500L,
            null
        )

        initializePartition(1, 100, 100)
        initializePartition(2, 100, 100)

        reload()

        val statistics = adminService.getStatistics()

        val emptyPartition = statistics.consumers
            .single { it.consumerName == "group0" }
            .partitions.single()

        assertTrue(emptyPartition.completed)
        assertNull(emptyPartition.committedOffset)

        assertEquals(
            MetaInitialLoadStatus.COMPLETED,
            statistics.status
        )

        assertTrue(storage.isInitialLoadComplete(expected))
    }

    /**
     * Проверяет завершение чтения при достижении
     * и превышении первоначальной границы offset.
     */
    @Test
    fun `all partitions reaching initial offsets complete the load`() {
        initializePartition(0, 100, 99)
        initializePartition(1, 200, 200)
        initializePartition(2, 300, 350)

        assertFalse(storage.isInitialLoadComplete(expected))

        val reached = storage.updateCommittedOffset(
            "group0",
            "topic0",
            0,
            100L
        )

        reload()

        assertTrue(reached)
        assertTrue(storage.isInitialLoadComplete(expected))

        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.COMPLETED,
            statistics.status
        )

        assertNotNull(statistics.startedAt)
        assertNotNull(statistics.completedAt)

        assertTrue(
            statistics.consumers
                .flatMap { it.partitions }
                .all { it.completed }
        )

        val states = partitionRepository.findAll()

        assertEquals(
            states.minOf { requireNotNull(it.createdAt).toInstant() },
            statistics.startedAt?.toInstant()
        )

        assertEquals(
            states.maxOf { requireNotNull(it.completedAt).toInstant() },
            statistics.completedAt?.toInstant()
        )
    }

    /**
     * Повторные ACK и ребалансировка не изменяют
     * первоначальные границы и время завершения загрузки.
     */
    @Test
    fun `later offsets and rebalance preserve initial load completion time`() {
        initializePartition(0, 100, 100)
        initializePartition(1, 100, 100)
        initializePartition(2, 100, 100)

        val before = adminService.getStatistics()

        val completedAt = requireNotNull(before.completedAt)

        val reached = storage.updateCommittedOffset(
            "group0",
            "topic0",
            0,
            150L
        )

        assertFalse(reached)

        reload()

        partitionRepository.initializePartition(
            "group0",
            "topic0",
            0,
            50L,
            500L,
            200L,
            completedAt.plusHours(1)
        )

        reload()

        val after = adminService.getStatistics()

        val partition = after.consumers
            .single { it.consumerName == "group0" }
            .partitions.single()

        assertEquals(before.startedAt, after.startedAt)
        assertEquals(completedAt, after.completedAt)

        assertEquals(100L, partition.initialEndOffset)
        assertEquals(200L, partition.committedOffset)
        assertTrue(partition.completed)

        assertEquals(
            MetaInitialLoadStatus.COMPLETED,
            after.status
        )
    }

    /**
     * Отсутствующая ожидаемая партиция препятствует
     * преждевременному завершению загрузки.
     */
    @Test
    fun `missing expected partition prevents completion`() {
        initializePartition(0, 100, 100)
        initializePartition(1, 100, 100)
        initializePartition(2, 100, 100)

        val extendedExpected = expected + (
            ("group2" to "topic2") to setOf(0, 1)
        )

        every {
            progress.expectedPartitions()
        } returns extendedExpected

        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.IN_PROGRESS,
            statistics.status
        )

        assertNull(statistics.completedAt)
        assertFalse(storage.isInitialLoadComplete(extendedExpected))
    }

    /**
     * После завершения чтения при наличии ошибок
     * возвращается COMPLETED_WITH_ERRORS.
     */
    @Test
    fun `completed load with journal errors returns completed with errors`() {
        initializePartition(0, 100, 100)
        initializePartition(1, 100, 100)
        initializePartition(2, 100, 100)

        val before = adminService.getStatistics()

        saveError(1L, "{}")
        saveError(2L, "{}")
        saveError(3L, "{}", consumerIndex = 1)

        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.COMPLETED_WITH_ERRORS,
            statistics.status
        )

        assertEquals(before.completedAt, statistics.completedAt)

        val counts = statistics.consumers.associate {
            it.consumerName to it.errorCount
        }

        assertEquals(2L, counts["group0"])
        assertEquals(1L, counts["group1"])
        assertEquals(0L, counts["group2"])

        assertTrue(storage.isInitialLoadComplete(expected))
    }

    /**
     * Наличие ошибок не завершает чтение
     * незавершённых партиций.
     */
    @Test
    fun `errors during initial load keep in progress status`() {
        initializePartition(0, 100, 50)
        initializePartition(1, 100, 100)
        initializePartition(2, 100, 100)

        saveError(1L, "{}")

        val statistics = adminService.getStatistics()

        assertEquals(
            MetaInitialLoadStatus.IN_PROGRESS,
            statistics.status
        )

        assertNull(statistics.completedAt)
    }

    /**
     * Проверяет пагинацию, сортировку по createdAt DESC
     * и дополнительную сортировку по ID при равных датах.
     */
    @Test
    fun `errors are paginated and sorted from newest to oldest`() {
        val first = saveError(11L, "{}")
        val second = saveError(12L, "{}")
        val third = saveError(13L, "{}")

        entityManager.createNativeQuery(
            """
            UPDATE meta_integration_error
            SET created_at = CASE
                WHEN id = :second
                    THEN TIMESTAMPTZ '2026-12-01 10:00:00Z'
                ELSE TIMESTAMPTZ '2026-12-02 10:00:00Z'
            END
            WHERE id IN (:first, :second, :third)
            """.trimIndent()
        )
            .setParameter("first", first)
            .setParameter("second", second)
            .setParameter("third", third)
            .executeUpdate()

        reload()

        val page = adminService.getErrors(0, 2)

        assertEquals(0, page.page)
        assertEquals(2, page.size)
        assertEquals(3L, page.totalItems)
        assertEquals(2, page.totalPages)

        assertEquals(
            listOf(third, first),
            page.items.map { it.id }
        )

        assertEquals(
            listOf(second),
            adminService.getErrors(1, 2).items.map { it.id }
        )

        assertTrue(adminService.getErrors(2, 2).items.isEmpty())
    }

    /**
     * Проверяет сохранение и получение диагностического
     * JSON из поля payload.
     */
    @Test
    fun `error detail decodes stored payload`() {
        val json = """
            {
              "directory": "ai_agent_status",
              "ck_id": "550e8400-e29b-41d4-a716-446655440002",
              "cv_name": "Проектирование"
            }
        """.trimIndent()

        val id = saveError(15L, json)

        val payload = adminService.getErrorPayload(id)

        assertEquals(mapper.readTree(json), payload)
        assertFalse(payload.has("rawBase64"))
    }

    /**
     * Запрещённые атрибуты К2 и stack trace
     * исключаются из диагностического ответа.
     */
    @Test
    fun `error detail excludes restricted fields and stack trace`() {
        val json = """
            {
              "id": "allowed",
              "block_owner": "restricted",
              "block_owner_name": "restricted",
              "execution_aef": true,
              "centralization_level": "restricted",
              "technological_status": "restricted",
              "outside_sbergile": true,
              "stackTrace": "restricted",
              "nested": [
                {
                  "name": "allowed",
                  "block_owner": "restricted",
                  "stack_trace": "restricted"
                }
              ]
            }
        """.trimIndent()

        val id = saveError(16L, json)

        val expected = mapper.readTree(
            """
            {
              "id": "allowed",
              "nested": [
                {
                  "name": "allowed"
                }
              ]
            }
            """.trimIndent()
        )

        val payload = adminService.getErrorPayload(id)

        assertEquals(expected, payload)
        assertFalse(payload.toString().contains("restricted"))
    }

    /**
     * Отсутствующий или некорректный диагностический JSON
     * не раскрывает исходное содержимое сообщения.
     */
    @Test
    fun `missing and invalid payload return JSON null`() {
        val empty = saveError(17L, null)
        val invalid = saveError(18L, "{invalid json")
        val array = saveError(19L, "[1,2,3]")

        assertTrue(adminService.getErrorPayload(empty).isNull)
        assertTrue(adminService.getErrorPayload(invalid).isNull)
        assertTrue(adminService.getErrorPayload(array).isNull)
    }

    /**
     * Несуществующая ошибка возвращает HTTP 404.
     */
    @Test
    fun `unknown error returns not found`() {
        val exception = assertThrows(ResponseStatusException::class.java) {
            adminService.getErrorPayload(-1L)
        }

        assertEquals(404, exception.statusCode.value())
    }

    /**
     * Повторная регистрация ошибки одного Kafka-сообщения
     * обновляет существующую запись.
     */
    @Test
    fun `repeated failure updates existing journal record`() {
        val firstId = saveError(20L, "{}")
        val secondId = saveError(20L, "{}")

        assertEquals(firstId, secondId)
        assertEquals(1L, errorRepository.count())

        val stored = errorRepository.findById(firstId).orElseThrow()

        assertEquals(6, stored.retryCount)
        assertEquals("PENDING", stored.status.name)
        assertNull(stored.resolvedAt)
    }

    /**
     * Успешная повторная обработка закрывает ошибку
     * без удаления записи из журнала.
     */
    @Test
    fun `successful reprocessing resolves existing error`() {
        val id = saveError(21L, "{}")

        storage.markResolved(
            "group0",
            "topic0",
            0,
            21L
        )

        reload()

        val stored = errorRepository.findById(id).orElseThrow()

        assertEquals("RESOLVED", stored.status.name)
        assertNotNull(stored.resolvedAt)

        assertEquals(1L, errorRepository.count())
        assertEquals(1L, adminService.getErrors(0, 20).totalItems)
    }

    /**
     * Проверяет полный путь сообщения от обработчика Kafka
     * до журнала ошибок и получения диагностического JSON.
     */
    @Test
    fun `Kafka failure is stored before acknowledgement and can be resolved`() {
        val ack = mockk<Acknowledgment>(relaxUnitFun = true)
        val consumer = mockk<Consumer<ByteArray, ByteArray>>()

        every {
            consumer.groupMetadata()
        } returns ConsumerGroupMetadata("group0")

        val raw = """
            {
              "name": "Разрешённое значение",
              "block_owner": "restricted",
              "execution_aef": true
            }
        """.trimIndent()

        val message = MessageBuilder
            .withPayload(raw.toByteArray())
            .setHeader(KafkaHeaders.RECEIVED_PARTITION, 0)
            .setHeader(KafkaHeaders.OFFSET, 45L)
            .setHeader(KafkaHeaders.CONSUMER, consumer)
            .setHeader(KafkaHeaders.RECEIVED_TOPIC, "topic0")
            .setHeader(KafkaHeaders.ACKNOWLEDGMENT, ack)
            .build()

        val failure = mockk<FeignException> {
            every { status() } returns 502
            every { responseBody() } returns Optional.empty()
        }

        val processor = MetaKafkaMessageProcessor(
            mapper,
            storage,
            progress,
            4,
            1L
        )

        val allowed = mapper.readTree(
            """{"name":"Разрешённое значение"}"""
        )

        var attempts = 0

        every {
            ack.acknowledge()
        } answers {
            reload()

            assertEquals(1L, errorRepository.count())

            Unit
        }

        processor.process(message, MetaMessageSource.AI) { payload ->
            attempts++

            assertEquals(allowed, payload)

            throw failure
        }

        assertEquals(4, attempts)

        verifyOrder {
            ack.acknowledge()
            progress.afterAck(
                consumer,
                "group0",
                TopicPartition("topic0", 0)
            )
        }

        val item = adminService.getErrors(0, 20).items.single()

        assertEquals(4, item.retryCount)
        assertEquals("FEIGN_502", item.errorCode)
        assertEquals(45L, item.offset)

        assertEquals(
            allowed,
            adminService.getErrorPayload(item.id)
        )

        val stored = errorRepository.findById(item.id).orElseThrow()

        val encoded = requireNotNull(stored.payload)
            .path("rawBase64")
            .asText()

        val decoded = mapper.readTree(
            Base64.getDecoder().decode(encoded)
        )

        // К2 исключены уже до записи сообщения в журнал.
        assertEquals(allowed, decoded)

        processor.process(message, MetaMessageSource.AI) { payload ->
            attempts++

            assertEquals(allowed, payload)
        }

        reload()

        assertEquals(5, attempts)
        assertEquals(1L, errorRepository.count())

        val resolved = errorRepository.findById(item.id).orElseThrow()

        assertEquals("RESOLVED", resolved.status.name)
        assertNotNull(resolved.resolvedAt)

        verify(exactly = 2) {
            ack.acknowledge()
        }
    }

    /**
     * Ошибка записи в журнал запрещает подтверждение
     * Kafka offset и обновление прогресса загрузки.
     */
    @Test
    fun `storage failure prevents Kafka acknowledgement`() {
        val ack = mockk<Acknowledgment>(relaxUnitFun = true)
        val consumer = mockk<Consumer<ByteArray, ByteArray>>()

        every {
            consumer.groupMetadata()
        } returns ConsumerGroupMetadata("group0")

        val message = MessageBuilder
            .withPayload("""{"name":"test"}""".toByteArray())
            .setHeader(KafkaHeaders.RECEIVED_PARTITION, 0)
            .setHeader(KafkaHeaders.OFFSET, 45L)
            .setHeader(KafkaHeaders.CONSUMER, consumer)
            .setHeader(KafkaHeaders.RECEIVED_TOPIC, "topic0")
            .setHeader(KafkaHeaders.ACKNOWLEDGMENT, ack)
            .build()

        val failure = mockk<FeignException> {
            every { status() } returns 502
            every { responseBody() } returns Optional.empty()
        }

        val brokenStorage = mockk<MetaIntegrationStorageService>()

        every {
            brokenStorage.saveError(
                any(), any(), any(),
                any(), any(), any(),
                any(), any(), any()
            )
        } throws DataAccessResourceFailureException("Database unavailable")

        val processor = MetaKafkaMessageProcessor(
            mapper,
            brokenStorage,
            progress,
            1,
            1L
        )

        processor.process(message, MetaMessageSource.AI) {
            throw failure
        }

        verify(exactly = 1) {
            ack.nack(any<Duration>())
        }

        verify(exactly = 0) {
            ack.acknowledge()
        }

        verify(exactly = 0) {
            progress.afterAck(any(), any(), any())
        }

        assertEquals(0L, errorRepository.count())
    }

    /**
     * Создаёт состояние тестовой партиции.
     */
    private fun initializePartition(
        consumerIndex: Int,
        initialEndOffset: Long,
        committedOffset: Long?
    ) {
        storage.initializePartition(
            "group$consumerIndex",
            "topic$consumerIndex",
            0,
            0L,
            initialEndOffset,
            committedOffset
        )

        reload()
    }

    /**
     * Регистрирует тестовую ошибку интеграции
     * и возвращает её идентификатор.
     */
    private fun saveError(
        offset: Long,
        json: String?,
        consumerIndex: Int = 0
    ): Long {
        val group = "group$consumerIndex"
        val topic = "topic$consumerIndex"

        storage.saveError(
            consumerName = group,
            topic = topic,
            partition = 0,
            offset = offset,
            recordKey = null,
            retryCount = 3,
            errorCode = "INVALID_MESSAGE",
            errorDescription = "Некорректное сообщение",
            payload = json?.toByteArray()
        )

        reload()

        val error = errorRepository
            .findByConsumerNameAndTopicAndPartitionAndMessageOffset(
                group,
                topic,
                0,
                offset
            )

        return requireNotNull(error?.id)
    }

    /**
     * Сбрасывает изменения в PostgreSQL и очищает
     * контекст персистентности перед повторным чтением.
     */
    private fun reload() {
        entityManager.flush()
        entityManager.clear()
    }
}
```

<zonky-embedded-database-spring.version>2.8.0</zonky-embedded-database-spring.version>
<zonky.embedded-postgres.version>2.1.0</zonky.embedded-postgres.version>

<dependency>
    <groupId>io.zonky.test</groupId>
    <artifactId>embedded-database-spring-test</artifactId>
    <version>${zonky-embedded-database-spring.version}</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>io.zonky.test</groupId>
    <artifactId>embedded-postgres</artifactId>
    <version>${zonky.embedded-postgres.version}</version>
    <scope>test</scope>
</dependency>

spring:
  cloud:
    kubernetes:
      enabled: false

  datasource:
    driver-class-name: org.postgresql.Driver

  jpa:
    database: postgresql
    show-sql: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true

  liquibase:
    enabled: true
    change-log: classpath:/db/changelog.xml
    contexts: dev

  sql:
    init:
      mode: never

liquibase:
  enabled: false

logging:
  level:
    liquibase: INFO
    io.zonky.test: INFO
    org.hibernate: WARN



package ru.sber.prm.sdex.integration.meta

import org.springframework.boot.autoconfigure.AutoConfigurationPackage
import org.springframework.context.annotation.Configuration
import org.springframework.context.annotation.Profile

/**
 * Конфигурация интеграционных тестов META.
 *
 * Обеспечивает обнаружение JPA-сущностей и репозиториев
 * без запуска основного контекста приложения.
 */
@Configuration(proxyBeanMethods = false)
@Profile("meta-integration-test")
@AutoConfigurationPackage(basePackages = ["ru.sber.prm.sdex"])
class MetaIntegrationTestConfig

import io.zonky.test.db.AutoConfigureEmbeddedDatabase
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest
import org.springframework.test.context.ActiveProfiles
import org.springframework.test.context.ContextConfiguration

/**
 * Базовый класс интеграционных тестов META.
 *
 * Использует изолированный экземпляр PostgreSQL.
 * Схема базы данных создаётся миграциями Liquibase.
 * Изменения данных откатываются после каждого теста.
 */
@DataJpaTest(
    properties = [
        "spring.datasource.url=jdbc:postgresql://127.0.0.1:1/meta_test",
        "spring.datasource.username=test",
        "spring.datasource.password=test"
    ],
    showSql = false
)
@ActiveProfiles("meta-integration-test")
@ContextConfiguration(classes = [MetaIntegrationTestConfig::class])
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@AutoConfigureEmbeddedDatabase(
    provider = AutoConfigureEmbeddedDatabase.DatabaseProvider.EMBEDDED,
    type = AutoConfigureEmbeddedDatabase.DatabaseType.POSTGRES,
    replace = AutoConfigureEmbeddedDatabase.Replace.ANY
)
abstract class AbstractMetaIntegrationTest



```
