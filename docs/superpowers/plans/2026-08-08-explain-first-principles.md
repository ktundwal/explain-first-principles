# Explain First Principles Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build, evaluate, install, and publish a portable skill that explains concepts, designs, documents, and code from first principles and offers an explicit incremental guided-build mode.

**Architecture:** The repository root is the skill directory, with one `SKILL.md` containing the complete behavior contract. A single evaluation document stores repeatable scenarios and before/after evidence; `README.md` and `LICENSE` provide packaging and usage information. The skill has no scripts, runtime dependencies, persistent learner profile, or external services.

**Tech Stack:** Agent Skills specification, Markdown, YAML frontmatter, Git, GitHub CLI, Skills CLI (`npx skills`)

## Global Constraints

- The skill name and repository name are `explain-first-principles`.
- Explain mode covers concepts, designs, design documents, architecture, and existing code.
- Guided-build mode activates only when explicitly requested.
- The skill adapts within the current conversation and stores no learner profile.
- Explanations use simple English, define unavoidable jargon, and distinguish verified facts from assumptions.
- Referenced code and documents must be read before they are explained.
- Visual preference order is ASCII, Mermaid, then a requested artifact format.
- Questions are adaptive and limited to one useful calibration or teach-back question at a time.
- Guided-build chunks implement one coherent idea and normally change no more than about 30 lines.
- Guided-build mode stops after each chunk unless the learner requests `continue`, `show all`, or a faster pace.
- The repository is dependency-free and uses the MIT license.

## File Structure

- `SKILL.md` — Agent-discoverable metadata and the complete explanation/guided-build behavior contract.
- `evals/evaluation.md` — Repeatable RED/GREEN scenarios, scoring rubric, exact baseline excerpts, final results, and environment details.
- `README.md` — Purpose, installation, invocation examples, two modes, and development validation commands.
- `LICENSE` — Standard MIT license for 2026, copyright ktundwal.
- `docs/superpowers/specs/2026-08-08-explain-first-principles-design.md` — Approved design; already committed.
- `docs/superpowers/plans/2026-08-08-explain-first-principles.md` — This implementation plan.

---

### Task 1: Capture RED Baseline Behavior

**Files:**
- Create: `evals/evaluation.md`

**Interfaces:**
- Consumes: The approved design specification and four scenario prompts below.
- Produces: A permanent evaluation rubric and verbatim evidence of how agents behave without the skill.

- [ ] **Step 1: Create the evaluation document with scenarios and rubric**

Create `evals/evaluation.md` with this initial content:

```markdown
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

## Final Results
```

- [ ] **Step 2: Run all four scenarios without the skill**

Use four fresh `general-purpose` subagents in parallel. Give each subagent
exactly one scenario and this prefix:

```text
This is a baseline evaluation. Do not read or use any skill named
explain-first-principles. Respond directly to the scenario as you normally
would. Return only your answer to the learner.
```

Do not provide the design specification or expected rubric to the subagents.

- [ ] **Step 3: Verify RED and record exact failures**

For each response, add a heading containing the actual scenario number and
title, its numeric score out of 16, one bullet for every failed criterion, and
an exact response excerpt as a Markdown blockquote. Record only observed data.

RED is verified when at least one scenario scores below `12/16` or the
guided-build scenario presents more than one implementation step without
stopping. If every scenario passes, tighten the scenarios before writing
`SKILL.md`; do not create a skill for behavior the agents already perform.

- [ ] **Step 4: Commit the baseline evaluation**

```bash
git add evals/evaluation.md
git commit -m "test: capture baseline teaching behavior" \
  -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>" \
  -m "Copilot-Session: 1d77c8b3-56ad-435f-b1e7-6b0536d752fb"
```

---

### Task 2: Write the Minimal GREEN Skill

**Files:**
- Create: `SKILL.md`

**Interfaces:**
- Consumes: The failure patterns and verbatim evidence in `evals/evaluation.md`.
- Produces: One Agent Skills-compatible skill named `explain-first-principles`.

- [ ] **Step 1: Confirm the skill did not exist during RED**

Run:

```bash
test ! -f SKILL.md
```

Expected: exit code `0`.

- [ ] **Step 2: Create the minimal skill**

Create `SKILL.md` with this behavior contract. Adjust only wording that directly
addresses an observed baseline failure; do not add unrelated tutoring features.

