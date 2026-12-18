## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.

## Project context

Planning Poker is a browser-based agile estimation app for private team voting and shared reveal.

- Product behavior and acceptance criteria come from the project backlog.
- Always read and follow [docs/api-contract.md](docs/api-contract.md) when planning, implementing, reviewing, or testing backend integration. It is the source of truth for supported backend behavior.
- If a backlog requirement conflicts with the contract or needs an undocumented capability, flag the gap and coordinate with the backend maintainers. Do not invent protocol messages, fields, or behavior, or rely on them before the contract is updated.
- `.agents/skills/` contains workflows for backlog work, idea grilling, and transcript processing.
- No frontend application file exists yet.
