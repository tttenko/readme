```java

private val scenarios = mapOf(
    "ai-agent" to Scenario(
        source = "ai-agent",
        expected = mapOf(
            "id" to AGENT,
            "crossgoal" to "CROSSGOAL-25241",
            "module_control_object_id" to MODULE,
            "status" to AGENT_STATUS,
            "criticality" to CRITICALITY
        )
    ),

    "edas" to Scenario(
        source = "edas",
        expected = mapOf(
            "guid" to MODULE,
            "service_desk_id" to "CI14836957",
            "status" to EDAS_STATUS
        )
    ),

    "nsi-agent-status" to nsi(
        "ai_agent_status",
        AGENT_STATUS,
        "DESIGN"
    ),

    "nsi-edas-status" to nsi(
        "as_status_type",
        EDAS_STATUS,
        "EXPLOIT"
    ),

    "nsi-criticality" to nsi(
        "as_criticality_type",
        CRITICALITY,
        "BUSINESS_CRITICAL"
    )
)

```
