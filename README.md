```java
# Скопируй этот YAML целиком в генератор диаграмм. Это задание на визуализацию.
diagram_request:
  title: "Синхронизация AI-объектов META с инициативами ПУЛЬТа"
  language: ru
  task: >-
    Создай по этому описанию редактируемую архитектурную схему для разработчика и аналитика.
    Сначала покажи весь путь одного сообщения, затем раскрывай детали на отдельных страницах.
    Построй реальные диаграммы и приложи скачиваемые файлы. Сохрани русские подписи и точные
    имена методов, таблиц и полей. Код классов и содержимое YAML на холст не выводи.
  output:
    primary: "prm-meta.drawio — один файл diagrams.net с отдельной вкладкой для каждой страницы"
    review: "prm-meta.pdf — векторный многостраничный PDF с теми же вкладками"
    fallback: "Если экспорт файлов недоступен, верни полный импортируемый XML mxfile без сжатия, по одному diagram на вкладку."
    validation: "Проверь открытие файла, связь стрелок с узлами и отсутствие обрезанных подписей. Не выдавай фиктивных ссылок."
  layout:
    canvas: "A3, альбомная ориентация. Обзор слева направо, алгоритмы сверху вниз."
    typography: "Шрифт с кириллицей. Название действия крупно, класс или метод второй строкой. Длинные пояснения вынеси в примечания."
    notation: "Прямоугольник — действие, ромб — вопрос, цилиндр — таблица, скруглённый блок — вход или исход."
    edges: "В каждой тройке указаны начальный узел, конечный узел, подпись стрелки. Идентификаторы локальны для страницы."
    groups: "Сгруппируй по владельцам. Разнеси встречные стрелки. Исключи пересечение линий с текстом. Свяжи ссылки на страницы переходами."
    colors:
      kafka: "#FFF0CE"
      prm_integr: "#DBEAFE"
      prm_ai_backend: "#DCFCE7"
      postgresql: "#EDE9FE"
      error: "#FEE2E2"
      pending: "#F1F5F9"
    semantics:
      - "Сплошная линия — рабочий путь, красная — ошибка, пунктир с подписью — требование или неподтверждённая точка вызова."
      - "В notes размести выноски. Справочные данные из contracts используй на указанных страницах, не дублируй весь справочник."
      - "Не смешивай разные исходы одного условия. Выход из вложенного алгоритма возвращает управление вызывающему сервису."
  scope:
    basis: "Согласованная модель META, BE1–BE15 и BE21–BE24, переданные классы и настройки. Фактическое развёртывание не проверялось."
    excluded: ["Пользовательские GET и экспорт", "Загрузка XLSX", "Секреты и адреса стендов"]
    unresolved:
      - "BE14. В integr реализована диагностика прогресса. Доставка результата в backend и смена статусов после загрузки требуют решения."
      - "BE21. Для изменений Jira и agent_jira_url покажи требуемый пересчёт. Вызовы во всех местах сохранения не подтверждены."
    forbidden_inventions: ["MetaInitialLoadService", "meta_initial_load", "MetaCiQueryService", "MetaInitiativeChangeService", "Новый REST endpoint завершения загрузки", "Общая транзакция Kafka и двух БД"]

contracts:
  routes:
    AI:
      source: "Реестр ИИ-агентов META"
      topic_default: pult.meta.ai-agent.reply
      group_default: prm-integr-ai-agent
      binding: metaAiAgentConsumer-in-0
      feign: receiveMetaAiAgent
      post: /internal/v1/meta/ai-agents
      handler: MetaAiAgentService.synchronize
      snapshot: meta_ai_agent_state
      key: "AI.id → meta_agent_guid"
      required: [id, date_last_change]
      version: date_last_change
      remove_root_fields: [block_owner, execution_aef]
    EDAS:
      source: "EDAS. Объекты управления"
      topic_default: pult.meta.edas.reply
      group_default: prm-integr-edas
      binding: edasControlObjectConsumer-in-0
      feign: receiveEdasControlObject
      post: /internal/v1/meta/edas/control-objects
      handler: MetaControlObjectService.synchronize
      snapshot: meta_control_object_state
      key: "EDAS.guid → guid"
      required: [guid, date_last_change]
      version: date_last_change
      remove_root_fields: [centralization_level, block_owner, block_owner_name, technological_status, outside_sbergile]
    NSI:
      source: "Справочники META НСИ"
      topic_default: pult.meta.nsi.reply
      group_default: prm-integr-nsi
      binding: metaNsiItemConsumer-in-0
      feign: receiveMetaNsiItem
      post: /internal/v1/meta/nsi/items
      handler: MetaNsiService.synchronize
      snapshot: meta_nsi_value
      key: "(directory, ck_id как строка в value)"
      required: [directory, ck_id]
      version: ct_modify
      directories: [ai_agent_status, as_criticality_type, as_status_type]
      active_if: "cl_active = true и cl_deleted != true"
      remove_root_fields: []
  identifiers:
    - "ai_agent.id — внутренний Long ID инициативы ПУЛЬТа. AI.id — UUID агента META. Это разные сущности."
    - "initiative_meta_ai_object.id — ID строки связи. initiative_id → ai_agent.id. meta_agent_guid → снимок агента."
    - "AI.crossgoal определяет инициативу. AI.module_control_object_id = EDAS.guid определяет объект управления."
    - "КЭ связанного объекта берётся из EDAS.service_desk_id. AI.ci — отдельное поле карточки агента."
    - "manualCiSolution хранит исходный локальный КЭ. ciSolution — текущий КЭ строки."
    - "Источник строки MANUAL, FILE_IMPORT или META_SYNC. Событие истории META_SYNC и источник строки — разные понятия."
  delivery:
    payload: "Kafka ByteArray → Jackson ObjectNode → HTTP POST application/json"
    consumer: "Spring Cloud Stream, native decoding, max.poll.records=1, enable.auto.commit=false, ACK MANUAL_IMMEDIATE"
    retries: "Binder max-attempts=1. Feign Retryer.NEVER_RETRY. Повторами управляет RetryTemplate внутри MetaKafkaMessageProcessor."
    attempts: "meta.kafka.retry.max-attempts=4, включая первый вызов. meta.kafka.retry.interval-ms=1000. Значения по умолчанию."
    transient: "RetryableException со status=-1 либо HTTP 408, 429, 500, 502, 503, 504"
    error_identity: [consumer_name, topic, partition, message_offset]
    guarantee: "Повторная доставка возможна. После таймаута исход транзакции backend может быть неизвестен. Повтор безопасен благодаря проверке версий."

pages:
  - id: P1
    title: "01. От источника META до инициативы"
    type: architecture
    instructions: "Разверни contracts.routes в три параллельные дорожки. На каждой свяжи только соответствующие источник, топик, binding, POST, обработчик и таблицу. Укажи, что имена топиков и групп взяты из dev-конфигурации."
    lanes: ["META и EDAS", "Kafka", "prm-integr", "prm-ai-backend", "PostgreSQL backend"]
    nodes:
      source: "Источник события"
      broker: "Kafka | topic + group"
      binding: "MetaKafkaConsumerConfiguration | Consumer<Message<*>>"
      processor: "MetaKafkaMessageProcessor.process | страница 02"
      http: "PrmAiBackendFeignClient | синхронный POST"
      handler: "Внутренний обработчик | страница 03"
      snapshot: "Снимок источника"
      sync: "MetaAiObjectSynchronizationService | страницы 04–05"
      links: "initiative_meta_ai_object"
      history: "Видимое изменение? | страница 06"
      events: "initiative_ai_object_history"
      technical: "PostgreSQL integr | meta_integration_error и meta_integration_partition_state"
    edges:
      - [source, broker, "Публикация JSON"]
      - [broker, binding, "Чтение партиции"]
      - [binding, processor, "Сообщение + источник + sender"]
      - [processor, http, "Очищенный объект"]
      - [http, handler, "Свой маршрут для каждого источника"]
      - [handler, snapshot, "Принятая версия"]
      - [handler, sync, "AI и EDAS после сохранения"]
      - [sync, links, "Пересчёт"]
      - [sync, history, "После пересчёта"]
      - [handler, history, "НСИ после сохранения без пересчёта связей"]
      - [history, events, "Да"]
      - [handler, http, "Ответ после завершения обработки"]
      - [processor, technical, "Ошибки и прогресс | страницы 02 и 07"]
      - [processor, broker, "ACK при выполнении условий страницы 02"]
    notes:
      - "Три независимых потока. EDAS и AI могут прийти в любом порядке."
      - "У каждого приложения своя БД. integr делегирует бизнес-обработку через HTTP."
      - "Отдельный вход в синхронизацию из ПУЛЬТа раскрыт на странице 04."

  - id: P2
    title: "02. prm-integr — обработка, повторы и подтверждение offset"
    type: flowchart
    instructions: "Используй contracts.delivery. Выдели границу между вызовом HTTP, локальной транзакцией integr и ACK."
    nodes:
      start: "Получить group, topic, partition, offset, consumer и acknowledgment"
      json: "ByteArray содержит ровно один JSON-объект?"
      invalid: "INVALID_JSON или INVALID_PAYLOAD | тело ошибки = null"
      clean: "Убрать корневые поля К2 согласно routes. Остальные поля сохранить"
      send: "Вызвать sender через Feign | backend на странице 03"
      result: "Результат попытки?"
      retry: "Ошибка временная и остались попытки?"
      delay: "Выдержать интервал"
      fail: "FEIGN_<status> или FEIGN_CONNECTION_ERROR | очищенный JSON"
      save: "MetaIntegrationStorageService.saveError | REQUIRES_NEW"
      resolve: "markResolved | закрыть прежнюю PENDING при наличии"
      stored: "Локальная транзакция integr завершилась успешно?"
      nack: "NACK на 5 секунд | без ACK и afterAck"
      ack: "acknowledgment.acknowledge()"
      progress: "MetaPartitionProgress.afterAck | страница 07"
      unexpected: "Исключение наружу | metaKafkaUnexpectedErrorHandler"
    edges:
      - [start, json, "Заголовки получены"]
      - [json, invalid, "Нет, включая KafkaNull, массив и лишние токены"]
      - [invalid, save, "Без вызова backend"]
      - [json, clean, "Да"]
      - [clean, send, "Первая попытка"]
      - [send, result, "Ответ или исключение"]
      - [result, resolve, "Успех, включая пропуск версии"]
      - [result, retry, "Обработанная ошибка HTTP 4xx/5xx или соединения"]
      - [retry, delay, "Да"]
      - [delay, send, "Следующая попытка"]
      - [retry, fail, "Нет, включая HTTP 400"]
      - [fail, save, "Один вызов журнала после завершения попыток"]
      - [resolve, stored, "Проверка результата"]
      - [save, stored, "После записи ошибки"]
      - [stored, nack, "DataAccessException или TransactionException"]
      - [stored, ack, "Да | для зарегистрированной ошибки лог WARN"]
      - [ack, progress, "Только после успешного возврата ACK"]
      - [result, unexpected, "Непредусмотренная ошибка"]
      - [ack, unexpected, "Сбой ACK | без afterAck"]
    notes:
      - "По ключу error_identity обновить запись или создать PENDING. retry_count накапливает число попыток. Для невалидного входа учитывается 1."
      - "В payload.rawBase64 кодируется только очищенное тело. Ключ хранится только в формате UUID. В WARN — координаты, число попыток, код и безопасная причина."
      - "Неожиданная ошибка распространяется до обработчика остановки контейнера. Её нельзя изображать как успешный ACK."
      - "Сбой после commit backend и до ACK допускает повтор. Успешная запись ошибки с ACK означает техническую обработку, но не гарантирует сохранение снимка."

  - id: P3
    title: "03. prm-ai-backend — принятие версии и транзакция"
    type: flowchart
    instructions: "Покажи одну транзакцию READ_COMMITTED на один вызов synchronize. Узлы пересчёта и истории находятся внутри неё. Выведи ключи, поля и версии из contracts.routes."
    nodes:
      entry: "Внутренний POST → synchronize(payload)"
      branch: "Источник?"
      ai: "AI / EDAS | MetaSnapshotSanitizer → MetaPayloadMapper → обязательные поля"
      directory: "НСИ | directory заполнен и поддерживается?"
      nsi: "MetaPayloadMapper.mapNsiItem → проверить ck_id и вычислить isActive"
      lock: "MetaSnapshotLockService | общая блокировка, затем блокировка ключа объекта"
      read: "Прочитать прежний снимок по ключу"
      accept: "Первое появление или допустимая новая версия?"
      scope: "MetaAffectedInitiativesService | собрать ID до изменения"
      before: "MetaAiObjectsHistoryService.captureVisibleState"
      save: "DTO → Entity → saveAndFlush в таблицу источника"
      sync: "Пересчёт по снимку | страницы 04–05"
      history: "writeMetaSyncEvents(before, scope) | страница 06"
      skip: "Завершить без изменения снимка, связей и истории"
      commit: "Завершить транзакцию → успешный HTTP-ответ"
      rollback: "Исключение с откатом → обработка ошибки в integr"
    edges:
      - [entry, branch, "ObjectNode"]
      - [branch, ai, "AI или EDAS"]
      - [branch, directory, "НСИ"]
      - [directory, skip, "Непустой неподдерживаемый справочник"]
      - [directory, rollback, "Нет directory"]
      - [directory, nsi, "Поддерживается"]
      - [ai, rollback, "Ошибка разбора или валидации"]
      - [nsi, rollback, "Ошибка разбора или валидации"]
      - [ai, lock, "Валидно"]
      - [nsi, lock, "Валидно"]
      - [lock, read, "pg_advisory_xact_lock до завершения транзакции"]
      - [read, accept, "Сравнить время источника"]
      - [accept, skip, "Старая, повтор или конфликт"]
      - [skip, commit, "Штатный пропуск"]
      - [accept, scope, "Да"]
      - [scope, before, "Текущие и потенциальные инициативы"]
      - [before, save, "Состояние до изменения зафиксировано"]
      - [save, sync, "AI или EDAS"]
      - [sync, history, "Все затронутые инициативы обработаны"]
      - [save, history, "НСИ напрямую"]
      - [history, commit, "Есть изменения или нет"]
    notes:
      - "Любое необработанное исключение с откатом на этапах записи, пересчёта или истории отменяет изменения этой транзакции. saveAndFlush не является commit."
      - "MetaSnapshotVersionPolicy нормализует время до UTC и микросекунд. Для AI/EDAS более новая версия принимается даже при неизменных видимых данных."
      - "При равной версии с другим содержимым — WARN и пропуск. Старое событие не восстанавливает снятую связь."
      - "У НСИ отдельное сравнение. Первую запись можно принять без ct_modify. Для существующей записи нужна входящая версия, более поздняя либо первая известная."
      - "AI — уже связанные инициативы плюс кандидаты по новому ключу. EDAS — инициативы агентов модуля плюс локальные строки старого и нового КЭ. НСИ — инициативы, использующие это значение."

  - id: P4
    title: "04. Поиск инициативы и решение о привязке"
    type: flowchart
    instructions: "Входы расположи сверху. Обозначь цикл по уникальным GUID и один вызов сверки локальных строк после всего цикла. Бизнес-правила поиска вынеси рядом с ромбом поиска."
    nodes:
      ai: "Новая полная версия AI → synchronizeByMetaAgentId | allowDetach=true"
      edas: "EDAS → synchronizeByControlObjectGuid | агенты по moduleControlObjectId + ID инициатив по КЭ"
      local: "CiSolutionsUpdater | изменение набора редактируемых КЭ"
      jira: "Изменение jira_issue или agent_jira_url | старый и новый ключи"
      initiative: "synchronizeByInitiative | активные GUID + кандидаты по ключам, включая текущий"
      keys: "synchronizeByCrossgoals | повторный поиск по набору ключей"
      preserve: "allowDetach=false | использовать последние сохранённые снимки"
      loop: "MetaAiObjectSynchronizationService.synchronizeAgents | есть следующий GUID?"
      load: "Прочитать снимок агента и нормализовать AI.crossgoal"
      active: "Сколько активных строк с этим GUID?"
      conflict: "Нарушена уникальность | исключение и откат"
      keep: "allowDetach=false или непустой ключ совпал с сохранённым ключом связи?"
      refresh: "updateRelation | сохранить инициативу и ключ связи, обновить сведения"
      detach: "releaseRelation → flush | учесть прежнюю инициативу"
      lookup: "Есть ровно одна подходящая инициатива и она доступна после блокировки?"
      create: "createAutomaticRelation | восстановить свою неактивную META_SYNC или создать строку"
      next: "Сохранить набор затронутых ID и перейти к следующему GUID"
      reconcile: "reconcileInitiatives(affected) | страница 05"
    edges:
      - [ai, loop, "Один GUID"]
      - [edas, preserve, "Включая случай без агентов"]
      - [local, initiative, "После изменения локальных строк"]
      - [jira, initiative, "Требование BE21, проверить подключение вызовов"]
      - [initiative, preserve, "Включить саму инициативу"]
      - [keys, preserve, "Отдельный вход"]
      - [preserve, loop, "Отобранные GUID"]
      - [loop, load, "Да"]
      - [loop, reconcile, "Нет, в том числе при пустом списке"]
      - [load, next, "Снимок отсутствует"]
      - [load, active, "Снимок найден"]
      - [active, conflict, "Больше одной"]
      - [active, keep, "Одна | заблокировать инициативу и учесть её ID"]
      - [active, lookup, "Ноль"]
      - [keep, refresh, "Да"]
      - [refresh, next, "Без переноса"]
      - [keep, detach, "Нет | новая AI-версия изменила или очистила ключ"]
      - [detach, lookup, "По новому ключу"]
      - [lookup, create, "Да | findByIdForUpdate и disabled != true"]
      - [lookup, next, "Нет | новая связь не создаётся"]
      - [create, next, "Добавить ID новой инициативы"]
      - [next, loop, "Продолжить"]
    notes:
      - "Propagation.MANDATORY. Сервис работает в транзакции вызывающего кода. Методы синхронизации берут общую блокировку."
      - "MetaAiObjectCrossgoalResolver.normalize — trim, верхний регистр, полный ключ CROSSGOAL-<цифры> или CROSSGOALD-<цифры>."
      - "Один уникальный валидный Jira-ключ имеет приоритет. Несколько разных ключей дают null без перехода к URL. Если валидных ключей нет, взять целый ключ либо /browse/<ключ> из HTTP(S) agent_jira_url."
      - "MetaInitiativeLookupService объединяет кандидатов Jira и ai_agent, удаляет дубли и проверяет точное совпадение эффективного ключа. КЭ сам по себе не определяет инициативу."
      - "В новой версии AI отсутствующий, пустой, null или нераспознанный ключ нормализуется в null. При снятии автоматическая строка деактивируется, локальная сохраняет исходный КЭ и очищается от данных агента."
      - "Изменение ключа ПУЛЬТа не снимает существующую связь. Пунктир BE21 относится к подключению обработчиков изменений, а не к методу synchronizeByInitiative."

  - id: P5
    title: "05. КЭ и сопоставление локальных строк внутри одной инициативы"
    type: flowchart
    instructions: "Слева покажи получение КЭ при create/update со страницы 04. Справа — сверку после всей группы. Не рисуй переход от одного совпадения КЭ к поиску инициативы."
    nodes:
      project: "MetaAiObjectRelationService.updateRelation"
      edas: "По AI.module_control_object_id найден EDAS с непустым service_desk_id?"
      full: "SYNCED | ciSolution = EDAS.service_desk_id"
      partial: "PARTIAL | ciSolution = null, GUID агента сохранён"
      apply: "Обновить изменившуюся проекцию и вернуться в цикл страницы 04"
      scope: "MetaLocalObjectReconciliationService | flush, затем инициативы по возрастанию ID"
      rows: "findByIdForUpdate → активные строки → число агентов по КЭ"
      valid: "КЭ связанной локальной строки совпадает с исходным и агент единственный?"
      split: "Восстановить исходный локальный КЭ → flush → вернуть агента в автоматическую строку той же инициативы"
      reload: "После проверки всех привязанных локальных строк выполнить flush и перечитать активные строки"
      unique: "У свободной строки ровно один агент с таким же непустым КЭ и его строка META_SYNC?"
      merge: "Деактивировать автоматическую строку, освободить GUID и КЭ → flush"
      bind: "Запомнить manualCiSolution, перенести данные агента в локальную строку → flush"
      separate: "Оставить строки раздельными"
      done: "Завершить все строки и инициативы → вернуть управление для сравнения истории"
    edges:
      - [project, edas, "Снимок агента"]
      - [edas, full, "Да"]
      - [edas, partial, "Нет"]
      - [full, apply, "Заполненный КЭ"]
      - [partial, apply, "Ожидаем данные"]
      - [scope, rows, "Каждая найденная инициатива"]
      - [rows, valid, "Для каждой локальной строки с GUID"]
      - [rows, reload, "Таких строк нет"]
      - [valid, split, "Нет | КЭ изменился или возникла неоднозначность"]
      - [valid, reload, "Да | оставить привязку"]
      - [split, reload, "Агент остался в той же инициативе"]
      - [reload, unique, "Для каждой свободной локальной строки"]
      - [reload, done, "Свободных строк нет"]
      - [unique, merge, "Да"]
      - [merge, bind, "Сохранить ID и источник локальной строки"]
      - [bind, done, "Одна действующая привязанная строка"]
      - [unique, separate, "Нет | ноль или несколько совпадений"]
      - [separate, done, "Не выбирать произвольного агента"]
    notes:
      - "Разделение строк при изменении КЭ не снимает связь агента с инициативой. Снятие самой связи регулирует BE9 на странице 04."
      - "Для локальной строки без GUID видимые данные EDAS доступны при единственном совпадении по локальному КЭ. Это не создаёт привязку AI."
      - "До решения BE14 свободная локальная строка может оставаться PENDING_SYNC. Не приписывай ей автоматический переход по таймеру."
      - "При PATCH защищённые КЭ агента нельзя удалить как ручные. Сравнение редактируемого набора идёт без учёта дубликатов и порядка."

  - id: P6
    title: "06. История видимых изменений"
    type: flowchart
    instructions: "Выдели временную границу сравнения для Kafka и ручного PATCH. Внизу помести таблицу scenarios."
    nodes:
      incoming: "AI / EDAS / НСИ | после проверки версии, до записи снимка"
      manual: "PATCH ciSolutions | после применения ручной части, до автоматического пересчёта"
      before: "MetaAiObjectsHistoryService.captureVisibleState(scope) → before"
      change: "Сохранить принятый снимок и пересчитать связи, если требуется. Для PATCH только пересчёт"
      after: "MetaAiObjectHistoryWriter.writeMetaSyncEvents → captureVisibleState → after"
      diff: "MetaAiObjectChangeCalculator | есть разница в видимых данных по ID строки?"
      nothing: "Без события META_SYNC"
      group: "Сгруппировать уникальные ID изменённых объектов по прежней и текущей инициативе"
      event: "initiative_ai_object_history | одно META_SYNC на каждую изменённую инициативу"
      exit: "Вернуться в транзакцию вызывающего сервиса"
    edges:
      - [incoming, before, "Выбранные инициативы"]
      - [manual, before, "Ручное редактирование уже учтено"]
      - [before, change, "Сравниваем только автоматические изменения"]
      - [change, after, "Итоговое состояние"]
      - [after, diff, "Объединение ключей before и after"]
      - [diff, nothing, "Нет"]
      - [diff, group, "Добавление, исчезновение или изменение"]
      - [group, event, "changedObjectsCount = размер множества ID"]
      - [event, exit, "В той же транзакции"]
      - [nothing, exit, "Снимок новой версии при этом сохраняется"]
    notes:
      - "MetaAiObjectVisibleStateService и MetaAiObjectVisibleStateMapper собирают активные строки, данные агента, EDAS, статусы и названия НСИ. raw_payload и служебное время получения сами по себе не создают событие."
      - "Для изменённых активных объектов с GUID обновляется lastSyncAt. Изменение отображаемого названия НСИ может изменить историю без перепривязки."
      - "Ранее созданная история сохраняется. Само ручное редактирование КЭ не является META_SYNC."
    scenarios:
      - ["AI раньше EDAS", "PARTIAL → пришёл EDAS с КЭ → SYNCED"]
      - ["EDAS раньше AI", "Снимок EDAS сохранён → AI использует его при создании связи"]
      - ["Два GUID с одним КЭ", "Две автоматические строки и отдельная локальная, если она была. При одном оставшемся кандидате возможно повторное объединение"]
      - ["Новая AI-версия меняет ключ A на B", "При однозначном B перенос и история обеих инициатив"]
      - ["Новый AI без ключа", "Освободить связь. Старый повтор не восстановит её"]
      - ["Новая версия меняет только исключённые поля", "Версия продвинулась, видимые данные прежние, события нет"]

  - id: P7
    title: "07. BE14 — первичная загрузка и граница реализации"
    type: flowchart
    instructions: "Слева текущая реализация integr. Справа отдельная серая область требований backend. Соединить только пунктиром с явной отметкой о нерешённом контракте."
    nodes:
      assign: "KafkaBindingRebalanceListener.onPartitionsAssigned"
      init: "initializePartition | по каждой назначенной партиции"
      table: "meta_integration_partition_state | ключ group + topic + partition"
      ack: "После ACK → MetaPartitionProgress.afterAck"
      read: "consumer.committed | прочитать фактическую позицию группы"
      crossed: "updateCommittedOffset | впервые пересечена сохранённая граница снизу?"
      report: "reportInitialLoad | получить три пары group/topic из bindings и все номера партиций через partitionsFor"
      check: "isInitialLoadComplete | все ожидаемые партиции готовы?"
      pending: "Лог initialLoadComplete=false"
      ready: "Лог initialLoadComplete=true"
      unknown: "Прогресс неизвестен или отстаёт | логирование, без повторного NACK"
      open: "Открытый вопрос | как передать и сохранить факт завершения?"
      target: "Требование backend | пересчитать оставшиеся локальные записи"
    edges:
      - [assign, init, "Назначение или rebalance"]
      - [init, table, "При создании зафиксировать start и end. При повторном назначении обновить committed"]
      - [init, report, "После обработки назначения"]
      - [ack, read, "Из страницы 02"]
      - [read, crossed, "Есть подтверждённая позиция"]
      - [read, unknown, "Нет позиции или ошибка чтения"]
      - [crossed, table, "Обновление committed_offset"]
      - [crossed, report, "Да"]
      - [crossed, unknown, "Ошибка записи прогресса после ACK"]
      - [report, check, "Ожидаемый набор, включая другие экземпляры integr"]
      - [report, unknown, "Ошибка проверки"]
      - [check, pending, "Нет"]
      - [check, ready, "Да"]
      - [ready, open, "Пунктир | механизм доставки не согласован"]
      - [open, target, "Пунктир | целевое поведение BE14"]
    notes:
      - "Для новой группы earliest, reset-offsets=false. У существующей группы подтверждённая позиция сохраняется. Начальный end не двигается с новыми публикациями."
      - "Нужны три пары group/topic, непустой набор партиций у каждой и строка состояния каждой партиции. Отсутствие хотя бы одной строки даёт false."
      - "Партиция готова, если initial_start_offset = initial_end_offset либо committed_offset не null и >= initial_end_offset. Пример: последний offset 42, начальный end 43, committed 43."
      - "Если граница не пересечена, записать позицию и закончить без общей проверки. При сбое после ACK данные могут отставать до следующего сообщения или назначения."
      - "Цель BE14 после завершения — без агента NOT_FOUND_IN_META с сохранением локального КЭ, с агентом без EDAS или КЭ PARTIAL, с агентом и разрешённым КЭ SYNCED."
      - "Отдельно согласовать статус вновь добавленных локальных КЭ после загрузки. Лог не гарантирует доставку уведомления. Не рисовать готовый REST-вызов."

```
