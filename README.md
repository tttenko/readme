```java


<changeSet id="extend-initiative-meta-ai-object-matching" author="KoptenkoMV">

    <preConditions onFail="HALT" onError="HALT">
        <sqlCheck expectedResult="0">
            SELECT COUNT(*)
            FROM initiative_meta_ai_object
            WHERE source IN ('MANUAL', 'FILE_IMPORT')
              AND meta_agent_guid IS NOT NULL
        </sqlCheck>
    </preConditions>

    <comment>
        Поддержка ручного ведения КЭ без CROSSGOAL,
        сохранение исходного локального КЭ и обеспечение
        уникальности действующей связи ИИ-агента META.
    </comment>

    <!-- Разрешаем создание локального КЭ без CROSSGOAL. -->
    <dropNotNullConstraint
            tableName="initiative_meta_ai_object"
            columnName="crossgoal"
            columnDataType="VARCHAR(255)"/>

    <!-- Сохраняем исходный КЭ локальной записи. -->
    <addColumn tableName="initiative_meta_ai_object">
        <column name="manual_ci_solution"
                type="VARCHAR"
                remarks="Исходный КЭ записи ручного или файлового происхождения"/>
    </addColumn>

    <!-- Заполняем исходный КЭ для существующих локальных записей. -->
    <sql dbms="postgresql">
        UPDATE initiative_meta_ai_object
        SET manual_ci_solution = ci_solution
        WHERE source IN ('MANUAL', 'FILE_IMPORT')
          AND meta_agent_guid IS NULL;
    </sql>

    <!-- Один GUID META может иметь только одну действующую связь. -->
    <sql dbms="postgresql">
        CREATE UNIQUE INDEX uq_initiative_meta_active_guid
            ON initiative_meta_ai_object (meta_agent_guid)
            WHERE is_active = true
              AND meta_agent_guid IS NOT NULL;
    </sql>

    <rollback>

        <dropIndex
                tableName="initiative_meta_ai_object"
                indexName="uq_initiative_meta_active_guid"/>

        <dropColumn
                tableName="initiative_meta_ai_object"
                columnName="manual_ci_solution"/>

        <addNotNullConstraint
                tableName="initiative_meta_ai_object"
                columnName="crossgoal"
                columnDataType="VARCHAR(255)"/>

    </rollback>

</changeSet>


{
  "guid": "550e8400-e29b-41d4-a716-446655440100",
  "kafka_id": 9001,
  "code": "MODULE-9001",
  "service_desk_id": "CI00000901",
  "short_name": "Тестовый модуль",
  "full_name": "Тестовый объект управления EDAS",
  "short_description": "Проверка синхронизации META",
  "status": "550e8400-e29b-41d4-a716-446655440103",
  "ai_technologies": true,
  "is_reusable": false,
  "released_in_pilot_operation_date": "2026-11-01T10:00:00Z",
  "released_in_production_operation_date": "2026-12-01T10:00:00Z",
  "release_name_trial": "release-1.0",
  "release_url_trial": "https://example.com/releases/1.0",
  "release_name_production": "release-2.0",
  "release_url_production": "https://example.com/releases/2.0",
  "date_create": "2026-11-01T09:00:00Z",
  "date_last_change": "2026-12-14T09:00:00Z"
}

{
  "id": "550e8400-e29b-41d4-a716-446655440101",
  "ci": "AG-00000901",
  "crossgoal": "CROSSGOAL-12345",
  "name": "Тестовый ИИ-агент META",
  "description": "Проверка автоматической синхронизации",
  "is_agent": true,
  "gigausage": "GIGAUSAGE-9001",
  "status": "550e8400-e29b-41d4-a716-446655440102",
  "criticality": "550e8400-e29b-41d4-a716-446655440104",
  "maturity": 500,
  "process_absent": false,
  "process": [
    "550e8400-e29b-41d4-a716-446655440105"
  ],
  "ekou": [100, 200],
  "g1_llm_usage": true,
  "g2_external_sources": true,
  "g3_tools_select": true,
  "g4_agent_cycle": true,
  "g5_reproducibility": true,
  "validation": true,
  "risk_assessment": false,
  "module_control_object_id": "550e8400-e29b-41d4-a716-446655440100",
  "fp_control_object_id": null,
  "date_last_change": "2026-12-14T09:00:00Z"
}

{
  "directory": "ai_agent_status",
  "ck_id": "550e8400-e29b-41d4-a716-446655440102",
  "ck_parent": null,
  "ck_code": "DESIGN",
  "cv_name": "Проектирование",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}

{
  "directory": "as_status_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440103",
  "ck_parent": null,
  "ck_code": "EXPLOIT",
  "cv_name": "Промышленная эксплуатация",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}

{
  "directory": "as_criticality_type",
  "ck_id": "550e8400-e29b-41d4-a716-446655440104",
  "ck_parent": null,
  "ck_code": "MISSION_CRITICAL",
  "cv_name": "Mission Critical",
  "leaf": true,
  "cl_active": true,
  "cl_deleted": false,
  "ct_create": "2026-12-01T10:00:00Z",
  "ct_modify": "2026-12-14T09:00:00Z"
}


logging:
  level:
    root: WARN

    # Наша интеграция с META
    ru.sber.prm.sdex.kafka.MetaKafkaMessageProcessor: INFO
    ru.sber.prm.sdex.kafka.MetaKafkaConsumerConfiguration: INFO
    ru.sber.prm.sdex.client.aibackend: INFO

    # Существующие интеграции
    ru.sber.prm.sdex.scheduler: WARN
    ru.sber.prm.sdex.service: WARN
    ru.sber.prm.sdex.kafka.SdexDatasetStatusProducer: WARN
    ru.sber.prm.sdex.kafka.SendUploadStatusOfRegisterProducer: WARN
    ru.sber.prm.sdex.client.sbp.feign.FeignSbpClient: WARN

    # Системное логирование
    org.apache.kafka: WARN
    org.springframework.kafka: WARN
    org.springframework.cloud.stream: WARN
    org.springframework.integration: WARN
    org.springframework: WARN
    org.hibernate: WARN
    com.zaxxer.hikari: WARN
    liquibase: WARN



```
