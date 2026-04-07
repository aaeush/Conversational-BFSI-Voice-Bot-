Purpose: Deterministically map user text to objection type + severity.

from typing import Dict, Any
import re

OBJECTION_KEYWORDS = {
    "FEES_AND_CHARGES": ["fee", "charges", "expensive", "costly", "markup", "interest", "late fee"],
    "ELIGIBILITY_CONCERN": ["eligible", "approve", "approval", "rejected", "cibil", "score", "income too low"],
    "TRUST_AND_SECURITY": ["scam", "fraud", "trust", "safe", "legit"],
    "PRIVACY_AND_CONSENT": ["privacy", "data", "share number", "share email", "don't share", "stop"],
    "TIME_AND_HASSLE": ["too much", "paperwork", "documents", "time", "hassle", "long process"],
    "VALUE_AND_RELEVANCE": ["not worth", "no benefit", "why do i need", "useless"],
    "COMPETITOR_COMPARISON": ["other bank", "competitor", "better than", "vs", "versus"],
    "BAD_PAST_EXPERIENCE": ["last time", "previous", "bad experience", "misled"]
}

HIGH_SEVERITY = ["stop", "don't call", "scam", "fraud", "report", "complaint"]
MED_SEVERITY = ["don't trust", "not worth", "too expensive", "too much paperwork"]

def classify_objection_keyword_rules(user_text: str) -> Dict[str, Any]:
    t = (user_text or "").lower().strip()
    if not t:
        return {"user_intent_is_objection": "NO", "objection_type": "NOT_AN_OBJECTION", "severity": "LOW"}

    # detect type
    best_type = "OTHER_OBJECTION"
    best_score = 0
    for k, kws in OBJECTION_KEYWORDS.items():
        score = sum(1 for kw in kws if kw in t)
        if score > best_score:
            best_score = score
            best_type = k

    if best_score == 0:
        return {"user_intent_is_objection": "NO", "objection_type": "NOT_AN_OBJECTION", "severity": "LOW"}

    # severity
    sev = "LOW"
    if any(x in t for x in HIGH_SEVERITY):
        sev = "HIGH"
    elif any(x in t for x in MED_SEVERITY):
        sev = "MEDIUM"

    return {"user_intent_is_objection": "YES", "objection_type": best_type, "severity": sev}