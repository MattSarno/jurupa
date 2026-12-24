# Jurupa 🌰

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

My AI home base! The place every idea starts, every agent works, and every project grows from.

> The Jurupa Oak is a colony of Palmer's oak in the hills of Southern California, about 13,000 years old. Wildfires repeatedly burn its stems down to the ground but the roots send up new ones each time. This repo is my root crown and the projects are the stems.

## Why

Agents are only as good as what they know when the session starts. Spread that across a dozen repos and each project ends up with its own drifting copies of how I work. Jurupa keeps the shared parts in one place: the skills, the flow, and the architecture decisions that span all of my projects. This leaves projects focused on the important things that are unique to them.

## How it works

Agent sessions all start in this repo's root. This makes sure they always load the top-level `AGENTS.md` instructions. Projects clone into the nested `projects/` folder. When an agent starts working in one of them, it reads that project's `AGENTS.md`. This is the core context loop that this structure enables.

```
jurupa/
├── AGENTS.md            the rules and the project map
├── .agents/skills/      shared skills
├── docs/
│   ├── development.md   how I want code written
│   ├── project-docs.md  what each doc in a project holds
│   └── adr/             decisions that span projects
├── scratch/             a throwaway workspace for agents (gitignored)
└── projects/            each project in its own git repo (gitignored)
    └── my-web-app/      an example project
        ├── AGENTS.md    read when an agent works in here
        ├── docs/        project docs, shaped per project-docs.md
        └── src/         the code
```