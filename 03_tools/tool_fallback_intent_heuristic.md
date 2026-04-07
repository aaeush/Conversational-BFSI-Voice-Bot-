Purpose: Deterministically classify “unknown / ambiguous / out-of-scope” and propose supported intent hints using keyword rules + confidence scoring.

from typing import Dict, Any, List, Tuple
import re

SUPPORTED_INTENTS = [
    "CHECK_ELIGIBILITY",
    "KNOW_CARD_FEATURES",
    "START_APPLICATION",
    "CHECK_APPLICATION_STATUS",
    "COMPARE_CARDS",
    "OBJECTION_HANDLING"
]

INTENT_KEYWORDS = {
    "CHECK_ELIGIBILITY": ["eligible", "eligibility", "qualify", "can i get", "income requirement", "age requirement"],
    "KNOW_CARD_FEATURES": ["annual fee", "joining fee", "reward", "cashback", "lounge", "forex", "markup", "interest rate", "late fee"],
    "START_APPLICATION": ["apply", "application", "sign up", "proceed", "register", "submit"],
    "CHECK_APPLICATION_STATUS": ["status", "tracking", "track", "update on my application", "where is my application"],
    "COMPARE_CARDS": ["compare", "difference", "vs", "versus", "better than"],
    "OBJECTION_HANDLING": ["too expensive", "fee is high", "scam", "don't trust", "why should i", "not worth", "too much paperwork"]
}

LOW_SIGNAL_PATTERNS = [
    r"^\s*(ok|okay|hmm|hm|yes|no|fine|k)\s*$",
    r"^\s*(\.+|\?+|!+)\s*$"
]

def fallback_intent_heuristic(user_text: str) -> Dict[str, Any]:
    """
    Deterministically estimates whether the input is UNKNOWN/AMBIGUOUS/OUT_OF_SCOPE and suggests supported intent hints.
    Returns JSON-ready dict.
    """
    text = (user_text or "").strip().lower()

    if not text:
        return {
            "intent_status": "UNKNOWN",
            "observed_issue": "LOW_SIGNAL",
            "supported_intent_hints": SUPPORTED_INTENTS,
            "confidence": 0.0
        }

    for pat in LOW_SIGNAL_PATTERNS:
        if re.match(pat, text):
            return {
                "intent_status": "UNKNOWN",
                "observed_issue": "LOW_SIGNAL",
                "supported_intent_hints": SUPPORTED_INTENTS,
                "confidence": 0.2
            }

    # Keyword scoring
    scores: List[Tuple[str, int]] = []
    for intent, kws in INTENT_KEYWORDS.items():
        score = sum(1 for kw in kws if kw in text)
        if score > 0:
            scores.append((intent, score))

    scores.sort(key=lambda x: x[1], reverse=True)

    if not scores:
        return {
            "intent_status": "UNKNOWN",
            "observed_issue": "UNRECOGNIZED_REQUEST",
            "supported_intent_hints": SUPPORTED_INTENTS,
            "confidence": 0.3
        }

    top_intent, top_score = scores[0]
    # Ambiguity if close scores
    if len(scores) > 1 and scores[1][1] == top_score:
        return {
            "intent_status": "AMBIGUOUS",
            "observed_issue": "MULTIPLE_POSSIBLE_INTENTS",
            "supported_intent_hints": [x[0] for x in scores[:3]],
            "confidence": 0.55
        }

    return {
        "intent_status": "AMBIGUOUS" if top_score == 1 else "UNKNOWN",
        "observed_issue": "MULTIPLE_POSSIBLE_INTENTS" if top_score == 1 else "UNRECOGNIZED_REQUEST",
        "supported_intent_hints": [top_intent] + [x[0] for x in scores[1:3]],
        "confidence": 0.7 if top_score >= 2 else 0.5
    }