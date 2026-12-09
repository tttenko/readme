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

import com.fasterxml.jackson.databind.JsonNode
import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.Id
import jakarta.persistence.Table
import org.hibernate.annotations.JdbcTypeCode
import org.hibernate.type.SqlTypes
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Текущее актуальное состояние ИИ-агента из META.
 */
@Entity
@Table(name = "meta_ai_agent_state")
open class MetaAiAgentStateEntity(

    @Id
    @Column(name = "meta_agent_guid", nullable = false)
    var metaAgentGuid: UUID,

    @Column(name = "source_changed_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var sourceChangedAt: OffsetDateTime,

    @Column(name = "received_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var receivedAt: OffsetDateTime,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "raw_payload", nullable = false, columnDefinition = "JSONB")
    var rawPayload: JsonNode,

    @Column(name = "ci", length = 255)
    var ci: String? = null,

    @Column(name = "name", length = 255)
    var name: String? = null,

    @Column(name = "description", columnDefinition = "TEXT")
    var description: String? = null,

    @Column(name = "status", length = 255)
    var status: String? = null,

    @Column(name = "block_owner", length = 255)
    var blockOwner: String? = null,

    @Column(name = "department_owner", length = 255)
    var departmentOwner: String? = null,

    @Column(name = "owner", length = 255)
    var owner: String? = null,

    @Column(name = "department_dit", length = 255)
    var departmentDit: String? = null,

    @Column(name = "owner_dit", length = 255)
    var ownerDit: String? = null,

    @Column(name = "is_agent")
    var isAgent: Boolean? = null,

    @Column(name = "maturity")
    var maturity: Int? = null,

    @Column(name = "criticality", length = 255)
    var criticality: String? = null,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "designer", columnDefinition = "JSONB")
    var designer: JsonNode? = null,

    @Column(name = "process_absent")
    var processAbsent: Boolean? = null,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "process", columnDefinition = "JSONB")
    var process: JsonNode? = null,

    @Column(name = "crossgoal", length = 255)
    var crossgoal: String? = null,

    @Column(name = "gigausage", length = 255)
    var gigausage: String? = null,

    @Column(name = "certificate_giga_number", length = 255)
    var certificateGigaNumber: String? = null,

    @Column(name = "module_control_object_id")
    var moduleControlObjectId: UUID? = null,

    @Column(name = "fp_control_object_id")
    var fpControlObjectId: UUID? = null,

    @Column(name = "cafo_link_id")
    var cafoLinkId: UUID? = null,

    @Column(name = "g1_llm_usage")
    var g1LlmUsage: Boolean? = null,

    @Column(name = "g2_external_sources")
    var g2ExternalSources: Boolean? = null,

    @Column(name = "g3_tools_select")
    var g3ToolsSelect: Boolean? = null,

    @Column(name = "g4_agent_cycle")
    var g4AgentCycle: Boolean? = null,

    @Column(name = "g5_reproducibility")
    var g5Reproducibility: Boolean? = null,

    @Column(name = "is_use_assistant")
    var isUseAssistant: Boolean? = null,

    @Column(name = "validation")
    var validation: Boolean? = null,

    @Column(name = "risk_assessment")
    var riskAssessment: Boolean? = null,

    @Column(name = "link_test_baskets", columnDefinition = "TEXT")
    var linkTestBaskets: String? = null,

    @Column(name = "link_training_baskets", columnDefinition = "TEXT")
    var linkTrainingBaskets: String? = null,

    @Column(name = "link_validation_baskets", columnDefinition = "TEXT")
    var linkValidationBaskets: String? = null,

    @Column(name = "execution_aef")
    var executionAef: Boolean? = null,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "ekou", columnDefinition = "JSONB")
    var ekou: JsonNode? = null,

    @Column(name = "certificate_giga_period", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var certificateGigaPeriod: OffsetDateTime? = null,

    @Column(name = "degree_significance", length = 255)
    var degreeSignificance: String? = null

)

import com.fasterxml.jackson.databind.JsonNode
import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.Id
import jakarta.persistence.Table
import org.hibernate.annotations.JdbcTypeCode
import org.hibernate.type.SqlTypes
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Текущее актуальное состояние объекта управления EDAS.
 */
