# Planning Poker - "Ctrl Alt Deceased"

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

## Team Members
Alex
Lee 
Emily

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages: https://ai-assisted-coding-training.github.io/ai-assisted-training-belfast-Ctrl-Alt-Deceased/
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Running a room

1. Open the deployed site, enter a display name, and choose **Create room**.
2. Share the room link, or choose **Show join QR code** as the facilitator. Teammates can scan it from your screen, or you can send it with **Share QR code** in browsers that support image sharing. Use **Download PNG** to save the QR code and attach it in your team chat. Teammates open the link, enter their names, and choose **Join room**. The QR code is generated in the browser without sending the room link to a QR service.
3. Agree on the ticket in your team chat or call. The facilitator can enter a ticket number as a background watermark on their own screen. It isn't shared or saved. Anyone in the room except the facilitator can choose and change a private Fibonacci estimate before reveal.
4. The facilitator can reveal when all connected voters have voted and at least one estimate remains. If the facilitator leaves, the backend promotes the longest-connected participant; their existing vote still counts, but they can no longer vote.
5. If at least two estimates were revealed and all match, everyone present sees a silent agreement notice. It stays for that round even if someone leaves. People who join after reveal can see the current results but do not get the notice.
6. The facilitator can choose **Reset votes** to start another round in the same room. Discarding unrevealed votes requires confirmation. Once the reset is confirmed by the server, voting progress and the agreement notice clear, and participants can vote again immediately.

Participant portraits dance when the room confirms a first vote in the round, without showing its value. When one eligible voter is left for 20 continuous seconds on your screen, their portrait looks sad and stomps until that changes. Reduced-motion settings disable the animations without hiding voting status.

Shared ticket details and a separate opening step are not managed by the app. Sharing a ticket number with everyone, including late joiners and a promoted facilitator, requires a backend contract update. People who join before reveal can vote. Rejoining creates a fresh participant.

Grouping estimates by Developer or QA/tester ([#10](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/10)) is blocked until the backend contract supports sharing an optional role per connection.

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
