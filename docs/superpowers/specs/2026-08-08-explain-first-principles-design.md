# Explain First Principles Skill Design

## Goal

Create a portable agent skill that helps a learner understand concepts, design
documents, architecture, and code without overwhelming them. The same skill
also provides an explicit guided-build mode for writing new code in small,
understandable steps.

The public repository will be hosted at:
`https://github.com/ktundwal/explain-first-principles`.

## Scope

The repository contains one skill named `explain-first-principles`.

It has two modes:

1. **Explain mode** for concepts, designs, documents, architecture, and existing
   code.
2. **Guided-build mode** for creating new code incrementally.

Explain mode may activate from normal explanation requests. Guided-build mode
must be explicitly requested so routine coding work is not interrupted.

The skill adapts within the current conversation. It does not maintain a
persistent learner profile, lesson history, or external state.

## Core Principles

- Start from the problem, constraints, and smallest useful building blocks.
- Use simple English and define unavoidable jargon when it first appears.
- Prefer concrete examples over abstract descriptions.
- Read referenced code or documents before explaining them.
- Separate verified facts from assumptions or inferences.
- Match detail to the learner's demonstrated understanding.
- Ask a calibration question only when the necessary depth is unclear.
- Avoid unnecessary sections, analogies, diagrams, and quizzes.
- Never make an explanation simpler by making it incorrect.

## Explain Mode

The skill identifies the material type and selects the relevant explanation
path.

### Concepts

1. State the problem the concept solves.
2. Derive the concept from its smallest useful building blocks.
3. Give a concrete example.
4. Explain boundaries, trade-offs, or common misconceptions.

### Designs and Design Documents

1. State the goal and constraints.
2. Identify the main components and responsibilities.
3. Trace data and control flow.
4. Explain important decisions and trade-offs.
5. Surface risks, unresolved questions, and assumptions.

### Code

1. Explain the code's role in the larger system.
2. Identify inputs, outputs, and externally visible effects.
3. Walk through the execution path in small logical chunks.
4. Trace one concrete example using representative values.
5. Highlight important edge cases and common misunderstandings.

The paths are guidance rather than mandatory output templates. The agent omits
steps that do not improve understanding.

## Visuals

Use a visual only when relationships, state, sequence, or data flow would be
harder to understand as prose.

Preference order:

1. ASCII diagram that is readable directly in a terminal.
2. Mermaid when a reusable Markdown diagram is materially better.
3. Draw.io, Excalidraw, or another visual artifact when the user requests a
   file or the available environment supports it.

The visual must clarify the explanation rather than decorate it.

## Adaptive Interaction

Infer the learner's level from their vocabulary, questions, and prior turns.
Ask one calibration question only when uncertainty would materially change the
explanation.

At a useful checkpoint, the skill may ask one prediction or teach-back
question. It should not repeatedly quiz the learner or block a direct
explanation when the learner wants low interruption.

## Guided-Build Mode

Guided-build mode uses this loop:

```text
small goal -> mental model -> code chunk -> what/why explanation
           -> runnable check -> understanding checkpoint -> next chunk
```

Each chunk:

- implements one coherent idea;
- normally changes no more than about 30 lines;
- follows the codebase's existing conventions;
- avoids speculative abstractions and unnecessary dependencies;
- includes the smallest relevant validation or runnable check.

The agent stops after each chunk unless the user asks it to continue, show all
remaining work, or move faster.

An indivisible change may exceed the soft line limit when splitting it would
make the code invalid or harder to understand. The agent states that reason
before presenting the larger chunk.

Chunking must not remove correctness, input validation, error handling,
security controls, accessibility requirements, or required tests.

## Repository Structure

The repository is dependency-free and contains:

- the standard skill package and `SKILL.md`;
- `README.md` with installation, modes, triggers, and examples;
- an MIT `LICENSE`;
- this design specification.

No runtime scripts, persistent data store, or learner-profile format are
included.

## Validation

Validate the skill with representative prompts for:

1. explaining a technical concept;
2. explaining a design document;
3. explaining existing code;
4. guiding a new code implementation;
5. handling an unread or missing reference without inventing details;
6. respecting the guided-build chunk limit and stopping at checkpoints.

Confirm that the Skills CLI can discover and install the skill locally before
publishing the repository.

## Success Criteria

- A learner receives an accurate first-principles explanation in simple
  English.
- Concept, design, and code requests receive appropriately different
  treatment.
- Visuals appear only when useful and default to terminal-friendly ASCII.
- Questions and quizzes are adaptive rather than mandatory.
- Guided-build mode prevents large, dense code dumps by default.
- The repository installs as a portable skill without runtime dependencies.
