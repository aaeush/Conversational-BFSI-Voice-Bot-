Purpose: Deterministically merge new extracted profile slots into existing profile with conflict tracking.

from typing import Dict, Any, List

def merge_profile_with_conflicts(existing_profile: Dict[str, Any], new_profile: Dict[str, Any]) -> Dict[str, Any]:
    """
    Merges new_profile into existing_profile.
    - UNKNOWN does not overwrite known values.
    - Conflicts are recorded and latest value is used.
    """
    existing_profile = existing_profile or {}
    new_profile = new_profile or {}

    merged = dict(existing_profile)
    conflicts: List[Dict[str, Any]] = []

    for k, v in new_profile.items():
        if v == "UNKNOWN" or v is None:
            continue
        prev = merged.get(k, "UNKNOWN")
        if prev != "UNKNOWN" and prev != v:
            conflicts.append({
                "field": k,
                "previous_value": prev,
                "new_value": v,
                "resolution": "USED_LATEST"
            })
        merged[k] = v

    return {"merged_profile": merged, "conflicts": conflicts}