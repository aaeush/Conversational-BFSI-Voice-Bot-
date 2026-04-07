Purpose: Deterministically choose response strategy enum given objection type + severity.

from typing import Dict, Any

STRATEGY_MAP = {
    "FEES_AND_CHARGES": "EXPLAIN_CHARGES_TRANSPARENTLY",
    "ELIGIBILITY_CONCERN": "CLARIFY_AND_CONFIRM",
    "TRUST_AND_SECURITY": "BUILD_TRUST_WITH_PROCESS",
    "PRIVACY_AND_CONSENT": "RESPECT_BOUNDARY_AND_OFFER_EXIT",
    "TIME_AND_HASSLE": "REDUCE_FRICTION_WITH_STEPS",
    "VALUE_AND_RELEVANCE": "EMPATHIZE_AND_REFRAME_VALUE",
    "COMPETITOR_COMPARISON": "COMPARE_FACTUALLY",
    "BAD_PAST_EXPERIENCE": "EMPATHIZE_AND_REFRAME_VALUE",
    "OTHER_OBJECTION": "CLARIFY_AND_CONFIRM",
    "NOT_AN_OBJECTION": "ROUTE_OUT_OF_SCOPE"
}

def select_response_strategy_rules(objection_type: str, severity: str) -> Dict[str, Any]:
    ot = objection_type or "OTHER_OBJECTION"
    sev = severity or "LOW"
    strategy = STRATEGY_MAP.get(ot, "CLARIFY_AND_CONFIRM")

    escalate = "NO"
    if sev == "HIGH":
        escalate = "YES"
        # still keep strategy but flag escalation
        if ot in ("TRUST_AND_SECURITY", "PRIVACY_AND_CONSENT"):
            strategy = "ESCALATE_TO_HUMAN"

    return {"strategy": strategy, "escalate": escalate}