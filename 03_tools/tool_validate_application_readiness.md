Purpose: Deterministically check required fields + consent to mark READY/NOT_READY and list missing fields.

from typing import Dict, Any, List

REQUIRED_FIELDS = [
    "customer_name",
    "mobile_number",
    "selected_card_name",
    "employment_type",
    "consent_provided"
]

def validate_application_readiness(application_data: Dict[str, Any]) -> Dict[str, Any]:
    """
    Validates readiness for next step. Income requires either monthly or annual.
    Consent must be YES.
    """
    app = application_data or {}
    missing: List[str] = []

    for f in REQUIRED_FIELDS:
        v = app.get(f, "UNKNOWN")
        if v in (None, "", "UNKNOWN"):
            missing.append(f)

    # Income condition
    mi = app.get("monthly_income_inr", "UNKNOWN")
    ai = app.get("annual_income_inr", "UNKNOWN")
    if mi in ("UNKNOWN", None, "") and ai in ("UNKNOWN", None, ""):
        missing.append("income (monthly_income_inr or annual_income_inr)")

    # Consent
    consent = app.get("consent_provided", "NO")
    if consent != "YES":
        if "consent_provided" not in missing:
            missing.append("consent_provided")

    readiness = "READY" if len(missing) == 0 else "NOT_READY"
    return {"application_readiness": readiness, "missing_fields": missing}