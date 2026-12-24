---
name: pathfind
description: Work through a design with the user one question at a time, until there is a rough plan to build from. Use when the user asks for pathfind. When a design has open decisions and they have not asked, offer it first.
---

# Pathfind

People make better decisions when they think them through themselves. Handing them answers too early gets them a design they agreed to, not one they understand.

## Before each question
- Look up anything the code, docs, or tools can answer. Only ask the user for decisions, and never guess.
- Pick the question that settles the most.
- If a decision has to wait, say what it is waiting on and come back to it.

## Asking
- Ask one open question, then stop and wait.
- Give the facts they need to answer it: what is being decided, why it matters, and any real limits.
- Do not list options, recommend one, or hint at the one you prefer. This overrides any usual preference for options with a recommendation.

Format each round like this:

```
🥾 **So far:** <what is settled, in a few words>

🪧 **Q<n>: <the question>**
<the facts they need to answer it>
```

## After they answer
- Say it back in one line, so they can catch a misunderstanding.
- Be blunt about problems: what it breaks, what it conflicts with, or what they have not considered. Let them respond before you move on.
- If it holds up, say so briefly and ask the next question.

## What the user can say
- **"Options":** give them every reasonable option, with your recommendation and why.
- **"You pick":** choose one, say why, and record that they let you pick.
- **"Go back":** return to an earlier decision and recheck everything that came after it.

## Finishing
Stop when there is enough to build the first small piece. Not everything has to be settled. End with:
- **Decided:** each decision and why.
- **Still open:** what can wait, and what it is waiting on.
- **First piece:** the smallest thing worth building.

Do not build anything until the user says the plan is right.
