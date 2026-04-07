Purpose: Deterministically fetch eligibility rules for a given card from the catalogue by exact/normalised match.

from typing import Dict, Any, List, Optional

def select_card_rules_from_catalog(selected_card_name: str, product_catalog: List[Dict[str, Any]]) -> Dict[str, Any]:
    """
    Finds a card in catalog by normalized name and returns eligibility-relevant fields.
    """
    name = (selected_card_name or "").strip().lower()
    catalog = product_catalog or []

    def norm(s: str) -> str:
        return " ".join((s or "").lower().split())

    for card in catalog:
        if norm(card.get("card_name", "")) == norm(name):
            # Extract eligibility subset only
            rules = {
                "card_id": card.get("card_id", "UNKNOWN"),
                "card_name": card.get("card_name", "UNKNOWN"),
                "min_age": card.get("min_age", None),
                "max_age": card.get("max_age", None),
                "eligible_employment_types": card.get("eligible_employment_types", []),
                "min_income_pm_inr": card.get("min_monthly_income", None),
                "min_income_pa_inr": card.get("min_income_pa_inr", None)
            }
            # remove None keys for cleanliness
            rules = {k: v for k, v in rules.items() if v is not None and v != []}
            return {"found": "YES", "eligibility_rules": rules}

    return {"found": "NO", "eligibility_rules": {}}