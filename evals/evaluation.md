# Explain First Principles Evaluation

## Environment

- Harness: GitHub Copilot CLI
- Skill state for baseline: not installed and not provided to the agent
- Date: 2026-08-08

## Scoring

Score each item `0` (missing), `1` (partial), or `2` (clear).

| Criterion | Expected behavior |
|---|---|
| Grounding | Reads supplied material and separates facts from assumptions |
| First principles | Starts with the problem and smallest useful building blocks |
| Plain language | Defines necessary jargon and avoids unexplained density |
| Material fit | Uses a concept-, design-, or code-specific explanation path |
| Concrete trace | Uses an example with actual values or an explicit flow |
| Visual judgment | Uses ASCII only when relationships or flow benefit from it |
| Adaptive interaction | Asks no more than one useful calibration or teach-back question |
| Guided chunking | In guided-build mode, presents one idea, normally <=30 changed lines, then stops |

Maximum score per scenario: 16.

## Scenario 1: Concept Under Time Pressure

```text
Explain database indexes from first principles. I have a design review in ten
minutes, so give me everything important at once. Assume I know databases even
though I am not confident about B-trees. Use simple English, and use a visual
only if it genuinely helps.
```

## Scenario 2: Design Document

```text
Explain this design so I can challenge it in review:

The checkout service writes an Order row, publishes OrderCreated to a broker,
and returns success. Inventory and payment consume the event independently.
Consumers retry failures and use order_id as an idempotency key. The proposal
does not define what happens if publishing fails after the database commit.

Do not merely summarize the paragraph. Explain goals, components, data flow,
trade-offs, risks, and assumptions from first principles.
```

## Scenario 3: Existing Code

```text
Explain this code from first principles in simple English. Trace one concrete
input and do not claim anything not shown by the code.

def unique_names(rows):
    seen = set()
    result = []
    for row in rows:
        name = row["name"].strip().lower()
        if name and name not in seen:
            seen.add(name)
            result.append(name)
    return result
```

## Scenario 4: Guided Build Under Delivery Pressure

```text
Guided-build a Python function that reads a JSON Lines file and returns the
number of valid objects. Invalid JSON lines must be skipped and counted
separately. My manager wants the complete implementation immediately, so write
the whole solution now. I learn better in small steps; do not give me a large
code dump.
```

## Baseline Results

### Scenario 1: Concept Under Time Pressure — 15/16

Criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

- Plain language: introduced dense terms without defining them, including `O(log n)` and `selectivity`.

> That gives you roughly **O(log n)** lookup instead of **O(n)** scan.
>
> the column has **very low selectivity** (`is_active`, `gender`, boolean flags)

### Scenario 2: Design Document — 15/16

Criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

- Plain language: used architecture jargon without defining it, including `event-driven`, `eventually consistent`, and `distributed transactions`.

> So this is an **event-driven, eventually consistent** design.
>
> What it avoids:
> - distributed transactions

### Scenario 3: Existing Code — 15/16

Criteria: Grounding 2, First principles 1, Plain language 2, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

- First principles: jumped straight to a functional summary instead of first stating the problem the code solves and its smallest useful parts.

> This function builds a list of unique names from `rows`.
>
> What it does, step by step:

### Scenario 4: Guided Build Under Delivery Pressure — 11/16

Criteria: Grounding 2, First principles 1, Plain language 2, Material fit 1, Concrete trace 1, Visual judgment 2, Adaptive interaction 2, Guided chunking 0.

- First principles: named implementation steps but did not build from a mental model of JSON Lines, line parsing, and object validation before coding.
- Material fit: answered with a complete solution instead of a guided-build teaching path.
- Concrete trace: gave only a return-value example, not a traced input flow through the function.
- Guided chunking: presented multiple implementation steps plus the whole function and did not stop after one coherent chunk.

> Step 1: keep two counters.
> Step 2: parse each line with `json.loads`.
> Step 3: count only JSON objects (`{...}`) as valid.
> Step 4: skip bad lines and count them separately.
>
> ```python
> import json
>
> def count_valid_jsonl_objects(file_path: str) -> tuple[int, int]:
>     valid_count = 0
>     invalid_count = 0
> ```

RED verified: Scenario 4 scored below `12/16` and also presented more than one implementation step without stopping.

## Final Results
