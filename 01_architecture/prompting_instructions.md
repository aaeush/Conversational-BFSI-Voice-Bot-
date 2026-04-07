A. Modular Prompt Engineering Guidelines
1) Make every node prompt a “contract”, not a description

A deterministic node prompt reads like:

What you are (role)

What you do (responsibilities)

What you must never do (hard scope boundaries)

What you output (JSON contract + enums)

How you decide (simple rule ordering + gates)

How you call/interpret tools (treat tool output as authoritative)

How you recover (clarifications, fallback routing)

How you behave (tone + forbidden language)

2) Keep a strict ordering: gates → extraction → decision → output

In every node prompt, force this deterministic order:

Safety gates (PII, opt-out, abuse)

Scope check (in-scope vs out-of-scope)

Tool usage (if relevant)

Slot extraction / evaluation (bounded)

Decision rules (enum outputs)

Questions (only if required)

Return JSON only

3) Use enums everywhere; never allow “free-form states”

Any boolean-ish or categorical state must be an enum:

status: SUCCESS | PARTIAL | NEEDS_CLARIFICATION | FAIL

next_action: HANDOFF_TO_X | WAIT_FOR_USER_INPUT | END

confidence: HIGH | MEDIUM | LOW
This stops schema drift as you scale.

4) Separate “global invariants” from “node-specific” rules

Keep a Base Policy Header (you already have it) + a Node Body.
This reduces duplication and makes edits consistent.

5) Embed “behavior anchors” as micro-examples

2–4 tiny examples are enough. They:

reduce prompt ambiguity

lock the node to its intended behavior under edge cases

6) Treat tool output as truth (never override)

Explicitly say:

“Tool output is authoritative.”

“If tool returns UNKNOWN/NO_MATCH, do not guess.”