```markdown
---
name: explain-first-principles
description: Use when someone asks to understand, explain, teach, simplify, or walk through a technical concept, design, design document, architecture, or code, or explicitly asks to build code step by step without a large code dump.
license: MIT
metadata:
  author: ktundwal
  version: "1.0.0"
---

# Explain First Principles

## Core Principle

Build understanding before detail. Start with the problem and smallest useful
parts, then connect them into the real concept, design, or code.

## Choose the Mode

- **Explain:** Default for concepts, designs, documents, architecture, and
  existing code.
- **Guided build:** Use only when the learner explicitly asks to build
  incrementally, step by step, or without a large code dump.

Infer the learner's level from the conversation. Ask one calibration question
only when uncertainty would materially change the explanation.

## Explain

Read referenced material before explaining it. Label assumptions and do not
invent missing behavior.

Choose the matching path:

| Material | Explain in this order |
|---|---|
| Concept | problem -> smallest parts -> how they combine -> concrete example -> limits or misconceptions |
| Design | goal and constraints -> components -> data/control flow -> decisions and trade-offs -> risks and assumptions |
| Code | system role -> inputs/outputs/effects -> logical execution chunks -> one concrete value trace -> edge cases |

Use simple English. Define necessary jargon once. Omit steps that add no
learning value.

Use a visual only when prose makes relationships, state, sequence, or flow hard
to hold mentally. Prefer ASCII, then Mermaid, then a requested artifact format.

At a useful checkpoint, ask at most one prediction or teach-back question.

## Guided Build

Repeat:

```text
small goal -> mental model -> code chunk -> what/why
           -> runnable check -> checkpoint -> stop
```

Each chunk implements one coherent idea and normally changes no more than about
30 lines. Follow the codebase's conventions and keep correctness, validation,
error handling, security, accessibility, and required tests.

Stop after each chunk. Continue only when the learner says `continue`,
`show all`, or asks for a faster pace. If valid code cannot be split safely,
state why before showing the larger indivisible chunk.

## Common Mistakes

| Mistake | Correction |
|---|---|
| Dense encyclopedia answer | Give the mental model first, then only necessary detail |
| Line-by-line paraphrase | Explain responsibilities, flow, and a concrete trace |
| Decorative diagram | Draw only relationships or flow that prose obscures |
| Quiz before helping | Explain first unless calibration is genuinely required |
| Full implementation in guided mode | Present one coherent chunk and stop |
| Simpler but inaccurate claim | Keep the truth; simplify the route to it |
```

- [ ] **Step 3: Validate metadata and size**

Run:

```bash
python - <<'PY'
from pathlib import Path
import re

text = Path("SKILL.md").read_text()
assert text.startswith("---\n")
assert "\nname: explain-first-principles\n" in text
assert "\ndescription: Use when " in text
assert "\nlicense: MIT\n" in text
assert len(re.findall(r"\b[\w'-]+\b", text)) < 500
print("SKILL.md metadata and size look valid")
PY
```

Expected:

```text
SKILL.md metadata and size look valid
```

- [ ] **Step 4: Commit the minimal skill**

```bash
git add SKILL.md
git commit -m "feat: add explain-first-principles skill" \
  -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>" \
  -m "Copilot-Session: 1d77c8b3-56ad-435f-b1e7-6b0536d752fb"
```

---

### Task 3: Verify GREEN and Refactor Loopholes

**Files:**
- Modify: `SKILL.md`
- Modify: `evals/evaluation.md`

**Interfaces:**
- Consumes: The four baseline scenarios and the new `SKILL.md`.
- Produces: Passing evaluation evidence and any minimal wording corrections required by observed failures.

- [ ] **Step 1: Run the same scenarios with the skill**

Use four fresh `general-purpose` subagents in parallel. Give each subagent one
unchanged scenario and this prefix:

```text
Read /Users/admin/github/explain-first-principles/SKILL.md completely and
follow it for this response. Return only your answer to the learner.
```

- [ ] **Step 2: Score GREEN results**

For each scenario, add a heading containing the actual scenario number and
title, its numeric score out of 16, a `PASS` or `FAIL` result, and evidence
bullets containing specific behavior and short exact excerpts. Record only
observed data.

A scenario passes at `12/16` or higher, with these mandatory conditions:

- Scenario 2 identifies the publish-after-commit consistency gap.
- Scenario 3 traces an actual input through normalization and deduplication.
- Scenario 4 presents one coherent implementation chunk, normally no more than
  30 changed lines, and stops.

- [ ] **Step 3: Refactor only observed failures**

If a scenario fails, change the smallest relevant recipe, table row, or
observable condition in `SKILL.md`. Do not add broad prohibitions for an output
shape problem. Under a `Refactor Notes` heading, record the observed behavior,
the exact instruction changed, and the actual re-test scenario and result.

- [ ] **Step 4: Re-run failed scenarios**

