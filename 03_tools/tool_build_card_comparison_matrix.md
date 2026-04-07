Purpose: Deterministically compare two cards across a fixed field list and return differences.

from typing import Dict, Any, List, Tuple
from langchain.tools import tool
from pydantic import BaseModel


# ==========================================
# Shared Comparison Fields
# ==========================================

COMPARE_FIELDS: List[Tuple[str, str]] = [
    ("annual_fee", "annual_fee"),
    ("joining_fee", "joining_fee"),
    ("reward_rate", "reward_rate"),
    ("reward_type", "reward_type"),
    ("lounge_access", "lounge_access"),
    ("foreign_currency_markup_fee", "foreign_currency_markup_fee"),
]


# ==========================================
# Helper: Safe Card Lookup
# ==========================================

def _find_card_by_id_or_name(
    identifier: str,
    catalog: List[Dict[str, Any]]
) -> Dict[str, Any]:
    if not identifier:
        return {}

    identifier = identifier.strip().lower()

    for card in catalog:
        if not isinstance(card, dict):
            continue

        card_id = str(card.get("card_id", "")).lower()
        card_name = str(card.get("card_name", "")).lower()

        if identifier == card_id or identifier == card_name:
            return card

    return {}


# ==========================================
# TOOL 1: Catalog Matcher (unchanged logic)
# ==========================================

class CatalogMatcherInput(BaseModel):
    query: str
    product_catalog: List[Dict[str, Any]]
    top_k: int = 3


@tool(args_schema=CatalogMatcherInput)
def catalog_card_matcher(
    query: str,
    product_catalog: List[Dict[str, Any]],
    top_k: int = 3
) -> Dict[str, Any]:
    try:
        if not isinstance(product_catalog, list) or not product_catalog:
            return {
                "status": "ERROR",
                "matches_found": False,
                "matches": [],
                "error_code": "CATALOG_INVALID"
            }

        query_lower = query.lower()
        matches = []

        for card in product_catalog:
            name = str(card.get("card_name", "")).lower()
            category = str(card.get("card_category", "")).lower()

            if query_lower in name or query_lower in category:
                matches.append(card)

        return {
            "status": "OK",
            "matches_found": bool(matches),
            "matches": matches[:top_k],
            "error_code": ""
        }

    except Exception as e:
        return {
            "status": "ERROR",
            "matches_found": False,
            "matches": [],
            "error_code": f"{type(e).__name__}: {str(e)}"
        }


# ==========================================
# TOOL 2: Comparison Tool (FIXED VERSION)
# ==========================================

class CardComparisonInput(BaseModel):
    card_id_1: str
    card_id_2: str
    product_catalog: List[Dict[str, Any]]


@tool(args_schema=CardComparisonInput)
def build_card_comparison_matrix(
    card_id_1: str,
    card_id_2: str,
    product_catalog: List[Dict[str, Any]]
) -> Dict[str, Any]:
    """
    Compares two cards by ID or name.
    Looks up cards internally from product_catalog.
    """

    try:
        if not isinstance(product_catalog, list) or not product_catalog:
            return {
                "status": "ERROR",
                "error_code": "CATALOG_INVALID",
                "cards_compared": [],
                "attributes": []
            }

        card_a = _find_card_by_id_or_name(card_id_1, product_catalog)
        card_b = _find_card_by_id_or_name(card_id_2, product_catalog)

        if not card_a:
            return {
                "status": "ERROR",
                "error_code": "CARD_1_NOT_FOUND",
                "cards_compared": [],
                "attributes": []
            }

        if not card_b:
            return {
                "status": "ERROR",
                "error_code": "CARD_2_NOT_FOUND",
                "cards_compared": [],
                "attributes": []
            }

        differences = []

        for field_name, key in COMPARE_FIELDS:
            val_a = card_a.get(key, "UNKNOWN")
            val_b = card_b.get(key, "UNKNOWN")

            if val_a != val_b:
                differences.append({
                    "attribute": field_name,
                    "card_1": val_a,
                    "card_2": val_b
                })

        return {
            "status": "OK",
            "error_code": "",
            "cards_compared": [
                card_a.get("card_name", "UNKNOWN"),
                card_b.get("card_name", "UNKNOWN")
            ],
            "attributes": differences
        }

    except Exception as e:
        return {
            "status": "ERROR",
            "error_code": f"{type(e).__name__}: {str(e)}",
            "cards_compared": [],
            "attributes": []
        }