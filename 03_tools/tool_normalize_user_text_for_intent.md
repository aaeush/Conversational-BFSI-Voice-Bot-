Purpose: Normalize ASR-ish text (spacing, punctuation, common variants) to improve deterministic routing.

from typing import Dict, Any
import re

def normalize_user_text_for_intent(user_text: str) -> Dict[str, Any]:
    """
    Normalizes text for deterministic keyword matching:
    - lowercasing
    - collapse whitespace
    - normalize common variants (rupees/rs/₹)
    """
    raw = user_text or ""
    t = raw.lower()
    t = t.replace("rupees", "rs").replace("inr", "rs").replace("₹", "rs ")
    t = re.sub(r"[^a-z0-9\s@.\-+]", " ", t)  # keep email chars
    t = re.sub(r"\s+", " ", t).strip()
    return {"normalized_text": t, "original_text": raw}