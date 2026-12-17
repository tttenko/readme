```java


<mxGraphModel dx="1600" dy="1000" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1800" pageHeight="1169" math="0" shadow="0">
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>
    <mxCell id="lane1" value="META и EDAS" style="swimlane;horizontal=1;startSize=30;fillColor=#F8FAFC;" vertex="1" parent="1"><mxGeometry x="20" y="20" width="300" height="900" as="geometry"/></mxCell>
    <mxCell id="lane2" value="Kafka" style="swimlane;horizontal=1;startSize=30;fillColor=#FFF0CE;" vertex="1" parent="1"><mxGeometry x="340" y="20" width="300" height="900" as="geometry"/></mxCell>
    <mxCell id="lane3" value="prm-integr" style="swimlane;horizontal=1;startSize=30;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="660" y="20" width="360" height="900" as="geometry"/></mxCell>
    <mxCell id="lane4" value="prm-ai-backend" style="swimlane;horizontal=1;startSize=30;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="1040" y="20" width="360" height="900" as="geometry"/></mxCell>
    <mxCell id="lane5" value="PostgreSQL backend" style="swimlane;horizontal=1;startSize=30;fillColor=#EDE9FE;" vertex="1" parent="1"><mxGeometry x="1420" y="20" width="300" height="900" as="geometry"/></mxCell>
    <mxCell id="P1_source" value="Источник события" style="rounded=1;whiteSpace=wrap;fillColor=#F1F5F9;" vertex="1" parent="lane1"><mxGeometry x="40" y="80" width="220" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_broker" value="Kafka | topic + group" style="rounded=1;whiteSpace=wrap;fillColor=#FFF0CE;" vertex="1" parent="lane2"><mxGeometry x="40" y="80" width="220" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_binding" value="MetaKafkaConsumerConfiguration | Consumer&lt;Message&lt;*&gt;&gt;" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="lane3"><mxGeometry x="40" y="80" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_processor" value="MetaKafkaMessageProcessor.process | страница 02" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="lane3"><mxGeometry x="40" y="180" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_http" value="PrmAiBackendFeignClient | синхронный POST" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="lane3"><mxGeometry x="40" y="300" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_handler" value="Внутренний обработчик | страница 03" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="lane4"><mxGeometry x="40" y="80" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_snapshot" value="Снимок источника" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="lane4"><mxGeometry x="40" y="180" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_sync" value="MetaAiObjectSynchronizationService" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="lane4"><mxGeometry x="40" y="300" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P1_history" value="Видимое изменение?" style="rhombus;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="lane4"><mxGeometry x="70" y="420" width="220" height="90" as="geometry"/></mxCell>
    <mxCell id="P1_links" value="initiative_meta_ai_object" style="shape=cylinder3;whiteSpace=wrap;fillColor=#EDE9FE;" vertex="1" parent="lane5"><mxGeometry x="40" y="180" width="220" height="70" as="geometry"/></mxCell>
    <mxCell id="P1_events" value="initiative_ai_object_history" style="shape=cylinder3;whiteSpace=wrap;fillColor=#EDE9FE;" vertex="1" parent="lane5"><mxGeometry x="40" y="420" width="220" height="70" as="geometry"/></mxCell>
    <mxCell id="P1_technical" value="PostgreSQL integr | meta_integration_error и meta_integration_partition_state" style="shape=cylinder3;whiteSpace=wrap;fillColor=#EDE9FE;" vertex="1" parent="lane5"><mxGeometry x="40" y="600" width="220" height="90" as="geometry"/></mxCell>
    <mxCell id="e1" value="Публикация JSON" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_source" target="P1_broker"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e2" value="Чтение партиции" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_broker" target="P1_binding"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e3" value="Сообщение + источник + sender" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_binding" target="P1_processor"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e4" value="Очищенный объект" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_processor" target="P1_http"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e5" value="Свой маршрут для каждого источника" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_http" target="P1_handler"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e6" value="Принятая версия" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_handler" target="P1_snapshot"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e7" value="AI и EDAS после сохранения" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_handler" target="P1_sync"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e8" value="Пересчёт" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_sync" target="P1_links"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e9" value="После пересчёта" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_sync" target="P1_history"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e10" value="НСИ после сохранения без пересчёта связей" style="edgeStyle=orthogonalEdgeStyle;dashed=1;" edge="1" parent="1" source="P1_handler" target="P1_history"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e11" value="Да" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P1_history" target="P1_events"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e12" value="Ответ после завершения обработки" style="edgeStyle=orthogonalEdgeStyle;dashed=1;" edge="1" parent="1" source="P1_handler" target="P1_http"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e13" value="Ошибки и прогресс" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;fontColor=#DC2626;" edge="1" parent="1" source="P1_processor" target="P1_technical"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="e14" value="ACK при выполнении условий страницы 02" style="edgeStyle=orthogonalEdgeStyle;dashed=1;" edge="1" parent="1" source="P1_processor" target="P1_broker"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="n1" value="Три независимых потока. EDAS и AI могут прийти в любом порядке. Имена топиков и групп взяты из dev-конфигурации." style="text;align=left;verticalAlign=top;whiteSpace=wrap;" vertex="1" parent="1"><mxGeometry x="20" y="940" width="700" height="60" as="geometry"/></mxCell>
    <mxCell id="n2" value="У каждого приложения своя БД. integr делегирует бизнес-обработку через HTTP." style="text;align=left;verticalAlign=top;whiteSpace=wrap;" vertex="1" parent="1"><mxGeometry x="740" y="940" width="900" height="60" as="geometry"/></mxCell>
  </root>
</mxGraphModel>


<mxGraphModel dx="1600" dy="1000" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>
    <mxCell id="P2_start" value="Получить group, topic, partition, offset, consumer и acknowledgment" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="40" y="40" width="260" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_json" value="ByteArray содержит ровно один JSON-объект?" style="rhombus;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="340" y="30" width="220" height="90" as="geometry"/></mxCell>
    <mxCell id="P2_invalid" value="INVALID_JSON или INVALID_PAYLOAD | тело ошибки = null" style="rounded=1;whiteSpace=wrap;fillColor=#FEE2E2;" vertex="1" parent="1"><mxGeometry x="620" y="20" width="240" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_clean" value="Убрать корневые поля К2 согласно routes. Остальные поля сохранить" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="340" y="160" width="240" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_send" value="Вызвать sender через Feign | backend на странице 03" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="340" y="260" width="240" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_result" value="Результат попытки?" style="rhombus;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="340" y="360" width="220" height="90" as="geometry"/></mxCell>
    <mxCell id="P2_retry" value="Ошибка временная и остались попытки?" style="rhombus;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="620" y="360" width="220" height="90" as="geometry"/></mxCell>
    <mxCell id="P2_delay" value="Выдержать интервал" style="rounded=1;whiteSpace=wrap;fillColor=#F1F5F9;" vertex="1" parent="1"><mxGeometry x="880" y="370" width="180" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_fail" value="FEIGN_&lt;status&gt; или FEIGN_CONNECTION_ERROR | очищенный JSON" style="rounded=1;whiteSpace=wrap;fillColor=#FEE2E2;" vertex="1" parent="1"><mxGeometry x="620" y="500" width="260" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_save" value="MetaIntegrationStorageService.saveError | REQUIRES_NEW" style="rounded=1;whiteSpace=wrap;fillColor=#FEE2E2;" vertex="1" parent="1"><mxGeometry x="920" y="500" width="260" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_resolve" value="markResolved | закрыть прежнюю PENDING при наличии" style="rounded=1;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="40" y="500" width="260" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_stored" value="Локальная транзакция integr завершилась успешно?" style="rhombus;whiteSpace=wrap;fillColor=#DBEAFE;" vertex="1" parent="1"><mxGeometry x="340" y="620" width="240" height="90" as="geometry"/></mxCell>
    <mxCell id="P2_nack" value="NACK на 5 секунд | без ACK и afterAck" style="rounded=1;whiteSpace=wrap;fillColor=#FEE2E2;" vertex="1" parent="1"><mxGeometry x="620" y="640" width="220" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_ack" value="acknowledgment.acknowledge()" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="340" y="760" width="240" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_progress" value="MetaPartitionProgress.afterAck" style="rounded=1;whiteSpace=wrap;fillColor=#F1F5F9;" vertex="1" parent="1"><mxGeometry x="620" y="760" width="240" height="60" as="geometry"/></mxCell>
    <mxCell id="P2_unexpected" value="Исключение наружу | metaKafkaUnexpectedErrorHandler" style="rounded=1;whiteSpace=wrap;fillColor=#FEE2E2;" vertex="1" parent="1"><mxGeometry x="920" y="760" width="260" height="60" as="geometry"/></mxCell>
    <mxCell id="p2e1" value="Заголовки получены" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_start" target="P2_json"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e2" value="Нет, включая KafkaNull, массив и лишние токены" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_json" target="P2_invalid"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e3" value="Без вызова backend" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_invalid" target="P2_save"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e4" value="Да" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_json" target="P2_clean"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e5" value="Первая попытка" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_clean" target="P2_send"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e6" value="Ответ или исключение" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_send" target="P2_result"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e7" value="Успех, включая пропуск версии" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_result" target="P2_resolve"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e8" value="Обработанная ошибка HTTP 4xx/5xx или соединения" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_result" target="P2_retry"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e9" value="Да" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_retry" target="P2_delay"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e10" value="Следующая попытка" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_delay" target="P2_send"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e11" value="Нет, включая HTTP 400" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_retry" target="P2_fail"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e12" value="Один вызов журнала после завершения попыток" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_fail" target="P2_save"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e13" value="Проверка результата" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_resolve" target="P2_stored"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e14" value="После записи ошибки" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_save" target="P2_stored"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e15" value="DataAccessException или TransactionException" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_stored" target="P2_nack"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e16" value="Да | для зарегистрированной ошибки лог WARN" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_stored" target="P2_ack"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e17" value="Только после успешного возврата ACK" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P2_ack" target="P2_progress"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e18" value="Непредусмотренная ошибка" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_result" target="P2_unexpected"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2e19" value="Сбой ACK | без afterAck" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P2_ack" target="P2_unexpected"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p2n1" value="По ключу error_identity обновить запись или создать PENDING. retry_count накапливает число попыток. Для невалидного входа учитывается 1." style="text;align=left;whiteSpace=wrap;" vertex="1" parent="1"><mxGeometry x="40" y="860" width="1200" height="40" as="geometry"/></mxCell>
    <mxCell id="p2n2" value="В payload.rawBase64 кодируется только очищенное тело. Ключ хранится только в формате UUID. В WARN — координаты, число попыток, код и безопасная причина." style="text;align=left;whiteSpace=wrap;" vertex="1" parent="1"><mxGeometry x="40" y="900" width="1200" height="40" as="geometry"/></mxCell>
    <mxCell id="p2n3" value="Неожиданная ошибка распространяется до обработчика остановки контейнера. Её нельзя изображать как успешный ACK." style="text;align=left;whiteSpace=wrap;fontColor=#DC2626;" vertex="1" parent="1"><mxGeometry x="40" y="940" width="1200" height="40" as="geometry"/></mxCell>
    <mxCell id="p2n4" value="Сбой после commit backend и до ACK допускает повтор. Успешная запись ошибки с ACK означает техническую обработку, но не гарантирует сохранение снимка." style="text;align=left;whiteSpace=wrap;" vertex="1" parent="1"><mxGeometry x="40" y="980" width="1200" height="40" as="geometry"/></mxCell>
  </root>
</mxGraphModel>



<mxGraphModel dx="1600" dy="1000" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1654" pageHeight="1300" math="0" shadow="0">
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>
    <mxCell id="P3_entry" value="Внутренний POST → synchronize(payload)" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="40" y="40" width="260" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_branch" value="Источник?" style="rhombus;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="360" y="30" width="180" height="80" as="geometry"/></mxCell>
    <mxCell id="P3_ai" value="AI / EDAS | MetaSnapshotSanitizer → MetaPayloadMapper → обязательные поля" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="20" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_directory" value="НСИ | directory заполнен и поддерживается?" style="rhombus;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="360" y="160" width="220" height="90" as="geometry"/></mxCell>
    <mxCell id="P3_nsi" value="MetaPayloadMapper.mapNsiItem → проверить ck_id и вычислить isActive" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="175" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_lock" value="MetaSnapshotLockService | общая блокировка, затем блокировка ключа объекта" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="280" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_read" value="Прочитать прежний снимок по ключу" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="380" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_accept" value="Первое появление или допустимая новая версия?" style="rhombus;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="620" y="470" width="260" height="90" as="geometry"/></mxCell>
    <mxCell id="P3_scope" value="MetaAffectedInitiativesService | собрать ID до изменения" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="600" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_before" value="MetaAiObjectsHistoryService.captureVisibleState" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="700" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_save" value="DTO → Entity → saveAndFlush в таблицу источника" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="800" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_sync" value="Пересчёт связей по снимку для AI и EDAS" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="900" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_history" value="writeMetaSyncEvents(before, scope)" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="1000" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_skip" value="Завершить без изменения снимка, связей и истории" style="rounded=1;whiteSpace=wrap;fillColor=#F1F5F9;" vertex="1" parent="1"><mxGeometry x="980" y="485" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_commit" value="Завершить транзакцию → успешный HTTP-ответ" style="rounded=1;whiteSpace=wrap;fillColor=#DCFCE7;" vertex="1" parent="1"><mxGeometry x="600" y="1100" width="300" height="60" as="geometry"/></mxCell>
    <mxCell id="P3_rollback" value="Исключение с откатом → обработка ошибки в integr" style="rounded=1;whiteSpace=wrap;fillColor=#FEE2E2;" vertex="1" parent="1"><mxGeometry x="980" y="600" width="280" height="60" as="geometry"/></mxCell>
    <mxCell id="p3e1" value="ObjectNode" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_entry" target="P3_branch"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e2" value="AI или EDAS" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_branch" target="P3_ai"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e3" value="НСИ" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_branch" target="P3_directory"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e4" value="Непустой неподдерживаемый справочник" style="edgeStyle=orthogonalEdgeStyle;dashed=1;" edge="1" parent="1" source="P3_directory" target="P3_skip"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e5" value="Нет directory" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P3_directory" target="P3_rollback"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e6" value="Поддерживается" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_directory" target="P3_nsi"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e7" value="Ошибка разбора или валидации" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P3_ai" target="P3_rollback"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e8" value="Ошибка разбора или валидации" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#DC2626;" edge="1" parent="1" source="P3_nsi" target="P3_rollback"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e9" value="Валидно" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_ai" target="P3_lock"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e10" value="Валидно" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_nsi" target="P3_lock"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e11" value="pg_advisory_xact_lock до завершения транзакции" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_lock" target="P3_read"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e12" value="Сравнить время источника" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_read" target="P3_accept"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e13" value="Старая версия или повтор" style="edgeStyle=orthogonalEdgeStyle;dashed=1;" edge="1" parent="1" source="P3_accept" target="P3_skip"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e14" value="Да" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_accept" target="P3_scope"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e15" value="" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_scope" target="P3_before"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e16" value="" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_before" target="P3_save"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e17" value="AI или EDAS" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_save" target="P3_sync"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e18" value="" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_sync" target="P3_history"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e19" value="" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_history" target="P3_commit"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e20" value="" style="edgeStyle=orthogonalEdgeStyle;" edge="1" parent="1" source="P3_skip" target="P3_commit"><mxGeometry relative="1" as="geometry"/></mxCell>
    <mxCell id="p3e21" value="НСИ без пересчёта связей" style="edgeStyle=orthogonalEdgeStyle;dashed=1;" edge="1" parent="1" source="P3_save" target="P3_history"><mxGeometry relative="1" as="geometry"/></mxCell>
  </root>
</mxGraphModel>



```
