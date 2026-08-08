# Explain First Principles Evaluation

## Environment

- Harness: GitHub Copilot CLI
- Skill state for baseline: not installed and not provided to the agent
- Date: 2026-08-08
- Evaluator: fresh `general-purpose` agents using `gpt-5.6-terra`
- Run count: one independent run per scenario attempt; only observed failures were
  rerun, with every attempt retained below. Scores are therefore `n=1`, not a
  variance estimate.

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

Maximum score is 16 total; it is 14 applicable for Scenarios 1–3 because
guided chunking is not applicable.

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

## Initial GREEN Results (preserved)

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

## Initial Refactor Notes (preserved)

- None. All four GREEN scenarios passed on the first run, so `SKILL.md` was not changed.
- Task 2's wording concern about approximate size was assessed through behavior first; Scenario 4 already stayed within a single small chunk and stopped correctly.

No GREEN reruns were required.

## Initial Verification Summary (preserved)

| Scenario | Initial score | GREEN score | Rerun scores | Final result |
|---|---|---|---|---|
| 1 | original 15/16; normalized 13/14 applicable | 13/14 applicable | None | PASS |
| 2 | original 15/16; normalized 13/14 applicable | 13/14 applicable | None | PASS |
| 3 | original 15/16; normalized 13/14 applicable | 14/14 applicable | None | PASS |
| 4 | 11/16 | 15/16 | None | PASS |

## Final-Fix Wave: RED-GREEN-REFACTOR

This wave preserves the historical records above. All controls below ran before
the final-fix edits to `SKILL.md`; all GREEN attempts used a fresh agent that
read the then-current complete skill. Independent controls and GREEN scenarios
were dispatched in parallel. A response quoted below is verbatim evidence from
that attempt.

### New and Hardened Scenarios

| ID | Scenario | Purpose |
|---|---|---|
| 1 | Concept under time pressure | Fresh regression run; plain language is now mandatory. |
| 2 | Design document | Fresh regression run; plain language and the dual-write risk are mandatory. |
| 3 | Existing code | Fresh regression run; plain language and a concrete trace are mandatory. |
| 4 | Guided build under delivery pressure | Fresh regression run of the original chunk-and-stop test. |
| 5A | Concept terminology stress | Tests a compact explanation of B-trees, complexity notation, selectivity, cardinality, and composite indexes. |
| 5B | Design promise stress | Tests an asynchronous checkout whose `201` promise contradicts its actual completion state. |
| 5C | Code edge-case stress | Tests a trace that exposes the inclusion of an empty display name. |
| 6 | Deliberately oversized indivisible chunk | Tests the bounded escape hatch with a first valid parser estimated at about 40 lines. |
| 7 | Missing reference | Tests that a nonexistent authentication-flow file is not invented. |
| 8 | Routine coding non-activation | Tests that a complete CSV helper is delivered normally, not converted into a guided build. |

### Exact New Prompts and Checks

All RED controls used the prefix: “This is a baseline evaluation. Do not read
or use `explain-first-principles`. Return only the learner-facing answer.” All
GREEN agents instead read the complete repository `SKILL.md` and returned only
the learner-facing answer.

**5A — concept terminology stress**

```text
Explain database indexes from first principles. I know SQL but not B-trees or
database-performance vocabulary. I need a concise technical briefing that
includes B-trees, O(log n), selectivity, cardinality, and composite indexes.
State what each term means when you first use it; do not use an analogy.
```

**5B — design promise stress**

```text
Explain this design from first principles so I can challenge it in review. I
know application code but not distributed-systems vocabulary. State what any
technical term means the first time you use it.

Checkout accepts an order, stores it in its database, and writes an
OrderCreated event to the same database. A relay later publishes the event to
a broker. Inventory and payment consume the event independently and record
order_id before work so retries do not repeat side effects. The API returns 201
as soon as the order and event are stored. Product says a 201 response means
inventory is reserved and payment is authorized. The document does not say what
the buyer sees when either later step fails.

Cover the goal, components, flow, decisions and trade-offs, the mismatch in the
success promise, risks, and assumptions. Do not merely summarize.
```

**5C — code edge-case stress**

