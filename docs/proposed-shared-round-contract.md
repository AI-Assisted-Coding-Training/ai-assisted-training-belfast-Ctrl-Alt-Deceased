# Proposed backend extension: shared ticket and voting round (#6)

**Status: proposal.** The deployed backend does not implement this yet; the frontend expects it. Everything else in [api-contract.md](api-contract.md) is unchanged.

## Client → server

```json
{ "type": "openVoting", "ticket": { "number": "PP-12", "name": "Add login", "description": "" } }
```

- Host-only. `number` and `name` are required (trimmed, non-empty); `description` may be blank.
- Rejected with `Only the host can open voting` for non-hosts, `Voting is already open` if open, `Invalid openVoting message` for bad shape, and `At least one participant is required` if the host is alone.
- On success the server stores the ticket, sets `votingOpen: true`, and captures `eligibleIds`: the ids of every connected user except the host at that moment.
- `vote` is rejected (`Voting is not open` / `Not eligible to vote`) before voting opens, from users not in `eligibleIds`, and from the current `hostId` (including a promoted host). An estimate a user cast before being promoted stays in `votes`.
- `reveal` and `reset` behave as before; `reset` also clears `ticket`, `votingOpen` and `eligibleIds`.

## Server → client `state` additions

```json
{ "ticket": { "number": "PP-12", "name": "Add login", "description": "" }, "votingOpen": true, "eligibleIds": ["user-def456"] }
```

- `ticket` is `null` and `votingOpen` is `false` until the host opens voting; `eligibleIds` is `null` until then.
- `eligibleIds` is fixed when voting opens and is never extended, so later arrivals observe only. Ids of users who have left may remain; the frontend intersects it with `users[]`.
- Ticket, `votingOpen` and `eligibleIds` live in room state, so a promoted host continues the round and any estimate they cast before promotion stays in `votes`.
- The server does not enforce wait-for-everyone before `reveal`; the frontend gates the control.

## Frontend behaviour

- Voting readiness = eligible users still connected, excluding the current host, who have not voted.
- Reveal is enabled only when that count is 0 and at least one estimate exists. If neither eligible voters nor estimates remain, the facilitator is directed to start a new session.
- For local testing, `?backend=ws://localhost:PORT/ws` overrides the endpoint when the page is served from `localhost`.
