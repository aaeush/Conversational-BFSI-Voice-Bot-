Purpose: Rule-based extraction of profile slots (employment, income, age, city, goals) from user text + fixed mappings.

from typing import Dict, Any, List, Optional
import re

EMPLOYMENT_MAP = {
    "SALARIED": ["salaried", "job", "employee", "working", "corporate"],
    "SELF_EMPLOYED": ["self employed", "business", "freelance", "consultant", "entrepreneur"],
    "STUDENT": ["student", "college", "university"],
    "RETIRED": ["retired", "pension"],
    "HOMEMAKER": ["homemaker", "housewife", "house husband"],
    "UNEMPLOYED": ["unemployed", "between jobs", "not working"]
}

GOAL_MAP = {
    "CASHBACK": ["cashback", "cash back"],
    "TRAVEL": ["travel", "flights", "hotels", "miles"],
    "REWARDS": ["rewards", "reward points", "points"],
    "LOUNGE": ["lounge", "airport lounge"],
    "LOW_FEE": ["no fee", "zero fee", "low fee", "avoid annual fee"],
    "EMI": ["emi", "installments"],
    "BUILD_CREDIT": ["build credit", "credit history", "cibil", "score"]
}

FEE_SENS_MAP = {
    "HIGH": ["no fee", "zero fee", "avoid annual fee", "free"],
    "LOW": ["ok with fee", "fine with annual fee", "doesn't matter"],
}

INCOME_PATTERNS = [
    # e.g., 1.2L per month, 120k monthly, 15 lakh per annum
    (re.compile(r"(?P<num>\d+(\.\d+)?)\s*(l|lac|lakh)\s*(per month|monthly|pm)\b"), "MONTHLY_LAKH"),
    (re.compile(r"(?P<num>\d+(\.\d+)?)\s*(l|lac|lakh)\s*(per year|annually|pa|per annum)\b"), "ANNUAL_LAKH"),
    (re.compile(r"\brs\s*(?P<num>\d{4,8})\s*(per month|monthly|pm)\b"), "MONTHLY_INT"),
    (re.compile(r"\brs\s*(?P<num>\d{5,9})\s*(per year|annually|pa|per annum)\b"), "ANNUAL_INT"),
]

AGE_PATTERN = re.compile(r"\b(age\s*[:\-]?\s*)?(?P<age>\d{2})\b")

def _first_enum_match(text: str, mapping: Dict[str, List[str]], default: str="UNKNOWN") -> str:
    for k, kws in mapping.items():
        for kw in kws:
            if kw in text:
                return k
    return default

def extract_profile_slots_deterministic(user_text: str) -> Dict[str, Any]:
    """
    Extracts profile-related slots deterministically from user text.
    """
    t = (user_text or "").lower()

    employment_type = _first_enum_match(t, EMPLOYMENT_MAP)
    primary_goal = _first_enum_match(t, GOAL_MAP)
    fee_sensitivity = _first_enum_match(t, FEE_SENS_MAP)

    monthly_income_inr: Optional[int] = None
    annual_income_inr: Optional[int] = None

    for pat, kind in INCOME_PATTERNS:
        m = pat.search(t.replace("₹", "rs "))
        if not m:
            continue
        num = float(m.group("num"))
        if kind == "MONTHLY_LAKH":
            monthly_income_inr = int(num * 100000)
        elif kind == "ANNUAL_LAKH":
            annual_income_inr = int(num * 100000)
        elif kind == "MONTHLY_INT":
            monthly_income_inr = int(num)
        elif kind == "ANNUAL_INT":
            annual_income_inr = int(num)
        break

    age = None
    m_age = AGE_PATTERN.search(t)
    if m_age:
        a = int(m_age.group("age"))
        # heuristic: accept plausible adult age only
        if 18 <= a <= 75:
            age = a

    # City: keep simple (you can replace with City Agent later)
    city = "UNKNOWN"
    m_city = re.search(r"\b(in|from|live in|based in)\s+([a-z ]{3,25})\b", t)
    if m_city:
        cand = m_city.group(2).strip()
        city = " ".join([w.capitalize() for w in cand.split()[:3]])

    extracted = {
        "employment_type": employment_type,
        "primary_goal": primary_goal,
        "fee_sensitivity": fee_sensitivity,
        "monthly_income_inr": monthly_income_inr if monthly_income_inr is not None else "UNKNOWN",
        "annual_income_inr": annual_income_inr if annual_income_inr is not None else "UNKNOWN",
        "age": age if age is not None else "UNKNOWN",
        "city": city
    }

    evidence = []
    for k, v in extracted.items():
        if v != "UNKNOWN":
            evidence.append({"field": k, "value_used": v, "supporting_text": user_text})

    return {"extracted": extracted, "evidence": evidence}