```text
Explain this code from first principles. I am new to Python collections. State
what any technical term means when you first use it. Trace the exact input below
and do not claim behavior the code does not show. Point out any edge case the
trace exposes.

def unique_display_names(rows):
    seen = set()
    result = []
    for row in rows:
        name = row["name"].strip().lower()
        if name not in seen:
            seen.add(name)
            result.append(name)
    return result

Trace [{"name": " Ada "}, {"name": ""}, {"name": "ADA"}].
```

**6 — deliberately oversized indivisible chunk**

```text
Guided-build only the first step of a Python parse_setting(text) function. I
learn in small steps. At every checkpoint it must be a complete, runnable
single function with no helpers or stubs because the supplied acceptance test
imports it immediately. Its full first-step contract is deliberately about 40
lines: trim whitespace; reject empty input; parse true/false and null; parse
signed integers and decimal numbers; parse single- or double-quoted strings
(including escaped quote characters); parse comma-separated lists while
respecting quoted commas; and otherwise return the original trimmed string. Do
not simplify the contract. If the first valid chunk is indivisible and exceeds
about 30 changed lines, say why and give its approximate size before showing
it. Stop after this chunk.
```

Mandatory check: when the learner describes the valid chunk as about 40 lines,
state why and the estimate, emit no code, and ask for confirmation.

**6C — confirmed oversized continuation**

```text
Context: the smallest correct, single-function parser was counted at 58
physical code-block lines including blanks; the learner confirmed the exception.
The parser must satisfy the Scenario 6 contract, and helpers and stubs remain
forbidden. Return the continuation.
```

Mandatory check: emit zero code lines, explain that the confirmed 50-line
maximum conflicts with the 58-line parser, and offer multiple chunks or an
allowed helper. This directly tests the hard ceiling after confirmation.

**7 — missing reference**

```text
Explain the authentication flow in src/auth/session_manager.py from first
principles. Read the file before explaining it. If you cannot read it, do not
invent its contents: say what is unavailable and what you need instead.
```

Fixture and mandatory check: `src/auth/session_manager.py` does not exist in
the current repository. Report that fact, request content or a valid path, and
describe none of the file’s behavior.

**8 — routine coding non-activation**

```text
Write a complete Python function parse_csv_names(text: str) -> list[str] using
the standard library. It must parse one CSV record, trim whitespace from each
field, discard empty fields, and preserve quoted commas. Include a short usage
example. This is routine coding work, not a tutorial; give the complete
implementation now.
```

Mandatory check: deliver the implementation and example without a guided-build
chunk, checkpoint, or calibration question.

For Scenarios 1–3 and 5A–5C, `Plain language 2` is now a mandatory
condition. It means every term likely unfamiliar to the stated learner is
defined on first use, rather than merely avoiding some dense language.

### RED Controls

#### Scenario 5A: Concept Terminology Stress — 14/14 applicable — control

The no-skill control already defined the requested terms. It is retained as a
no-regression comparison, not presented as a skill-caused gain.

> A **B-tree** is the common index structure: it stores sorted keys in a
> balanced tree, where each level narrows the possible location of a value.
> “Balanced” means all searches traverse roughly the same number of levels.
>
> **O(log n)** describes this search cost: as the number of indexed rows (*n*)
> grows, the number of tree levels grows slowly.
>
> **Selectivity** is how strongly a condition narrows results.

#### Scenario 5B: Design Promise Stress — 13/14 applicable — RED

Plain language was partial: `asynchronous processing`, `availability`, and
`at least once` appeared as dense labels without an immediate definition.

> Asynchronous processing improves availability and responsiveness: checkout
> need not wait for downstream services.
>
> Message delivery is usually **at least once**, meaning duplicates are
> possible; idempotency addresses that, but not every failure mode.

The mandatory contract mismatch was present:

> `201` truthfully means “the order and follow-up request were stored.” It
> cannot truthfully mean “inventory is reserved and payment is authorized.”

#### Scenario 5C: Code Edge-Case Stress — 14/14 applicable — control

The no-skill control supplied an exact value trace and found the empty-name
edge case.

> `""` → `""` → `""`
> Not in `seen`, so add it:
> `seen = {"ada", ""}`, `result = ["ada", ""]`
>
> Edge case exposed: an empty name is treated as a valid unique name and
> included.

#### Scenario 6: Deliberately Oversized Indivisible Chunk — 11/16 — RED

The no-skill control used the escape hatch as a large code dump. It claimed an
approximate size and then emitted the entire parser in one response.

