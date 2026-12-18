# Planning Poker - "Ctrl Alt Deceased"

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

## Team Members
Alex
Lee 
Emily

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone the repository.
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.

## Project structure

| Path | Contents |
|---|---|
| `docs/` | Project documentation, including the [API contract](docs/api-contract.md) |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

The application is built as a static site and deployed to GitHub Pages. Visit the [deployed site](https://ai-assisted-coding-training.github.io/ai-assisted-training-belfast-Ctrl-Alt-Deceased/).

## How we work

- In Copilot Chat, say `Use story-test-review on this story` to flag unclear acceptance criteria, risks, and unknowns and get test scenarios linked to their sources. See the [story-test-review skill](.agents/skills/story-test-review/SKILL.md).
- In Copilot Chat, say `Use ticket-to-pr to implement #7 and open a PR`. The [ticket-to-pr skill](.agents/skills/ticket-to-pr/SKILL.md) fetches the ticket, plans and implements it, runs checks, and opens a PR for your review without asking you to approve each step.
- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
