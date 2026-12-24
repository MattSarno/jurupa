# Project docs

Every one of my projects has the same docs in the same places, so you or an agent always knows where to look.

## The docs

| File | What it holds |
|---|---|
| `README.md` | What the project is, why it exists, and how it works |
| `AGENTS.md` | What an agent must know before working in the project |
| `LICENSE` | The license |
| `docs/design.md` | How it is built: the stack, the concepts, the parts, and how they fit together |
| `docs/development.md` | How to build it: setup, testing, conventions, and deploying |
| `docs/adr/` | Why it is built that way, one decision per file |

## Writing them
- Go in the order of what, why, how, then examples if needed.
- Only write what is specific to the project. Anything true for every project belongs in this repo instead.
- Write each thing once and link to it from anywhere else.
- Leave out sections if there is nothing to say.
- Update the docs in the same change as the code.

## AGENTS.md

```
# <Project>

<what the project is>

<why it exists, and what matters most when making a choice in it>

## Working in <Project>
<the commands, the rules, and which doc to read when>
```

Only add a rule if the compiler, linter, and tests would not catch it.

## ADRs

Name them `docs/adr/NNNN-<title>.md`, starting at `0001`.

```
# NNNN: <the decision, in one sentence>

<what the issue is>

<why we need to solve it, and what our options were>

<how we decided, what we do now, and what it costs us>
```

Do not edit an accepted ADR. If the decision changes, write a new one that replaces it.
