## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.

## Project context

Planning Poker is a browser-based agile estimation app for private team voting and shared reveal.

- Product behavior and acceptance criteria come from the project backlog.
- The separately maintained backend's WebSocket contract is in [docs/api-contract.md](docs/api-contract.md); it has no persistence or reconnect/resume support.
- `.agents/skills/` contains workflows for backlog work, idea grilling, and transcript processing.
- No frontend application file exists yet.
