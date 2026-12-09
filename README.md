```java

<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="create-meta-ai-agent-state" author="KoptenkoMV">

        <createTable tableName="meta_ai_agent_state" remarks="Текущее состояние ИИ-агента META">
            <column name="meta_agent_guid" type="UUID" remarks="GUID ИИ-агента META">
                <constraints primaryKey="true" primaryKeyName="pk_meta_ai_agent_state" nullable="false"/>
            </column>
            <column name="ci" type="VARCHAR(255)" remarks="Номер ИИ-агента META, не КЭ"/>
            <column name="source_changed_at" type="TIMESTAMP WITH TIME ZONE" remarks="Версия объекта из date_last_change">
                <constraints nullable="false"/>
            </column>
            <column name="name" type="VARCHAR(255)"/>
            <column name="description" type="TEXT"/>
            <column name="status" type="VARCHAR(255)"/>
            <column name="block_owner" type="VARCHAR(255)"/>
            <column name="department_owner" type="VARCHAR(255)"/>
            <column name="owner" type="VARCHAR(255)"/>
            <column name="department_dit" type="VARCHAR(255)"/>
            <column name="owner_dit" type="VARCHAR(255)"/>
            <column name="is_agent" type="BOOLEAN"/>
            <column name="maturity" type="INTEGER"/>
            <column name="criticality" type="VARCHAR(255)"/>
            <column name="designer" type="JSONB"/>
            <column name="process_absent" type="BOOLEAN"/>
            <column name="process" type="JSONB"/>
            <column name="crossgoal" type="VARCHAR(255)"/>
            <column name="gigausage" type="VARCHAR(255)"/>
            <column name="certificate_giga_number" type="VARCHAR(255)"/>
            <column name="module_control_object_id" type="UUID" remarks="GUID объекта EDAS"/>
            <column name="fp_control_object_id" type="UUID"/>
            <column name="cafo_link_id" type="UUID"/>
            <column name="g1_llm_usage" type="BOOLEAN"/>
            <column name="g2_external_sources" type="BOOLEAN"/>
            <column name="g3_tools_select" type="BOOLEAN"/>
            <column name="g4_agent_cycle" type="BOOLEAN"/>
            <column name="g5_reproducibility" type="BOOLEAN"/>
            <column name="is_use_assistant" type="BOOLEAN"/>
            <column name="validation" type="BOOLEAN"/>
            <column name="risk_assessment" type="BOOLEAN"/>
            <column name="link_test_baskets" type="TEXT"/>
            <column name="link_training_baskets" type="TEXT"/>
            <column name="link_validation_baskets" type="TEXT"/>
            <column name="execution_aef" type="BOOLEAN"/>
            <column name="ekou" type="JSONB"/>
            <column name="certificate_giga_period" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="degree_significance" type="VARCHAR(255)"/>
            <column name="received_at" type="TIMESTAMP WITH TIME ZONE" remarks="Время обработки текущей версии">
                <constraints nullable="false"/>
            </column>
            <column name="raw_payload" type="JSONB" remarks="Полный исходный JSON">
                <constraints nullable="false"/>
            </column>
        </createTable>

        <createIndex tableName="meta_ai_agent_state" indexName="idx_meta_ai_agent_state_crossgoal">
            <column name="crossgoal"/>
        </createIndex>

        <createIndex tableName="meta_ai_agent_state" indexName="idx_meta_ai_agent_state_module_control_object_id">
            <column name="module_control_object_id"/>
        </createIndex>

        <createIndex tableName="meta_ai_agent_state" indexName="idx_meta_ai_agent_state_ci">
            <column name="ci"/>
        </createIndex>

        <rollback>
            <dropTable tableName="meta_ai_agent_state"/>
        </rollback>

    </changeSet>

</databaseChangeLog>


<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="create-meta-control-object-state" author="KoptenkoMV">

        <createTable tableName="meta_control_object_state" remarks="Текущее состояние объекта управления EDAS">
            <column name="guid" type="UUID" remarks="GUID объекта управления EDAS">
                <constraints primaryKey="true" primaryKeyName="pk_meta_control_object_state" nullable="false"/>
            </column>
            <column name="kafka_id" type="BIGINT"/>
            <column name="timestamp_column" type="BIGINT"/>
            <column name="code" type="TEXT"/>
            <column name="short_name" type="TEXT"/>
            <column name="full_name" type="TEXT"/>
            <column name="nickname" type="TEXT"/>
            <column name="short_description" type="TEXT"/>
            <column name="cloud_ready" type="TEXT"/>
            <column name="platform_ready" type="TEXT"/>
            <column name="released_in_operation_date" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="service_desk_id" type="TEXT" remarks="КЭ решения"/>
            <column name="status" type="TEXT"/>
            <column name="centralization_level" type="TEXT"/>
            <column name="system_criticality" type="TEXT"/>
            <column name="criticality_date" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="criticality_link" type="TEXT"/>
            <column name="criticality_removal_basis" type="TEXT"/>
            <column name="target_status" type="TEXT"/>
            <column name="parent_id" type="UUID"/>
            <column name="system_type" type="TEXT"/>
            <column name="received_data_confidential_level" type="TEXT"/>
            <column name="received_data_integrity_level" type="TEXT"/>
            <column name="date_decommissioning" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="date_last_change" type="TIMESTAMP WITH TIME ZONE" remarks="Версия объекта">
                <constraints nullable="false"/>
            </column>
            <column name="author_last_change" type="TEXT"/>
            <column name="location" type="TEXT"/>
            <column name="department_owner" type="TEXT"/>
            <column name="department_owner_name" type="TEXT"/>
            <column name="department_owner_code" type="TEXT"/>
            <column name="block_owner" type="TEXT"/>
            <column name="block_owner_name" type="TEXT"/>
            <column name="tribe_owner" type="TEXT"/>
            <column name="tribe_owner_name" type="TEXT"/>
            <column name="id_app" type="TEXT"/>
            <column name="date_create" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="author_create" type="TEXT"/>
            <column name="date_planned_decommissioning" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="released_in_pilot_operation_date" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="released_in_production_operation_date" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="released_in_archive_operation_date" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="it_service" type="BOOLEAN"/>
            <column name="is_out" type="BOOLEAN"/>
            <column name="transformation_strategy" type="TEXT"/>
            <column name="target_status_new" type="TEXT"/>
            <column name="technological_status" type="TEXT"/>
            <column name="special_purposes" type="TEXT"/>
            <column name="number_arch_meeting" type="TEXT"/>
            <column name="date_arch_meeting" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="planned_category_kii" type="TEXT"/>
            <column name="date_planned_category_kii" type="TEXT"/>
            <column name="fact_category_kii" type="TEXT"/>
            <column name="date_fact_category_kii" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="forbidden_arch_status" type="BOOLEAN"/>
            <column name="forbidden_update" type="BOOLEAN"/>
            <column name="forbidden_update_date" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="capability_guid" type="TEXT"/>
            <column name="tag" type="TEXT"/>
            <column name="dictionary_platform_guid" type="TEXT"/>
            <column name="ecosystem_guid" type="TEXT"/>
            <column name="planning_date_complete_migration_l2p" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="date_complete_migration_l2p" type="TIMESTAMP WITH TIME ZONE"/>
            <column name="functional_transformation" type="TEXT"/>
            <column name="target_readiness_solution_guid" type="TEXT"/>
            <column name="development_restrictions" type="TEXT"/>
            <column name="integration_component" type="BOOLEAN"/>
            <column name="ck_classification_ids" type="TEXT"/>
            <column name="ck_optional_classification_ids" type="TEXT"/>
            <column name="responsible" type="TEXT"/>
            <column name="contains_critical_data" type="BOOLEAN"/>
            <column name="need_approval_security_expert" type="BOOLEAN"/>
            <column name="not_need_approval_security_expert_reason" type="TEXT"/>
            <column name="ai_technologies" type="BOOLEAN"/>
            <column name="is_reusable" type="BOOLEAN"/>
            <column name="outside_sbergile" type="BOOLEAN"/>
            <column name="release_name_trial" type="TEXT"/>
            <column name="release_url_trial" type="TEXT"/>
            <column name="release_name_production" type="TEXT"/>
            <column name="release_url_production" type="TEXT"/>
            <column name="creation_way" type="TEXT"/>
            <column name="update_method" type="TEXT"/>
            <column name="creation_initiator" type="TEXT"/>
            <column name="author_creator" type="TEXT"/>
            <column name="received_at" type="TIMESTAMP WITH TIME ZONE" remarks="Время обработки текущей версии">
                <constraints nullable="false"/>
            </column>
            <column name="raw_payload" type="JSONB" remarks="Полный исходный JSON">
                <constraints nullable="false"/>
            </column>
        </createTable>

        <createIndex tableName="meta_control_object_state" indexName="idx_meta_control_object_state_service_desk_id">
            <column name="service_desk_id"/>
        </createIndex>

        <createIndex tableName="meta_control_object_state" indexName="idx_meta_control_object_state_date_last_change">
            <column name="date_last_change"/>
        </createIndex>

        <rollback>
            <dropTable tableName="meta_control_object_state"/>
        </rollback>

    </changeSet>

</databaseChangeLog>


<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="create-meta-nsi-value" author="KoptenkoMV">

        <createTable tableName="meta_nsi_value" remarks="Локальные значения справочников META НСИ">
            <column name="directory" type="VARCHAR(255)" remarks="Техническое имя справочника">
                <constraints nullable="false"/>
            </column>
            <column name="value" type="VARCHAR(255)" remarks="Значение поля ck_id согласно актуальной документации">
                <constraints nullable="false"/>
            </column>
            <column name="name" type="VARCHAR(1000)" remarks="Человекочитаемое значение cv_name"/>
            <column name="source_changed_at" type="TIMESTAMP WITH TIME ZONE" remarks="Дата изменения элемента ct_modify"/>
            <column name="is_active" type="BOOLEAN" remarks="Активность с учётом cl_active и cl_deleted">
                <constraints nullable="false"/>
            </column>
            <column name="updated_at" type="TIMESTAMP WITH TIME ZONE" remarks="Время локального обновления">
                <constraints nullable="false"/>
            </column>
        </createTable>

        <addPrimaryKey tableName="meta_nsi_value"
                       columnNames="directory, value"
                       constraintName="pk_meta_nsi_value"/>

        <rollback>
            <dropTable tableName="meta_nsi_value"/>
        </rollback>

    </changeSet>

</databaseChangeLog>


<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="extend-initiative-meta-ai-object-for-meta-sync" author="KoptenkoMV">

        <addColumn tableName="initiative_meta_ai_object">
            <column name="meta_agent_guid" type="UUID" remarks="GUID связанного ИИ-агента META"/>
            <column name="sync_status" type="VARCHAR(32)" defaultValue="PENDING_SYNC" remarks="Статус синхронизации с META">
                <constraints nullable="false"/>
            </column>
            <column name="last_sync_at" type="TIMESTAMP WITH TIME ZONE" remarks="Последняя успешная синхронизация"/>
        </addColumn>

        <addForeignKeyConstraint
                baseTableName="initiative_meta_ai_object"
                baseColumnNames="meta_agent_guid"
                constraintName="fk_initiative_meta_ai_object_meta_agent"
                referencedTableName="meta_ai_agent_state"
                referencedColumnNames="meta_agent_guid"/>

        <dropIndex tableName="initiative_meta_ai_object" indexName="idx_initiative_meta_ai_object_initiative_ci"/>

        <sql dbms="postgresql">
            CREATE UNIQUE INDEX idx_initiative_meta_ai_object_local_ci
                ON initiative_meta_ai_object (initiative_id, ci_solution)
                WHERE meta_agent_guid IS NULL;
        </sql>

        <createIndex tableName="initiative_meta_ai_object"
                     indexName="idx_initiative_meta_ai_object_initiative_guid" unique="true">
            <column name="initiative_id"/>
            <column name="meta_agent_guid"/>
        </createIndex>

        <createIndex tableName="initiative_meta_ai_object" indexName="idx_initiative_meta_ai_object_meta_agent_guid">
            <column name="meta_agent_guid"/>
        </createIndex>

        <rollback>
            <!-- Восстановление старого индекса возможно только при отсутствии повторяющихся КЭ. -->
            <createIndex tableName="initiative_meta_ai_object" indexName="idx_initiative_meta_ai_object_initiative_ci" unique="true">
                <column name="initiative_id"/>
                <column name="ci_solution"/>
            </createIndex>
            <dropIndex tableName="initiative_meta_ai_object" indexName="idx_initiative_meta_ai_object_local_ci"/>
            <dropIndex tableName="initiative_meta_ai_object" indexName="idx_initiative_meta_ai_object_initiative_guid"/>
            <dropIndex tableName="initiative_meta_ai_object" indexName="idx_initiative_meta_ai_object_meta_agent_guid"/>
            <dropForeignKeyConstraint baseTableName="initiative_meta_ai_object" constraintName="fk_initiative_meta_ai_object_meta_agent"/>
            <dropColumn tableName="initiative_meta_ai_object" columnName="last_sync_at"/>
            <dropColumn tableName="initiative_meta_ai_object" columnName="sync_status"/>
            <dropColumn tableName="initiative_meta_ai_object" columnName="meta_agent_guid"/>
        </rollback>

    </changeSet>

</databaseChangeLog>


```
