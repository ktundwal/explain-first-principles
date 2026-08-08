# explain-first-principles

An agent skill for understanding technical concepts, designs, documents,
architecture, and code from first principles without dense explanations or
large code dumps.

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
calibration or teach-back question when useful. It defines unfamiliar technical
terms on first use and never invents the contents of an unread reference.

## What It Explains

- Concepts: problem, building blocks, example, and limits
- Designs: goals, components, flows, trade-offs, risks, and assumptions
- Code: role, inputs/outputs, execution path, concrete trace, and edge cases
- Guided builds: one coherent code chunk at a time, normally about 30 changed
  lines or fewer. An indivisible exception states its reason and approximate
  size; a chunk likely over about 40 lines requires confirmation before code
  and cannot exceed 50 lines.

## Development

The behavior scenarios and before/after results are in
[`evals/evaluation.md`](evals/evaluation.md).

List the skill locally:

```bash
npx skills add . --list
```

The evaluation harness uses fresh GitHub Copilot CLI agents. The skill is a
standard `SKILL.md` package, so the Skills CLI installs it to the supported
agent surfaces configured on your machine.

## License

[MIT](LICENSE)
