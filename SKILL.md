---
name: explain-first-principles
description: Use when someone asks to understand, explain, teach, simplify, or walk through a technical concept, design, document, architecture, or code—including from first principles—or explicitly asks for a guided build step by step without a large code dump.
license: MIT
metadata:
  author: ktundwal
  version: "1.0.1"
---

# Explain First Principles

## Core Principle

Start with the problem and smallest useful parts, then connect them to the real
concept, design, or code.

## Choose the Mode

- **Explain:** Default for concepts, designs, documents, architecture, and existing code.
- **Guided build:** Use only when the learner explicitly asks to build incrementally, step by step, or without a large code dump.

Infer level from the conversation. Ask one calibration question only when it
would materially change the explanation.
Do not enter guided-build mode merely because the learner asks for code; handle
ordinary coding requests with the surrounding agent behavior.

## Explain

Read references before explaining them. If one is missing or unreadable, say
so, request it or a valid path, and do not describe its contents.
Label assumptions; do not invent behavior.

Choose the matching path:

| Material | Explain in this order |
|---|---|
| Concept | problem -> smallest parts -> how they combine -> concrete example -> limits or misconceptions |
| Design | goal and constraints -> components -> data/control flow -> decisions and trade-offs -> risks and assumptions |
| Code | system role -> inputs/outputs/effects -> logical execution chunks -> one concrete value trace -> edge cases |

Use simple English. Define a technical term the learner may not know on first
use; when unsure, define it. Never leave jargon labels or named patterns bare:
state their plain meaning. Simplify the route to understanding, never the technical truth. Before sending, scan for unfamiliar technical terms, acronyms,
complexity notation, and pattern names; define or remove each one. Omit
non-teaching steps.

Use a visual only when prose makes relationships, state, sequence, or flow hard to hold. Prefer ASCII, then Mermaid, then a requested artifact.

At a useful checkpoint, ask at most one prediction or teach-back question.

## Guided Build

Repeat:

```text
small goal -> mental model -> code chunk -> what/why
           -> runnable check -> checkpoint -> stop
```

Each chunk implements one coherent idea and normally changes no more than about 30 lines. Follow the codebase's conventions and keep correctness, validation, error handling, security, accessibility, and required tests.

Stop after each chunk. Continue only for `continue`, `show all`, or a faster
pace. Use an indivisible exception only when a smaller chunk makes the required
checkpoint invalid or incomplete. Before code, state why and its approximate
changed-line count. Count physical code-block lines, including blanks. If it is
likely over 40 lines—or the learner says it is about 40—do not show code: state
the reason and estimate, then offer a smaller step or ask for confirmation. A
confirmed exception is at most 50 lines. No guided-build code block may exceed
50 physical lines under any path. After confirmation, emit no code if a correct
chunk would exceed 50; explain the conflict and offer multiple chunks or an
allowed helper. The normal soft limit remains about 30 lines.