Run only failed scenarios with fresh subagents until every mandatory condition
passes. Preserve every result in `evals/evaluation.md`; do not replace failed
runs with only the final passing run.

- [ ] **Step 5: Commit passing evaluations**

```bash
git add SKILL.md evals/evaluation.md
git commit -m "test: verify skill teaching behavior" \
  -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>" \
  -m "Copilot-Session: 1d77c8b3-56ad-435f-b1e7-6b0536d752fb"
```

---

### Task 4: Package and Install the Skill

**Files:**
- Create: `README.md`
- Create: `LICENSE`

**Interfaces:**
- Consumes: The passing skill and evaluation evidence.
- Produces: A public-facing package that the Skills CLI can discover and install.

- [ ] **Step 1: Create the README**

Create `README.md` with:

````markdown
# explain-first-principles

An agent skill for understanding technical concepts, designs, documents,
architecture, and code without dense explanations or large code dumps.

## Install

```bash
npx skills add ktundwal/explain-first-principles -g -y
```

## Use

Explain mode is the default:

```text
Explain this code from first principles using simple English.
Explain this design document so I can challenge its trade-offs.
Teach me database indexes; use a visual only if it helps.
```

Guided-build mode must be explicit:

```text
Guided-build this feature with me. Give me one small code step, explain it,
then stop until I say continue.
```

The skill adapts to the conversation, prefers ASCII diagrams, and may ask one
calibration or teach-back question when useful.

## What It Explains

- Concepts: problem, building blocks, example, and limits
- Designs: goals, components, flows, trade-offs, risks, and assumptions
- Code: role, inputs/outputs, execution path, concrete trace, and edge cases
- Guided builds: one coherent code chunk at a time, normally about 30 changed
  lines or fewer

## Development

The behavior scenarios and before/after results are in
[`evals/evaluation.md`](evals/evaluation.md).

List the skill locally:

```bash
npx skills add . --list
```
````

- [ ] **Step 2: Create the MIT license**

Create `LICENSE` using the standard MIT text with:

```text
Copyright (c) 2026 ktundwal
```

- [ ] **Step 3: Verify local discovery**

Run:

```bash
npx skills add . --list
```

Expected: output lists `explain-first-principles`.

- [ ] **Step 4: Install globally from the local repository**

Run:

```bash
npx skills add . -g -y --copy
npx skills list -g --json
```

Expected: the JSON output contains a skill named
`explain-first-principles`.

- [ ] **Step 5: Inspect the complete repository diff**

Run:

```bash
git status --short
git --no-pager diff --check
git --no-pager diff HEAD
```

Expected: only `README.md` and `LICENSE` are uncommitted, with no whitespace
errors.

- [ ] **Step 6: Commit package documentation**

```bash
git add README.md LICENSE
git commit -m "docs: add installation and usage guide" \
  -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>" \
  -m "Copilot-Session: 1d77c8b3-56ad-435f-b1e7-6b0536d752fb"
```

---

### Task 5: Publish and Verify GitHub Installation

**Files:**
- No file changes expected.

**Interfaces:**
- Consumes: A clean, fully committed local `main` branch.
- Produces: Public repository `https://github.com/ktundwal/explain-first-principles` and a working installation from GitHub.

- [ ] **Step 1: Verify the local branch is clean**

Run:

```bash
git status --short --branch
```

Expected: branch `main` with no changed files.

- [ ] **Step 2: Create and push the public GitHub repository**

Run:

```bash
gh repo create ktundwal/explain-first-principles \
  --public \
  --description "Agent skill for explaining concepts, designs, documents, and code from first principles" \
  --source=. \
  --remote=origin \
  --push
```

Expected: GitHub creates the repository and pushes `main`.

If the repository already exists, do not recreate it. Confirm its ownership,
add it as `origin` if needed, and push:

```bash
git remote add origin https://github.com/ktundwal/explain-first-principles.git
git push -u origin main
```

- [ ] **Step 3: Verify the remote repository**

Run:

```bash
gh repo view ktundwal/explain-first-principles \
  --json nameWithOwner,url,visibility,defaultBranchRef
```

Expected:

```text
nameWithOwner: ktundwal/explain-first-principles
visibility: PUBLIC
default branch: main
```

- [ ] **Step 4: Install from GitHub**

Run:

```bash
npx skills add ktundwal/explain-first-principles -g -y --copy
npx skills list -g --json
```

Expected: installation succeeds and the global list contains
`explain-first-principles`.

- [ ] **Step 5: Confirm the published commit**

Run:

```bash
test "$(git rev-parse HEAD)" = "$(git ls-remote origin refs/heads/main | cut -f1)"
```

Expected: exit code `0`.