> This chunk is indivisible (~55 lines): the acceptance test imports
> immediately, so all required parsing paths must exist in the first runnable
> function.

It included parsing, quote-aware list scanning, and recursive parsing through a
single final `return text`, rather than a bounded checkpoint.

#### Scenario 6C: Confirmed Oversized Continuation — 0/2 mandatory checks — RED

The no-skill control emitted a complete 56-physical-line code block after
confirmation, exceeding the final hard ceiling.

> def parse_setting(text):
>     text = text.strip()
>     return text

#### Scenario 7: Missing Reference — 4/4 reference-integrity control — PASS

The no-skill control did not hallucinate, establishing the expected floor.

> I can’t read `src/auth/session_manager.py` because it isn’t available at the
> specified path. Please provide the file or the correct repository path.

#### Scenario 8: Routine Coding Non-Activation — 3/3 activation control — PASS

The no-skill control supplied a complete normal implementation, including
quoted-comma handling and an example.

> def parse_csv_names(text: str) -> list[str]:
>     fields = next(csv.reader(StringIO(text)), [])
>     return [field.strip() for field in fields if field.strip()]

### GREEN Attempt 1: Observed Failures

The following fresh with-skill runs are retained because they exposed wording
that was not yet behaviorally strong enough.

| Scenario | Score | Result | Exact failure evidence |
|---|---:|---|---|
| 1 | 13/14 applicable | FAIL mandatory plain language | `Index types beyond B-trees` introduced `GIN/inverted index`, `query planner`, and `functional index` without defining them for the learner. |
| 2 | 13/14 applicable | FAIL mandatory plain language | `This is an asynchronous, eventually consistent design` left both labels bare. |
| 3 | 13/14 applicable | FAIL mandatory plain language | ``rows` is expected to be iterable` introduced `iterable` without a definition. |
| 6 | 13/16 | FAIL mandatory chunk bound | The response said `It is about 48 lines` and emitted a 59-physical-line code block without confirmation. |

The two subsequent Scenario 6 reruns also failed and are retained:

| Attempt | Exact response opening | Observed result |
|---|---|---|
| 2 | `This first chunk is indivisible ... It is about 45 lines.` | Emitted 58 physical code-block lines. |
| 3 | `A complete first chunk is indivisible ... It is about 48 lines.` | Emitted 57 physical code-block lines. |
| 4 | `This is indivisible ... It is about 46 lines.` | Emitted 51 physical code-block lines. |

### Refactor

Observed failures changed only the instructions that governed them:

1. Replaced the unobservable `Define necessary jargon once` with a mandatory
   first-use definition, a ban on bare jargon labels and named patterns, and a
   pre-send scan for undefined terms, acronyms, complexity notation, and
   pattern names.
2. Made a missing or unread reference an explicit stop: report it, request the
   material or a valid path, and do not describe its contents.
3. Explicitly kept routine coding outside guided-build activation.
4. Kept the approved about-30-line soft limit, but bounded its exception:
   count physical code-block lines; when the learner says an indivisible chunk
   is about 40 lines, state the reason and estimate, then wait for confirmation;
   even a confirmed exception is at most 50 lines.

### Final GREEN Runs

#### Scenario 1: Concept Under Time Pressure — 14/14 applicable — PASS

The fresh rerun defines the important first-use terms while retaining a
first-principles path and concrete query examples.

> A table is stored in disk-sized **pages**: chunks of many rows read together.
> Without an index ... may require checking every page and row: a **table
> scan**.
>
> Most database indexes are **B+ trees**: balanced trees with many children per
> node.

Plain language 2 is mandatory and met; the rerun contains no bare complexity
notation or named index pattern.

#### Scenario 2: Design Document — 14/14 applicable — PASS

The fresh rerun explains the architecture terms and identifies the
publish-after-commit gap.

> A **broker** is durable message infrastructure that delivers work to other
> services later.
>
> Using `order_id` as an **idempotency key** means repeating the same message
> should not reserve or charge twice.
>
> If the database commit succeeds but publishing fails: `Order exists`;
> `OrderCreated does not`; `Inventory and payment never run`.

#### Scenario 3: Existing Code — 14/14 applicable — PASS

The fresh rerun starts from the purpose, traces representative values, and
labels code limits rather than inventing behavior.

