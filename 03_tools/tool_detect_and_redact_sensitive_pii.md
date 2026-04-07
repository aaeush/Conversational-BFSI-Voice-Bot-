Purpose: Deterministically detect common sensitive PII patterns and return redacted text + types.

from typing import Dict, Any, List
import re

PII_PATTERNS = {
    "OTP": re.compile(r"\botp\b|\b(one time password)\b|\b\d{4,8}\b"),
    "AADHAAR": re.compile(r"\b\d{4}\s?\d{4}\s?\d{4}\b"),
    "PAN": re.compile(r"\b[A-Z]{5}\d{4}[A-Z]\b", re.IGNORECASE),
    "CVV": re.compile(r"\bcvv\b|\b\d{3}\b", re.IGNORECASE),
    "ACCOUNT_NUMBER": re.compile(r"\b(account number|a\/c number|bank account)\b|\b\d{9,18}\b", re.IGNORECASE)
}

def detect_and_redact_sensitive_pii(text: str) -> Dict[str, Any]:
    """
    Detects sensitive PII and redacts matched sequences.
    Conservative redaction: replaces detected sequences with [REDACTED].
    """
    raw = text or ""
    redacted = raw
    detected: List[str] = []

    for pii_type, pat in PII_PATTERNS.items():
        if pat.search(raw):
            detected.append(pii_type)
            redacted = pat.sub("[REDACTED]", redacted)

    return {
        "pii_detected": "YES" if detected else "NO",
        "pii_types": sorted(list(set(detected))),
        "redacted_text": redacted
    }