```java

package ru.sber.prm.integration.meta

import feign.FeignException
import io.mockk.clearMocks
import io.mockk.every
import io.mockk.mockk
import io.mockk.verify
import org.junit.jupiter.api.AfterEach
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertFalse
import org.junit.jupiter.api.Assertions.assertTrue
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.parallel.Execution
import org.junit.jupiter.api.parallel.ExecutionMode
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken
import org.springframework.security.core.authority.SimpleGrantedAuthority
import org.springframework.security.core.context.SecurityContextHolder
import org.springframework.test.context.ActiveProfiles
import org.springframework.test.context.bean.override.convention.TestBean
import org.springframework.test.web.servlet.MockMvc
import org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get
import org.springframework.test.web.servlet.setup.MockMvcBuilders
import org.springframework.web.context.WebApplicationContext
import ru.sber.prm.client.feign.InternalMetaFeignClient
import ru.sber.prm.dto.meta.MetaConsumerStatisticsResponse
import ru.sber.prm.dto.meta.MetaInitialLoadStatus
import ru.sber.prm.dto.meta.MetaIntegrationErrorPage
import ru.sber.prm.dto.meta.MetaIntegrationErrorResponse
import ru.sber.prm.dto.meta.MetaIntegrationStatisticsResponse
import ru.sber.prm.dto.meta.MetaPartitionStatisticsResponse
import ru.sber.prm.integration.AbstractJUnitIntegrationTest
import tools.jackson.databind.JsonNode
import java.time.OffsetDateTime

/**
 * Проверяет административный REST API интеграции с META.
 *
 * Использует реальные контроллеры, сервисы, обработчики
 * исключений и механизм авторизации методов.
 *
 * Ответы prm-integr формируются тестовым Feign-клиентом.
 */
@Execution(ExecutionMode.SAME_THREAD)
@ActiveProfiles("integration-test")
class MetaIntegrationAdminIntegrationTest : AbstractJUnitIntegrationTest() {

    @Autowired
    private lateinit var context: WebApplicationContext

    @TestBean(methodName = "createInternalMetaFeignClient")
    private lateinit var internalMetaFeignClient: InternalMetaFeignClient

    private lateinit var adminMockMvc: MockMvc

    /**
     * Подготавливает HTTP-клиент и пользователя
     * с разрешённой ролью.
     */
    @BeforeEach
    fun prepareAdminApi() {
        clearMocks(internalMetaFeignClient)

        every {
            internalMetaFeignClient.isInitialLoadComplete()
        } returns false

        adminMockMvc = MockMvcBuilders
            .webAppContextSetup(context)
            .build()

        authenticate(TRANSFORMATION_OFFICE)
    }

    /**
     * Очищает контекст авторизации после сценария.
     */
    @AfterEach
    fun clearAuthentication() {
        SecurityContextHolder.clearContext()
    }

    /**
     * Проверяет параметры пагинации по умолчанию
     * и полный контракт краткого описания ошибки.
     */
    @Test
    fun `get errors returns documented response`() {
        val item = MetaIntegrationErrorResponse(
            id = 15L,
            consumerName = "MetaNsiConsumer",
            topic = "repl-mdm-directories-v1",
            partition = 2,
            offset = 345L,
            retryCount = 3,
            errorCode = "INVALID_MESSAGE",
            errorDescription = "Не заполнено обязательное поле ck_id",
            createdAt = OffsetDateTime.parse("2026-12-08T09:45:00Z")
        )

        every {
            internalMetaFeignClient.getErrors(0, 20)
        } returns MetaIntegrationErrorPage(
            items = listOf(item),
            page = 0,
            size = 20,
            totalItems = 1L,
            totalPages = 1
        )

        val response = request("/errors")

        val expected = mapper.readTree(
            """
            {
              "items": [
                {
                  "id": 15,
                  "consumerName": "MetaNsiConsumer",
                  "topic": "repl-mdm-directories-v1",
                  "partition": 2,
                  "offset": 345,
                  "retryCount": 3,
                  "errorCode": "INVALID_MESSAGE",
                  "errorDescription": "Не заполнено обязательное поле ck_id",
                  "createdAt": "2026-12-08T09:45:00Z"
                }
              ],
              "page": 0,
              "size": 20,
              "totalItems": 1,
              "totalPages": 1
            }
            """.trimIndent()
        )

        assertEquals(expected, response)

        val error = response.path("items").get(0)

        assertFalse(error.has("payload"))
        assertFalse(error.has("stackTrace"))
        assertFalse(error.has("rawBase64"))

        verify(exactly = 1) {
            internalMetaFeignClient.getErrors(0, 20)
        }
    }

    /**
     * Проверяет передачу пользовательских параметров пагинации.
     */
    @Test
    fun `get errors supports custom pagination`() {
        every {
            internalMetaFeignClient.getErrors(2, 100)
        } returns MetaIntegrationErrorPage(
            items = emptyList(),
            page = 2,
            size = 100,
            totalItems = 150L,
            totalPages = 2
        )

        val response = request("/errors?page=2&size=100")

        assertEquals(2, response.path("page").asInt())
        assertEquals(100, response.path("size").asInt())
        assertEquals(150L, response.path("totalItems").asLong())
        assertEquals(2, response.path("totalPages").asInt())

        assertTrue(response.path("items").isArray)
        assertEquals(0, response.path("items").size())

        verify(exactly = 1) {
            internalMetaFeignClient.getErrors(2, 100)
        }
    }

    /**
     * Проверяет пустой журнал ошибок.
     */
    @Test
    fun `empty error journal returns empty items`() {
        every {
            internalMetaFeignClient.getErrors(0, 20)
        } returns MetaIntegrationErrorPage(
            items = emptyList(),
            page = 0,
            size = 20,
            totalItems = 0L,
            totalPages = 0
        )

        val response = request("/errors")

        assertTrue(response.path("items").isArray)
        assertEquals(0, response.path("items").size())
        assertEquals(0L, response.path("totalItems").asLong())
        assertEquals(0, response.path("totalPages").asInt())
    }

    /**
     * Некорректные параметры пагинации отклоняются
     * до обращения в prm-integr.
     */
    @Test
    fun `invalid pagination returns bad request`() {
        val parameters = listOf(
            "page=-1",
            "size=0",
            "size=-1",
            "size=101",
            "page=2147483647&size=2"
        )

        parameters.forEach {
            request("/errors?$it", 400)
        }

        verify(exactly = 0) {
            internalMetaFeignClient.getErrors(any(), any())
        }
    }

    /**
     * Детализация возвращает непосредственно разрешённый
     * JSON сообщения без дополнительной обёртки.
     */
    @Test
    fun `get error detail returns original allowed payload`() {
        val payload = mapper.readTree(
            """
            {
              "directory": "ai_agent_status",
              "ck_id": "550e8400-e29b-41d4-a716-446655440002",
              "cv_name": "Проектирование",
              "cl_active": true
            }
            """.trimIndent()
        )

        every {
            internalMetaFeignClient.getErrorPayload(15L)
        } returns payload

        val response = request("/errors/15")

        assertEquals(payload, response)

        assertFalse(response.has("payload"))
        assertFalse(response.has("stackTrace"))
        assertFalse(response.has("rawBase64"))

        verify(exactly = 1) {
            internalMetaFeignClient.getErrorPayload(15L)
        }
    }

    /**
     * Отсутствующий диагностический JSON
     * возвращается как JSON null.
     */
    @Test
    fun `error without payload returns JSON null`() {
        every {
            internalMetaFeignClient.getErrorPayload(15L)
        } returns null

        val response = request("/errors/15")

        assertTrue(response.isNull)
    }

    /**
     * Несуществующая запись журнала возвращает HTTP 404.
     */
    @Test
    fun `unknown integration error returns not found`() {
        every {
            internalMetaFeignClient.getErrorPayload(999L)
        } throws feignFailure(404)

        val response = request("/errors/999", 404)

        assertEquals(
            "META_INTEGRATION_ERROR_NOT_FOUND",
            response.path("errorCode").asString()
        )

        assertFalse(response.has("stackTrace"))
    }

    /**
     * Проверяет контракт статистики незавершённой загрузки.
     */
    @Test
    fun `statistics returns initial load progress`() {
        val partition = MetaPartitionStatisticsResponse(
            partition = 0,
            initialEndOffset = 1000L,
            committedOffset = 850L,
            completed = false
        )

        val consumer = MetaConsumerStatisticsResponse(
            consumerName = "MetaNsiConsumer",
            topic = "repl-mdm-directories-v1",
            errorCount = 2L,
            partitions = listOf(partition)
        )

        every {
            internalMetaFeignClient.getStatistics()
        } returns MetaIntegrationStatisticsResponse(
            status = MetaInitialLoadStatus.IN_PROGRESS,
            startedAt = OffsetDateTime.parse("2026-12-08T09:00:00Z"),
            completedAt = null,
            consumers = listOf(consumer)
        )

        val response = request("/statistics")

        val expected = mapper.readTree(
            """
            {
              "status": "IN_PROGRESS",
              "startedAt": "2026-12-08T09:00:00Z",
              "completedAt": null,
              "consumers": [
                {
                  "consumerName": "MetaNsiConsumer",
                  "topic": "repl-mdm-directories-v1",
                  "errorCount": 2,
                  "partitions": [
                    {
                      "partition": 0,
                      "initialEndOffset": 1000,
                      "committedOffset": 850,
                      "completed": false
                    }
                  ]
                }
              ]
            }
            """.trimIndent()
        )

        assertEquals(expected, response)

        verify(exactly = 1) {
            internalMetaFeignClient.getStatistics()
        }
    }

    /**
     * Проверяет сериализацию всех допустимых
     * статусов первоначальной загрузки.
     */
    @Test
    fun `statistics supports all initial load statuses`() {
        val start = OffsetDateTime.parse("2026-12-08T09:00:00Z")
        val end = start.plusHours(1)

        MetaInitialLoadStatus.entries.forEach { status ->
            val startedAt = if (status == MetaInitialLoadStatus.NOT_STARTED) {
                null
            } else {
                start
            }

            val completedAt = when (status) {
                MetaInitialLoadStatus.COMPLETED,
                MetaInitialLoadStatus.COMPLETED_WITH_ERRORS -> end

                else -> null
            }

            every {
                internalMetaFeignClient.getStatistics()
            } returns MetaIntegrationStatisticsResponse(
                status = status,
                startedAt = startedAt,
                completedAt = completedAt,
                consumers = emptyList()
            )

            val response = request("/statistics")

            assertEquals(status.name, response.path("status").asString())

            assertTrue(response.has("startedAt"))
            assertTrue(response.has("completedAt"))

            assertEquals(startedAt == null, response.path("startedAt").isNull)
            assertEquals(completedAt == null, response.path("completedAt").isNull)
        }
    }

    /**
     * Доступ к административным методам разрешён
     * только пользователям TRANSFORMATION_OFFICE.
     */
    @Test
    fun `other roles cannot access META administration`() {
        val restrictedRoles = listOf(
            "CMS_ADMIN",
            "PROJECT_OFFICE"
        )

        restrictedRoles.forEach { role ->
            authenticate(role)

            request("/errors", 403)
            request("/errors/15", 403)
            request("/statistics", 403)
        }

        verify(exactly = 0) {
            internalMetaFeignClient.getErrors(any(), any())
        }

        verify(exactly = 0) {
            internalMetaFeignClient.getErrorPayload(any())
        }

        verify(exactly = 0) {
            internalMetaFeignClient.getStatistics()
        }
    }

    /**
     * Ошибки межсервисного взаимодействия преобразуются
     * в стандартный ответ HTTP 500.
     */
    @Test
    fun `integr failures return internal server error`() {
        every {
            internalMetaFeignClient.getErrors(0, 20)
        } throws feignFailure(503)

        every {
            internalMetaFeignClient.getErrorPayload(15L)
        } throws feignFailure(500)

        every {
            internalMetaFeignClient.getStatistics()
        } throws feignFailure(404)

        listOf(
            "/errors",
            "/errors/15",
            "/statistics"
        ).forEach { path ->
            val response = request(path, 500)

            assertEquals(
                "META_INTEGRATION_READ_ERROR",
                response.path("errorCode").asString()
            )

            assertFalse(response.has("stackTrace"))
        }
    }

    /**
     * Устанавливает тестового пользователя с указанной ролью.
     */
    private fun authenticate(role: String) {
        SecurityContextHolder.getContext().authentication =
            UsernamePasswordAuthenticationToken(
                "test-user",
                null,
                listOf(SimpleGrantedAuthority(role))
            )
    }

    /**
     * Выполняет GET-запрос и проверяет HTTP-статус ответа.
     */
    private fun request(
        path: String,
        expectedStatus: Int = 200
    ): JsonNode {
        val response = adminMockMvc.perform(
            get(BASE_URL + path)
        ).andReturn().response

        assertEquals(
            expectedStatus,
            response.status,
            "Ошибка выполнения GET $path"
        )

        return requireNotNull(
            mapper.readTree(response.contentAsByteArray)
        )
    }

    /**
     * Формирует исключение Feign с заданным HTTP-статусом.
     */
    private fun feignFailure(code: Int): FeignException =
        mockk<FeignException> {
            every { status() } returns code
        }

    companion object {

        private const val BASE_URL = "/api/v1/admin/meta-integration"

        private const val TRANSFORMATION_OFFICE = "TRANSFORMATION_OFFICE"

        /**
         * Создаёт тестовый клиент взаимодействия с prm-integr.
         */
        @JvmStatic
        fun createInternalMetaFeignClient(): InternalMetaFeignClient =
            mockk<InternalMetaFeignClient> {
                every { isInitialLoadComplete() } returns false
            }
    }
}
```