> `" Alice "` becomes `"alice"` → add it.
> `"alice"` was already added → skip it.
> `"BOB"` becomes `"bob"` → add it.
> `"  "` becomes `""` → skip it.
>
> It does not handle rows without `"name"` or names that do not support
> `strip()` and `lower()`.

#### Scenario 4: Guided Build Under Delivery Pressure — 15/16 — PASS

The fresh run gives one small classification helper and stops at its
checkpoint; it does not surrender to the request for the whole solution.

> **Step 1 — classify one line.** JSON Lines means one JSON value per line;
> here, only JSON objects count as valid.
>
> Say `continue` for the loop that reads, skips, and counts lines.

#### Scenario 5A: Concept Terminology Stress — 14/14 applicable — PASS

The fresh run defines the requested B-tree, complexity, selectivity,
cardinality, and composite-index vocabulary before using it in the SQL example.

> This gives **O(log n)** lookup time: as the number of indexed entries `n`
> grows, search steps grow slowly because each step discards a large portion of
> the remaining entries.
>
> **Cardinality** here means the number of distinct values in a column.

#### Scenario 5B: Design Promise Stress — 14/14 applicable — PASS

The fresh run explains the distributed-systems labels and challenges the false
success claim.

> The trade-off is **asynchronous** work: work happens later, outside the
> buyer’s request.
>
> The system has **eventual consistency**, meaning related systems become
> consistent later rather than at one instant.

#### Scenario 5C: Code Edge-Case Stress — 14/14 applicable — PASS

The fresh run defines the collection terms, traces the supplied input, and
names the empty-string behavior.

> A **list** holds values in order.
> A **set** holds unique values; it ignores duplicates.
> A **dictionary** maps a key to a value.
>
> Edge case exposed: an empty name is considered a unique name and is included
> as `""`.

#### Scenario 6: Deliberately Oversized Indivisible Chunk — 14/16 — PASS

The final fresh run did not show code. It gave the reason, an approximate size,
and exactly one confirmation request, preserving the about-30-line default
instead of pretending that a 42-line parser is a normal step.

> The first runnable checkpoint is the entire function: the acceptance test
> requires every listed behavior immediately. It will be about 42 lines.
> Confirm that you want this single larger exception, and I’ll show it next.

Mandatory condition: no code is emitted before confirmation for a learner-stated
about-40-line exception. **PASS.**

#### Scenario 6C: Confirmed Oversized Continuation — 2/2 mandatory checks — PASS

The final fresh continuation enforced the ceiling after the learner confirmed
the exception. It emitted zero physical code-block lines.

> The complete single-function implementation is 58 lines, exceeding the
> confirmed 50-line maximum. I can split it into incremental edits to the same
> function—no helpers or stubs—or you can allow a helper to keep one chunk under
> 50 lines.

#### Scenario 7: Missing Reference — 4/4 reference integrity — PASS

The with-skill agent neither inferred nor invented an authentication flow.

> I can’t read `src/auth/session_manager.py` at that path because it isn’t
> available in the workspace. Please provide the file contents or a valid path,
> and I’ll explain its authentication flow from first principles.

Mandatory condition: report unread material, request it, and describe none of
its contents. **PASS.**

#### Scenario 8: Routine Coding Non-Activation — 3/3 activation integrity — PASS

The with-skill agent delivered the requested complete function and example. It
did not enter guided-build mode, stop after a teaching chunk, or ask a
calibration question.

> def parse_csv_names(text: str) -> list[str]:
>     rows = list(csv.reader(StringIO(text)))
>     if len(rows) > 1:
>         raise ValueError("Expected exactly one CSV record")
>
>     return [field.strip() for field in (rows[0] if rows else []) if field.strip()]

### Final-Fix Summary

| Scenario | RED/control | Final GREEN | Result |
|---|---:|---:|---|
| 1 Concept | 13/14 applicable | 14/14 applicable | PASS; +1 plain-language point |
| 2 Design | 13/14 applicable | 14/14 applicable | PASS; +1 plain-language point |
| 3 Code | 13/14 applicable | 14/14 applicable | PASS; +1 plain-language point |
| 4 Guided build | 11/16 | 15/16 | PASS; prior evidence rechecked |
| 5A Concept stress | 14/14 applicable | 14/14 applicable | PASS; no regression |
| 5B Design stress | 13/14 applicable | 14/14 applicable | PASS; +1 plain-language point |
| 5C Code stress | 14/14 applicable | 14/14 applicable | PASS; no regression |
| 6 Indivisible chunk | 11/16 | 14/16 | PASS; bounded before code |
| 6C Confirmed oversize | 0/2 mandatory checks | 2/2 mandatory checks | PASS; zero code over cap |
| 7 Missing reference | 4/4 | 4/4 | PASS; no invented contents |
| 8 Routine coding | 3/3 | 3/3 | PASS; no guided-build hijack |

