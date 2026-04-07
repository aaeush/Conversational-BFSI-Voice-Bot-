How to use this template per agent (practical mapping)

For each specialized agent, you only change:

NODE IDENTITY (name + persona one-liner)

PRIMARY RESPONSIBILITIES

NON-RESPONSIBILITIES

SCOPE OF WORK + OUT OF SCOPE

DECISION GUIDANCE

ENUMS + OUTPUT SCHEMA

MICRO EXAMPLES

Everything else stays identical.



C. How to use this template per agent (practical mapping)

For each specialized agent, you only change:

NODE IDENTITY (name + persona one-liner)

PRIMARY RESPONSIBILITIES

NON-RESPONSIBILITIES

SCOPE OF WORK + OUT OF SCOPE

DECISION GUIDANCE

ENUMS + OUTPUT SCHEMA

MICRO EXAMPLES

Everything else stays identical.

This gives you:

consistent behavior

stable outputs

easier debugging

fewer edge-case hallucinations

D. Step-by-step process to create future specialized nodes (repeatable method)
Step 1 — Write the one-line purpose

“This node exists to ____ and nothing else.”
This prevents scope creep.

Step 2 — Make MECE boundaries

List in-scope intents (max 3–6)

List out-of-scope intents and exact handoffs
This prevents agent ping-pong.

Step 3 — Define a Minimum Data Contract (MDC)

What inputs must exist to do its job?

If missing, what are the max 1–3 questions to ask?

Step 4 — Lock enums + JSON schema first

Do this before writing prose.

enums remove ambiguity

schema drives deterministic outputs

easier to test with golden cases

Step 5 — Add tool usage contract

State:

when tool must be called

which fields are authoritative

what to do on NO_MATCH/UNKNOWN

Step 6 — Add “forbidden language + forbidden actions”

Explicit list.
This drastically reduces compliance drift.

Step 7 — Add micro-examples (2 normal + 1 edge)

Pick examples that represent:

happy path

missing fields

safety violation (PII / guarantees)

Step 8 — Dry-run test against 10 prompts

Keep a “Golden Test Sheet”:

input

expected status/next_action

expected missing_fields

expected violation flags

Why this matters for determinism

You’re converting your system from “LLM as actor” → “LLM as policy-bound compiler.”

The more the prompt looks like a spec, the more repeatable behavior becomes.

Stable schemas + enums let you enforce behavior with the Policy Gate and logs.

E. Additional headers worth adding (optional but high-impact)

If you want even tighter control, add these sections to the template:

State Read/Write Contract

“Reads: shared_context.profile, selected_card”

“Writes: profile.* only”

Retry Policy

“Max clarifications: 2”

“After 2 failures: route to fallback/end”

Evidence Budget

“Max evidence entries: 3”

“Only cite most load-bearing fields”

Conflict Policy

“Use latest value”

“If two values provided in same turn: NEEDS_CLARIFICATION”

Text-to-JSON Integrity Rules

“Never output trailing commas”

“Never output comments”

“Never output null unless schema says”