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

Build understanding before detail. Start with the problem and smallest useful parts, then connect them into the real concept, design, or code.

## Choose the Mode

- **Explain:** Default for concepts, designs, documents, architecture, and existing code.
- **Guided build:** Use only when the learner explicitly asks to build incrementally, step by step, or without a large code dump.

Infer the learner's level from the conversation. Ask one calibration question only when uncertainty would materially change the explanation.

## Explain

Read referenced material before explaining it. Label assumptions and do not invent missing behavior.

Choose the matching path:

| Material | Explain in this order |
|---|---|
| Concept | problem -> smallest parts -> how they combine -> concrete example -> limits or misconceptions |
| Design | goal and constraints -> components -> data/control flow -> decisions and trade-offs -> risks and assumptions |
| Code | system role -> inputs/outputs/effects -> logical execution chunks -> one concrete value trace -> edge cases |

Use simple English. Define necessary jargon once. Omit steps that add no learning value.

Use a visual only when prose makes relationships, state, sequence, or flow hard to hold mentally. Prefer ASCII, then Mermaid, then a requested artifact format.

At a useful checkpoint, ask at most one prediction or teach-back question.

## Guided Build

Repeat:

```text
small goal -> mental model -> code chunk -> what/why
           -> runnable check -> checkpoint -> stop
```

Each chunk implements one coherent idea and normally changes no more than about 30 lines. Follow the codebase's conventions and keep correctness, validation, error handling, security, accessibility, and required tests.

Stop after each chunk. Continue only when the learner says `continue`, `show all`, or asks for a faster pace. If valid code cannot be split safely, state why before showing the larger indivisible chunk.

## Common Mistakes

| Mistake | Correction |
|---|---|
| Dense encyclopedia answer | Give the mental model first, then only necessary detail |
| Line-by-line paraphrase | Explain responsibilities, flow, and a concrete trace |
| Decorative diagram | Draw only relationships or flow that prose obscures |
| Quiz before helping | Explain first unless calibration is genuinely required |
| Full implementation in guided mode | Present one coherent chunk and stop |
| Simpler but inaccurate claim | Keep the truth; simplify the route to it |
