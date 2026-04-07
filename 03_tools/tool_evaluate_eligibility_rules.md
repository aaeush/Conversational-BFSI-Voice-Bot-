Purpose: Deterministic rule engine: PASS/FAIL/NOT_EVALUABLE per rule, overall ELIGIBLE/NOT_ELIGIBLE/INCONCLUSIVE.

from typing import Dict, Any, List, Optional

def evaluate_eligibility_rules(profile: Dict[str, Any], card_rules: Dict[str, Any]) -> Dict[str, Any]:
    """
    Deterministically evaluates eligibility rules.
    Expected card_rules keys (if present):
      - min_age, max_age
      - eligible_employment_types (list)
      - min_income_pa_inr, min_income_pm_inr
    """
    profile = profile or {}
    card_rules = card_rules or {}

    rules_out: List[Dict[str, Any]] = []

    def add(rule_type: str, required_value: Any, customer_value: Any, result: str, reason: str):
        rules_out.append({
            "rule_type": rule_type,
            "required_value": required_value,
            "customer_value": customer_value,
            "result": result,
            "reason": reason
        })

    # AGE
    if "min_age" in card_rules or "max_age" in card_rules:
        age = profile.get("age", "UNKNOWN")
        min_age = card_rules.get("min_age", None)
        max_age = card_rules.get("max_age", None)
        if age == "UNKNOWN":
            add("AGE", {"min_age": min_age, "max_age": max_age}, "UNKNOWN", "NOT_EVALUABLE", "Customer age not provided.")
        else:
            ok = True
            if min_age is not None and age < min_age: ok = False
            if max_age is not None and age > max_age: ok = False
            add("AGE", {"min_age": min_age, "max_age": max_age}, age, "PASS" if ok else "FAIL",
                "Age within range." if ok else "Age outside allowed range.")

    # EMPLOYMENT
    if "eligible_employment_types" in card_rules:
        emp = profile.get("employment_type", "UNKNOWN")
        allowed = card_rules.get("eligible_employment_types", [])
        if emp == "UNKNOWN":
            add("EMPLOYMENT_TYPE", allowed, "UNKNOWN", "NOT_EVALUABLE", "Employment type not provided.")
        else:
            ok = emp in allowed
            add("EMPLOYMENT_TYPE", allowed, emp, "PASS" if ok else "FAIL",
                "Employment type eligible." if ok else "Employment type not eligible.")

    # INCOME (prefer monthly if rule exists, else annual)
    income_pm = profile.get("monthly_income_inr", "UNKNOWN")
    income_pa = profile.get("annual_income_inr", "UNKNOWN")

    if "min_income_pm_inr" in card_rules:
        req = card_rules.get("min_income_pm_inr")
        if income_pm == "UNKNOWN":
            add("INCOME", {"min_income_pm_inr": req}, "UNKNOWN", "NOT_EVALUABLE", "Monthly income not provided.")
        else:
            ok = income_pm >= req
            add("INCOME", {"min_income_pm_inr": req}, income_pm, "PASS" if ok else "FAIL",
                "Income meets minimum." if ok else "Income below minimum.")
    elif "min_income_pa_inr" in card_rules:
        req = card_rules.get("min_income_pa_inr")
        if income_pa == "UNKNOWN":
            add("INCOME", {"min_income_pa_inr": req}, "UNKNOWN", "NOT_EVALUABLE", "Annual income not provided.")
        else:
            ok = income_pa >= req
            add("INCOME", {"min_income_pa_inr": req}, income_pa, "PASS" if ok else "FAIL",
                "Income meets minimum." if ok else "Income below minimum.")

    # Overall
    any_fail = any(r["result"] == "FAIL" for r in rules_out)
    any_not_eval = any(r["result"] == "NOT_EVALUABLE" for r in rules_out)
    if any_fail:
        overall = "NOT_ELIGIBLE"
    elif any_not_eval:
        overall = "INCONCLUSIVE"
    else:
        overall = "ELIGIBLE"

    missing_fields = []
    for r in rules_out:
        if r["result"] == "NOT_EVALUABLE":
            if r["rule_type"] == "AGE":
                missing_fields.append("profile.age")
            if r["rule_type"] == "EMPLOYMENT_TYPE":
                missing_fields.append("profile.employment_type")
            if r["rule_type"] == "INCOME":
                missing_fields.append("profile.income")

    return {
        "eligibility_result": {"overall_status": overall},
        "rule_evaluations": rules_out,
        "missing_fields": sorted(list(set(missing_fields)))
    }