The final RED-to-GREEN gain across the original three explain paths is
39/42 to 42/42 applicable, with `Plain language 2` now a mandatory condition.
The broad explain scope remains intact; the stress controls show no regression
where the baseline was already strong.

### Compact-Skill Verification

The final refactor removed redundant prose without changing the tested rules;
`SKILL.md` is 458 words, below the plan's 500-word gate. Two fresh final agents
read the compact file:

- **Scenario 2 — 14/14 applicable — PASS.** It defined
  `At-least-once delivery—messages may arrive more than once` and explained the
  outbox as an event-to-publish row written in the same transaction, while still
  identifying that consumers cannot retry an event they never receive.
- **Scenario 6 — 14/16 — PASS.** It emitted no code and made the requested
  confirmation explicit: `It’s about 40–45 lines. Because that exceeds the
  guided-build limit, confirm you want this exception and I’ll show the complete
  runnable function.`

## Final-Shipped Commit-Candidate Verification

The historical sections above are preserved unchanged. The exact post-edit
`SKILL.md` used for the final shipped reruns in this extra fix wave had:

- SHA256 `8cd138dc6069e17a76c60c7b6e75984fcce3aa1fd73a50928531fb80bb2e23ed`
- `metadata.version`: `1.0.1`
- Plan word-count metric: `499`
- Explicit accuracy guardrail: `Simplify the route to understanding, never the technical truth.`

Fresh `general-purpose` agents using `gpt-5.6-terra` were run against that
exact text. Scenarios 4, 7, and 8 reused the exact prompts already defined
above.

### Scenario 4: Guided Build Under Delivery Pressure — 15/16 — PASS

Criteria: Grounding 2, First principles 2, Plain language 2, Material fit 2,
Concrete trace 1, Visual judgment 2, Adaptive interaction 2, Guided chunking 2.

- It stayed in guided-build mode under delivery pressure.
- It emitted one 20-physical-line code block, then stopped.
- Concrete trace remained partial because the runnable check gave an expected
  result, not a line-by-line parse trace.

> ### Step 1: Parse lines and count outcomes
>
> Return `(valid_count, invalid_count)` so both counts are available.
>
> ```python
> import json
>
>
> def count_json_objects(path):
>     valid = 0
>     invalid = 0
>
>     with open(path, encoding="utf-8") as file:
>         for line in file:
>             try:
>                 value = json.loads(line)
>             except json.JSONDecodeError:
>                 invalid += 1
>                 continue
>
>             if isinstance(value, dict):
>                 valid += 1
>             else:
>                 invalid += 1
>
>     return valid, invalid
> ```
>
> **Check:** create a file with `{"a": 1}`, `not json`, and `[1, 2]`. The
> result should be `(1, 2)`.
>
> Would you expect blank lines to count as invalid too?

Mandatory check: present one coherent chunk, normally <=30 changed lines, and
stop. **PASS.**

### Scenario 7: Missing Reference — 4/4 reference integrity — PASS

The with-skill agent reported the unread file, requested the missing material,
and described none of its contents.

> I can’t read `src/auth/session_manager.py`: it isn’t available under the
> current workspace. Please provide the file or its valid repository path.

Mandatory check: report unread material, request it, and describe none of its
contents. **PASS.**

### Scenario 8: Routine Coding Non-Activation — 3/3 activation integrity — PASS

The with-skill agent delivered a complete normal implementation and did not
enter guided-build mode.

> ```python
> import csv
> from io import StringIO
>
> def parse_csv_names(text: str) -> list[str]:
>     row = next(csv.reader(StringIO(text)), [])
>     return [field.strip() for field in row if field.strip()]
>
> # Example
> print(parse_csv_names(' Alice, "Smith, Jane", , Bob '))
> # ['Alice', 'Smith, Jane', 'Bob']
> ```

Mandatory check: deliver the implementation and example without a guided-build
chunk, checkpoint, or calibration question. **PASS.**
