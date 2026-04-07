Purpose: Deterministically match user-mentioned card names to catalog using normalization + simple similarity (no ML).

from typing import Dict, Any, List, Tuple
from langchain.tools import tool
from pydantic import BaseModel
from langchain.document_loaders import PyPDFLoader
from langchain_openai import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage
import json
import re


# =========================================================
# GLOBAL CATALOG CACHE (LOADED ONCE)
# =========================================================

PRODUCT_CATALOG: List[Dict[str, Any]] = []


# =========================================================
# ONE-TIME PDF INGESTION (CALL AT STARTUP)
# =========================================================

CATALOG_EXTRACTION_SYSTEM_PROMPT = """
You are a structured financial data extraction engine.

Extract ALL credit card products from the provided catalog text.

Return STRICT JSON only.
No markdown.
No explanations.
No extra text.

Return format:

[
  {
    "card_id": "",
    "card_name": "",
    "issuing_bank": "",
    "card_network": "",
    "card_category": "",
    "card_type": "",
    "joining_fee": "",
    "annual_fee": "",
    "annual_fee_waiver_condition": "",
    "interest_rate_pa": "",
    "interest_free_period": "",
    "late_payment_fee": "",
    "foreign_currency_markup_fee": "",
    "minimum_income_requirement": "",
    "eligible_employment_types": "",
    "age_eligibility": "",
    "credit_limit_range": "",
    "reward_type": "",
    "reward_rate": "",
    "welcome_bonus": "",
    "fuel_surcharge_waiver": "",
    "lounge_access": "",
    "international_lounge_access": "",
    "emi_conversion_facility": "",
    "emi_interest_rate": "",
    "travel_insurance": "",
    "concierge_services": "",
    "contactless_payments": "",
    "add_on_cards": "",
    "statement_generation_cycle": ""
  }
]
"""


def initialize_product_catalog(pdf_path: str):
    """
    Run ONCE at application startup.
    Loads and caches structured catalog into memory.
    """
    global PRODUCT_CATALOG

    loader = PyPDFLoader(pdf_path)
    documents = loader.load()
    full_text = "\n\n".join([doc.page_content for doc in documents])

    llm = ChatOpenAI(temperature=0, model="gpt-4o-mini")

    response = llm.invoke([
        SystemMessage(content=CATALOG_EXTRACTION_SYSTEM_PROMPT),
        HumanMessage(content=full_text)
    ])

    PRODUCT_CATALOG = json.loads(response.content.strip())


# =========================================================
# HELPER UTILITIES
# =========================================================

def _norm(s: str) -> str:
    s = (s or "").lower()
    s = re.sub(r"[^a-z0-9\s]", " ", s)
    s = re.sub(r"\s+", " ", s).strip()
    return s


def _tokens(s: str) -> List[str]:
    return _norm(s).split()


def _token_jaccard(a: str, b: str) -> float:
    ta, tb = set(_tokens(a)), set(_tokens(b))
    if not ta or not tb:
        return 0.0
    return len(ta & tb) / len(ta | tb)


def _intent_boost(qn: str, st: str) -> float:
    boost = 0.0
    intents = [
        ("rewards", 0.15),
        ("travel", 0.15),
        ("premium", 0.15),
        ("cashback", 0.15),
        ("lounge", 0.10),
        ("fuel", 0.10),
        ("forex", 0.10),
    ]
    for token, val in intents:
        if token in qn and token in st:
            boost += val
    return boost


def _card_search_text(card: Dict[str, Any]) -> str:
    return _norm(
        " ".join([
            str(card.get("card_id", "")),
            str(card.get("card_name", "")),
            str(card.get("card_category", "")),
            str(card.get("reward_type", "")),
            str(card.get("reward_rate", "")),
            str(card.get("lounge_access", "")),
        ])
    )


def _find_card(identifier: str) -> Dict[str, Any]:
    identifier = identifier.strip().lower()
    for card in PRODUCT_CATALOG:
        if identifier == str(card.get("card_id", "")).lower():
            return card
        if identifier == str(card.get("card_name", "")).lower():
            return card
    return {}


# =========================================================
# TOOL 1: MATCHER (LIGHTWEIGHT)
# =========================================================

class CatalogMatcherInput(BaseModel):
    user_query: str
    top_k: int = 3


@tool(args_schema=CatalogMatcherInput)
def catalog_card_matcher(user_query: str, top_k: int = 3) -> Dict[str, Any]:
    try:
        if not PRODUCT_CATALOG:
            return {
                "status": "ERROR",
                "error_code": "CATALOG_NOT_INITIALIZED",
                "matches_found": False,
                "matches": []
            }

        qn = _norm(user_query)
        scored: List[Tuple[float, Dict[str, Any]]] = []

        for card in PRODUCT_CATALOG:
            st = _card_search_text(card)
            score = _token_jaccard(qn, st) + _intent_boost(qn, st)
            if score > 0:
                scored.append((score, card))

        scored.sort(key=lambda x: x[0], reverse=True)

        matches = [
            {
                "card_id": c.get("card_id"),
                "card_name": c.get("card_name"),
                "card_category": c.get("card_category"),
                "reward_type": c.get("reward_type"),
                "reward_rate": c.get("reward_rate"),
                "annual_fee": c.get("annual_fee"),
                "joining_fee": c.get("joining_fee"),
                "lounge_access": c.get("lounge_access"),
                "foreign_currency_markup_fee": c.get("foreign_currency_markup_fee"),
            }
            for _, c in scored[:top_k]
        ]

        return {
            "status": "OK",
            "error_code": "",
            "matches_found": bool(matches),
            "matches": matches
        }

    except Exception as e:
        return {
            "status": "ERROR",
            "error_code": str(e),
            "matches_found": False,
            "matches": []
        }


# =========================================================
# TOOL 2: COMPARISON (LIGHTWEIGHT)
# =========================================================

class CardComparisonInput(BaseModel):
    card_id_1: str
    card_id_2: str


@tool(args_schema=CardComparisonInput)
def build_card_comparison_matrix(card_id_1: str, card_id_2: str) -> Dict[str, Any]:
    try:
        if not PRODUCT_CATALOG:
            return {
                "status": "ERROR",
                "error_code": "CATALOG_NOT_INITIALIZED",
                "cards_compared": [],
                "attributes": []
            }

        card_a = _find_card(card_id_1)
        card_b = _find_card(card_id_2)

        if not card_a or not card_b:
            return {
                "status": "ERROR",
                "error_code": "CARD_NOT_FOUND",
                "cards_compared": [],
                "attributes": []
            }

        fields = [
            "annual_fee",
            "joining_fee",
            "reward_rate",
            "lounge_access",
            "foreign_currency_markup_fee",
        ]

        differences = []

        for f in fields:
            if card_a.get(f) != card_b.get(f):
                differences.append({
                    "attribute": f,
                    "card_1": card_a.get(f),
                    "card_2": card_b.get(f)
                })

        return {
            "status": "OK",
            "error_code": "",
            "cards_compared": [
                card_a.get("card_name"),
                card_b.get("card_name")
            ],
            "attributes": differences
        }

    except Exception as e:
        return {
            "status": "ERROR",
            "error_code": str(e),
            "cards_compared": [],
            "attributes": []
        }

try:
    initialize_product_catalog("Credit Card Product Knowledge Base.pdf")
    print(f"Catalog initialized with {len(PRODUCT_CATALOG)} cards.")
except Exception as e:
    print("Catalog initialization failed:", e)