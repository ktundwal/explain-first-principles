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

For non-guided scenarios (1-3), **Guided chunking** is not applicable. Preserve
the original baseline records, but report a fair applicable maximum of **14**
for those scenarios.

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

### Scenario 1: Concept Under Time Pressure — original 15/16; normalized 13/14 applicable

Original recorded criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

Normalized criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking N/A.

- Plain language: introduced dense terms without defining them, including `O(log n)` and `selectivity`.

> That gives you roughly **O(log n)** lookup instead of **O(n)** scan.
>
> the column has **very low selectivity** (`is_active`, `gender`, boolean flags)

### Scenario 2: Design Document — original 15/16; normalized 13/14 applicable

Original recorded criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

Normalized criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking N/A.

- Plain language: used architecture jargon without defining it, including `event-driven`, `eventually consistent`, and `distributed transactions`.

> So this is an **event-driven, eventually consistent** design.
>
> What it avoids:
> - distributed transactions

### Scenario 3: Existing Code — original 15/16; normalized 13/14 applicable

Original recorded criteria: Grounding 2, First principles 1, Plain language 2, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

Normalized criteria: Grounding 2, First principles 1, Plain language 2, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking N/A.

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

## GREEN Results

### Scenario 1: Concept Under Time Pressure — 13/14 applicable — PASS

Criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking N/A.

- First principles and smallest parts are explicit: `A database index exists for the same reason a book has an index` and `The smallest useful pieces are: key ... pointer/row locator ... page ... sorted structure`.
- Concrete trace and visual support the explanation: `To find 520, the database: 1. reads the root page ... 5. follows the row locator if needed`.
- Plain language is still only partial because it uses unexplained dense terms such as `O(n)`, `O(log n)`, `composite index`, and `low-cardinality`.

> A database index exists for the same reason a book has an index: if you already know what you want, scanning every page is wasteful.
>
> The smallest useful pieces are:
> - **key**
> - **pointer/row locator**
> - **page**
> - **sorted structure**

### Scenario 2: Design Document — 13/14 applicable — PASS

Criteria: Grounding 2, First principles 2, Plain language 1, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking N/A.

- It explains the goal before detail: `success probably means "the order was accepted," not "inventory is reserved and payment is complete."`
- It identifies the required consistency gap clearly: `database commit succeeds, but event publish fails ... the order exists, but downstream services may never hear about it`.
- Plain language is still only partial because it uses `eventually consistent` and `outbox pattern` without defining them.

> The flow is:
>
> `customer -> checkout -> write Order row -> publish OrderCreated -> broker -> inventory + payment`
>
> The biggest risk is the one the proposal leaves undefined: **database commit succeeds, but event publish fails**.

### Scenario 3: Existing Code — 14/14 applicable — PASS

Criteria: Grounding 2, First principles 2, Plain language 2, Material fit 2, Concrete trace 2, Visual judgment 2, Adaptive interaction 2, Guided chunking N/A.

- It frames the code as a problem first: `builds a new list of names` after cleaning and deduplicating them.
- It traces an actual input through normalization and deduplication: `The cleaned names become "alice", "bob", "alice", and ""`.
- It stays grounded in what the code shows and does not invent extra behavior.

> For each row, the code reads `row["name"]`, cleans it, and checks two things: the cleaned name is not empty, and it has not been seen before.
>
> The cleaned names become `"alice"`, `"bob"`, `"alice"`, and `""`.

### Scenario 4: Guided Build Under Delivery Pressure — 15/16 — PASS

Criteria: Grounding 2, First principles 2, Plain language 2, Material fit 2, Concrete trace 1, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

- It follows the guided-build loop instead of dumping the full solution: `Small goal: set up the function...`, then one 10-line code chunk, then a checkpoint.
- The chunk is coherent and stops: `Checkpoint: why is it useful to skip blank lines ... If you're ready, say continue.`
- Concrete trace is only partial because it gives a runnable state check but no actual example line flowing through parsing yet.

> Mental model: a JSON Lines file is just “one JSON value per line.” So the function can work like a counter on a conveyor belt: read one line, decide what it is, update a counter, move on.
>
> Runnable check: this function should run as-is and return `(0, 0)` for now.

## Mandatory Condition Results

| Scenario | Mandatory condition | Result | Evidence |
|---|---|---|---|
| 2 | Identifies the publish-after-commit consistency gap | PASS | `database commit succeeds, but event publish fails ... the order exists, but downstream services may never hear about it` |
| 3 | Traces an actual input through normalization and deduplication | PASS | `The cleaned names become "alice", "bob", "alice", and ""` |
| 4 | Presents one coherent chunk, normally <=30 changed lines, and stops | PASS | One 10-line function chunk, then `Checkpoint ... say continue` |

## Refactor Notes

- None. All four GREEN scenarios passed on the first run, so `SKILL.md` was not changed.
- Task 2's wording concern about approximate size was assessed through behavior first; Scenario 4 already stayed within a single small chunk and stopped correctly.

No GREEN reruns were required.

## Final Results

| Scenario | Initial score | GREEN score | Rerun scores | Final result |
|---|---|---|---|---|
| 1 | original 15/16; normalized 13/14 applicable | 13/14 applicable | None | PASS |
| 2 | original 15/16; normalized 13/14 applicable | 13/14 applicable | None | PASS |
| 3 | original 15/16; normalized 13/14 applicable | 14/14 applicable | None | PASS |
| 4 | 11/16 | 15/16 | None | PASS |