@Entity
@Table(name = "meta_control_object_state")
open class MetaControlObjectStateEntity(

    @Id
    @Column(name = "guid", nullable = false)
    var guid: UUID,

    @Column(name = "date_last_change", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateLastChange: OffsetDateTime,

    @Column(name = "received_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var receivedAt: OffsetDateTime,

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "raw_payload", nullable = false, columnDefinition = "JSONB")
    var rawPayload: JsonNode,

    @Column(name = "kafka_id")
    var kafkaId: Long? = null,

    @Column(name = "timestamp_column")
    var timestampColumn: Long? = null,

    @Column(name = "code", columnDefinition = "TEXT")
    var code: String? = null,

    @Column(name = "short_name", columnDefinition = "TEXT")
    var shortName: String? = null,

    @Column(name = "full_name", columnDefinition = "TEXT")
    var fullName: String? = null,

    @Column(name = "nickname", columnDefinition = "TEXT")
    var nickname: String? = null,

    @Column(name = "short_description", columnDefinition = "TEXT")
    var shortDescription: String? = null,

    @Column(name = "cloud_ready", columnDefinition = "TEXT")
    var cloudReady: String? = null,

    @Column(name = "platform_ready", columnDefinition = "TEXT")
    var platformReady: String? = null,

    @Column(name = "released_in_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInOperationDate: OffsetDateTime? = null,

    @Column(name = "service_desk_id", columnDefinition = "TEXT")
    var serviceDeskId: String? = null,

    @Column(name = "status", columnDefinition = "TEXT")
    var status: String? = null,

    @Column(name = "centralization_level", columnDefinition = "TEXT")
    var centralizationLevel: String? = null,

    @Column(name = "system_criticality", columnDefinition = "TEXT")
    var systemCriticality: String? = null,

    @Column(name = "criticality_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var criticalityDate: OffsetDateTime? = null,

    @Column(name = "criticality_link", columnDefinition = "TEXT")
    var criticalityLink: String? = null,

    @Column(name = "criticality_removal_basis", columnDefinition = "TEXT")
    var criticalityRemovalBasis: String? = null,

    @Column(name = "target_status", columnDefinition = "TEXT")
    var targetStatus: String? = null,

    @Column(name = "parent_id")
    var parentId: UUID? = null,

    @Column(name = "system_type", columnDefinition = "TEXT")
    var systemType: String? = null,

    @Column(name = "received_data_confidential_level", columnDefinition = "TEXT")
    var receivedDataConfidentialLevel: String? = null,

    @Column(name = "received_data_integrity_level", columnDefinition = "TEXT")
    var receivedDataIntegrityLevel: String? = null,

    @Column(name = "date_decommissioning", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateDecommissioning: OffsetDateTime? = null,

    @Column(name = "author_last_change", columnDefinition = "TEXT")
    var authorLastChange: String? = null,

    @Column(name = "location", columnDefinition = "TEXT")
    var location: String? = null,

    @Column(name = "department_owner", columnDefinition = "TEXT")
    var departmentOwner: String? = null,

    @Column(name = "department_owner_name", columnDefinition = "TEXT")
    var departmentOwnerName: String? = null,

    @Column(name = "department_owner_code", columnDefinition = "TEXT")
    var departmentOwnerCode: String? = null,

    @Column(name = "block_owner", columnDefinition = "TEXT")
    var blockOwner: String? = null,

    @Column(name = "block_owner_name", columnDefinition = "TEXT")
    var blockOwnerName: String? = null,

    @Column(name = "tribe_owner", columnDefinition = "TEXT")
    var tribeOwner: String? = null,

    @Column(name = "tribe_owner_name", columnDefinition = "TEXT")
    var tribeOwnerName: String? = null,

    @Column(name = "id_app", columnDefinition = "TEXT")
    var idApp: String? = null,

    @Column(name = "date_create", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateCreate: OffsetDateTime? = null,

    @Column(name = "author_create", columnDefinition = "TEXT")
    var authorCreate: String? = null,

    @Column(name = "date_planned_decommissioning", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var datePlannedDecommissioning: OffsetDateTime? = null,

    @Column(name = "released_in_pilot_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInPilotOperationDate: OffsetDateTime? = null,

    @Column(name = "released_in_production_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInProductionOperationDate: OffsetDateTime? = null,

    @Column(name = "released_in_archive_operation_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var releasedInArchiveOperationDate: OffsetDateTime? = null,

    @Column(name = "it_service")
    var itService: Boolean? = null,

    @Column(name = "is_out")
    var isOut: Boolean? = null,

    @Column(name = "transformation_strategy", columnDefinition = "TEXT")
    var transformationStrategy: String? = null,

    @Column(name = "target_status_new", columnDefinition = "TEXT")
    var targetStatusNew: String? = null,

    @Column(name = "technological_status", columnDefinition = "TEXT")
    var technologicalStatus: String? = null,

    @Column(name = "special_purposes", columnDefinition = "TEXT")
    var specialPurposes: String? = null,

    @Column(name = "number_arch_meeting", columnDefinition = "TEXT")
    var numberArchMeeting: String? = null,

    @Column(name = "date_arch_meeting", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateArchMeeting: OffsetDateTime? = null,

    @Column(name = "planned_category_kii", columnDefinition = "TEXT")
    var plannedCategoryKii: String? = null,

    @Column(name = "date_planned_category_kii", columnDefinition = "TEXT")
    var datePlannedCategoryKii: String? = null,

    @Column(name = "fact_category_kii", columnDefinition = "TEXT")
    var factCategoryKii: String? = null,

    @Column(name = "date_fact_category_kii", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateFactCategoryKii: OffsetDateTime? = null,

    @Column(name = "forbidden_arch_status")
    var forbiddenArchStatus: Boolean? = null,

    @Column(name = "forbidden_update")
    var forbiddenUpdate: Boolean? = null,

    @Column(name = "forbidden_update_date", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var forbiddenUpdateDate: OffsetDateTime? = null,

    @Column(name = "capability_guid", columnDefinition = "TEXT")
    var capabilityGuid: String? = null,

    @Column(name = "tag", columnDefinition = "TEXT")
    var tag: String? = null,

    @Column(name = "dictionary_platform_guid", columnDefinition = "TEXT")
    var dictionaryPlatformGuid: String? = null,

    @Column(name = "ecosystem_guid", columnDefinition = "TEXT")
    var ecosystemGuid: String? = null,

    @Column(name = "planning_date_complete_migration_l2p", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var planningDateCompleteMigrationL2p: OffsetDateTime? = null,

    @Column(name = "date_complete_migration_l2p", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var dateCompleteMigrationL2p: OffsetDateTime? = null,

    @Column(name = "functional_transformation", columnDefinition = "TEXT")
    var functionalTransformation: String? = null,

    @Column(name = "target_readiness_solution_guid", columnDefinition = "TEXT")
    var targetReadinessSolutionGuid: String? = null,

    @Column(name = "development_restrictions", columnDefinition = "TEXT")
    var developmentRestrictions: String? = null,

    @Column(name = "integration_component")
    var integrationComponent: Boolean? = null,

    @Column(name = "ck_classification_ids", columnDefinition = "TEXT")
    var ckClassificationIds: String? = null,

    @Column(name = "ck_optional_classification_ids", columnDefinition = "TEXT")
    var ckOptionalClassificationIds: String? = null,

    @Column(name = "responsible", columnDefinition = "TEXT")
    var responsible: String? = null,

    @Column(name = "contains_critical_data")
    var containsCriticalData: Boolean? = null,

    @Column(name = "need_approval_security_expert")
    var needApprovalSecurityExpert: Boolean? = null,

    @Column(name = "not_need_approval_security_expert_reason", columnDefinition = "TEXT")
    var notNeedApprovalSecurityExpertReason: String? = null,

    @Column(name = "ai_technologies")
    var aiTechnologies: Boolean? = null,

    @Column(name = "is_reusable")
    var isReusable: Boolean? = null,

    @Column(name = "outside_sbergile")
    var outsideSbergile: Boolean? = null,

    @Column(name = "release_name_trial", columnDefinition = "TEXT")
    var releaseNameTrial: String? = null,

    @Column(name = "release_url_trial", columnDefinition = "TEXT")
    var releaseUrlTrial: String? = null,

    @Column(name = "release_name_production", columnDefinition = "TEXT")
    var releaseNameProduction: String? = null,

    @Column(name = "release_url_production", columnDefinition = "TEXT")
    var releaseUrlProduction: String? = null,

    @Column(name = "creation_way", columnDefinition = "TEXT")
    var creationWay: String? = null,

    @Column(name = "update_method", columnDefinition = "TEXT")
    var updateMethod: String? = null,

    @Column(name = "creation_initiator", columnDefinition = "TEXT")
    var creationInitiator: String? = null,

    @Column(name = "author_creator", columnDefinition = "TEXT")
    var authorCreator: String? = null

)

import jakarta.persistence.Column
import jakarta.persistence.Embeddable
import java.io.Serializable

/**
 * Составной идентификатор значения справочника META НСИ.
 */
@Embeddable
data class MetaNsiValueId(

    @Column(name = "directory", nullable = false, length = 255)
    var directory: String = "",

    @Column(name = "value", nullable = false, length = 255)
    var value: String = ""

) : Serializable

import jakarta.persistence.Column
import jakarta.persistence.EmbeddedId
import jakarta.persistence.Entity
import jakarta.persistence.Table
import java.time.OffsetDateTime

/**
 * Актуальное значение справочника META НСИ.
 */
@Entity
@Table(name = "meta_nsi_value")
open class MetaNsiValueEntity(

    @EmbeddedId
    var id: MetaNsiValueId,

    @Column(name = "is_active", nullable = false)
    var isActive: Boolean,

    @Column(name = "updated_at", nullable = false, columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var updatedAt: OffsetDateTime,

    @Column(name = "name", length = 1000)
    var name: String? = null,

    @Column(name = "source_changed_at", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var sourceChangedAt: OffsetDateTime? = null

)

import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.EnumType
import jakarta.persistence.Enumerated
import jakarta.persistence.FetchType
import jakarta.persistence.JoinColumn
import jakarta.persistence.ManyToOne
import jakarta.persistence.PrePersist
import jakarta.persistence.PreUpdate
import jakarta.persistence.Table
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Связанный AI-объект инициативы.
 * Хранит КЭ и дополнительные сведения об агенте или LLM-решении.
 */
@Entity
@Table(name = "initiative_meta_ai_object")
open class InitiativeMetaAiObjectEntity(

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "initiative_id", referencedColumnName = "id", nullable = false)
    var initiative: AIAgentEntity? = null,

    @Column(name = "crossgoal", nullable = false, length = 255)
    var crossgoal: String,

    @Column(name = "name", length = 255)
    var name: String? = null,

    @Column(name = "is_agent")
    var isAgent: Boolean? = null,

    @Column(name = "gigausage", length = 255)
    var gigausage: String? = null,

    @Column(name = "meta_link", length = 255)
    var metaLink: String? = null,

    @Column(name = "ci_solution", columnDefinition = "VARCHAR")
    var ciSolution: String? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "source", nullable = false, length = 32)
    var source: InitiativeMetaAiObjectSource,

    @Column(name = "is_active", nullable = false)
    var isActive: Boolean = true,

    @Column(name = "created_by", columnDefinition = "VARCHAR")
    var createdBy: String? = null,

    @Column(name = "created_at", nullable = false, updatable = false)
    var createdAt: LocalDateTime? = null,

    @Column(name = "updated_by", columnDefinition = "VARCHAR")
    var updatedBy: String? = null,

    @Column(name = "updated_at")
    var updatedAt: LocalDateTime? = null,

    @Column(name = "meta_agent_guid")
    var metaAgentGuid: UUID? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "sync_status", nullable = false, length = 32)
    var syncStatus: InitiativeMetaAiObjectSyncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,

    @Column(name = "last_sync_at", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var lastSyncAt: OffsetDateTime? = null

) : BasicLongEntity() {

    @PrePersist
    fun onCreate() {
        createdAt = LocalDateTime.now()
    }

    @PreUpdate
    fun onUpdate() {
        updatedAt = LocalDateTime.now()
    }
}

import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.EnumType
import jakarta.persistence.Enumerated
import jakarta.persistence.FetchType
import jakarta.persistence.JoinColumn
import jakarta.persistence.ManyToOne
import jakarta.persistence.PrePersist
import jakarta.persistence.PreUpdate
import jakarta.persistence.Table
import java.time.LocalDateTime
import java.time.OffsetDateTime
import java.util.UUID

/**
 * Связанный AI-объект инициативы.
 * Хранит КЭ и дополнительные сведения об агенте или LLM-решении.
 */
@Entity
@Table(name = "initiative_meta_ai_object")
open class InitiativeMetaAiObjectEntity(

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "initiative_id", referencedColumnName = "id", nullable = false)
    var initiative: AIAgentEntity? = null,

    @Column(name = "crossgoal", nullable = false, length = 255)
    var crossgoal: String,

    @Column(name = "name", length = 255)
    var name: String? = null,

    @Column(name = "is_agent")
    var isAgent: Boolean? = null,

    @Column(name = "gigausage", length = 255)
    var gigausage: String? = null,

    @Column(name = "meta_link", length = 255)
    var metaLink: String? = null,

    @Column(name = "ci_solution", columnDefinition = "VARCHAR")
    var ciSolution: String? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "source", nullable = false, length = 32)
    var source: InitiativeMetaAiObjectSource,

    @Column(name = "is_active", nullable = false)
    var isActive: Boolean = true,

    @Column(name = "created_by", columnDefinition = "VARCHAR")
    var createdBy: String? = null,

    @Column(name = "created_at", nullable = false, updatable = false)
    var createdAt: LocalDateTime? = null,

    @Column(name = "updated_by", columnDefinition = "VARCHAR")
    var updatedBy: String? = null,

    @Column(name = "updated_at")
    var updatedAt: LocalDateTime? = null,

    @Column(name = "meta_agent_guid")
    var metaAgentGuid: UUID? = null,

    @Enumerated(EnumType.STRING)
    @Column(name = "sync_status", nullable = false, length = 32)
    var syncStatus: InitiativeMetaAiObjectSyncStatus = InitiativeMetaAiObjectSyncStatus.PENDING_SYNC,

    @Column(name = "last_sync_at", columnDefinition = "TIMESTAMP WITH TIME ZONE")
    var lastSyncAt: OffsetDateTime? = null

) : BasicLongEntity() {

    @PrePersist
    fun onCreate() {
        createdAt = LocalDateTime.now()
    }

    @PreUpdate
    fun onUpdate() {
        updatedAt = LocalDateTime.now()
    }
}

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository
import java.util.UUID

/**
 * Доступ к актуальным состояниям ИИ-агентов META.
 */
@Repository
interface MetaAiAgentStateRepository : JpaRepository<MetaAiAgentStateEntity, UUID> {

    /**
     * Возвращает ИИ-агентов META, связанных с указанным CROSSGOAL.
     */
    fun findAllByCrossgoal(crossgoal: String): List<MetaAiAgentStateEntity>

    /**
     * Возвращает ИИ-агентов META, связанных с указанным объектом управления EDAS.
     */
    fun findAllByModuleControlObjectId(moduleControlObjectId: UUID): List<MetaAiAgentStateEntity>
}

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository
import java.util.UUID

/**
 * Доступ к актуальным состояниям объектов управления EDAS.
 */
@Repository
interface MetaControlObjectStateRepository : JpaRepository<MetaControlObjectStateEntity, UUID> {

    /**
     * Возвращает объекты управления EDAS с указанным КЭ.
     */
    fun findAllByServiceDeskId(serviceDeskId: String): List<MetaControlObjectStateEntity>
}

import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository

/**
 * Доступ к актуальным значениям справочников META НСИ.
 */
@Repository
interface MetaNsiValueRepository : JpaRepository<MetaNsiValueEntity, MetaNsiValueId>


```
