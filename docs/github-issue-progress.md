# GitHub issue progress — 18 December 2026

**Recommendation: keep all seven issues open.** Mark #6 and #7 as partially addressed in progress notes. The deployed app supports basic live Planning Poker, but it does not yet satisfy either story's full acceptance criteria.

## Issue-by-issue recommendation

| Issue | Status against the code | Recommended GitHub action |
|---|---|---|
| [#5 — Run Live Planning Poker Sessions](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/5) | **In progress.** The basic room, private vote and reveal workflow is deployed; several features in the epic are still missing. | Keep open. Optionally add an epic summary linking to the progress on #6 and #7. |
| [#6 — Estimate a shared ticket privately](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/6) | **Partially addressed by [PR #12](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/pull/12).** Share links, name entry, Fibonacci voting and reveal exist. Shared tickets, an explicit voting-open step, fixed eligibility and the required empty-round guidance do not. | Keep open. Post a progress comment noting what #12 delivered and what remains. Prioritize this story next. |
| [#7 — Run independent, capped team sessions](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/7) | **Partially addressed.** Four-way isolation passed for backend rosters and votes, but there are no shared tickets to verify. The deployed 11-person limit is unverified and the browser has no room-full-specific message. | Keep open. Record the isolation evidence; coordinate capacity and error signaling with the backend maintainers. |
| [#8 — Update tickets and start new rounds](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/8) | **Not addressed.** No ticket correction, next-ticket workflow, discard confirmation or room-wide colour change. The backend's generic reset is only a building block. | Keep open; schedule after #6's shared ticket and round workflow. |
| [#9 — Notify the team when estimates match](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/9) | **Not addressed.** Revealed estimates are listed, but matching votes do not trigger a notification. | Keep open. Verify the one-time announcement, departure and late-join behaviour when implemented. |
| [#10 — Compare revealed estimates by participant role](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/10) | **Not addressed.** No role selection, shared role display or grouping of revealed estimates. | Keep open. Coordinate how optional roles will be shared per connection. |
| [#11 — Track voting progress and remind participants](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/issues/11) | **Not addressed as a story.** The facilitator sees an aggregate waiting count, but there are no avatars, per-person voting statuses, or 30-second text/audio reminders. | Keep open. Build on #6's shared eligibility and coordinate a shared round start time. |

## Acceptance criteria to check before closing #6 or #7

### #6 — Shared ticket and private round

| Criteria | Evidence and remaining work |
|---|---|
| AC01 | Share link and display-name join are implemented. PR #12 reported creating a room in a browser; the full cross-browser join flow was not rerun here. |
| AC02–AC04 | Visible voting guidance and the exact Fibonacci deck exist. There are no shared ticket fields or facilitator-controlled open step. Late arrivals can vote before reveal, contrary to AC04. |
| AC05 | The UI hides voting controls from the facilitator. Live backend snapshots withheld estimates before reveal. The audit did not verify server-side refusal of facilitator votes. |
| AC06–AC07 | The frontend recalculates from the current roster. Live host promotion retained the promoted user's estimate **after reveal**; run the acceptance case **before reveal**, including an eligible voter leaving. |
| AC08–AC09 | The reveal control checks current non-facilitators and at least one estimate, not the fixed eligible set required by the story. With no voters or estimates the UI suggests sharing the room link, not starting a new session. |
| AC10 | Live backend clients received the same results and the backend rejected a post-reveal vote. The UI also hides the cards after reveal; no multi-browser UI run was performed. |

### #7 — Isolation and capacity

| Criteria | Evidence and remaining work |
|---|---|
| AC01–AC02 | Account-free unique links are implemented. Live backend rosters and results stayed separate across four rooms; test shared-ticket isolation once #6 delivers shared tickets. |
| AC03–AC04 | Duplicate names used separate connection IDs in the live test. Test separate browser tabs, observer seats, admission of the 11th connection, refusal of the 12th, and two competing joins for the last place. The documented default is 50; the deployed limit was not checked. |
| AC05 | The UI allows retry but shows a generic connection failure. Agree on a browser-visible full-room signal and test it against an unrelated failure. The documented HTTP 403 upgrade refusal alone does not establish that the browser can classify it. |
| AC06–AC07 | A rejoin had a fresh ID and no vote in the smoke test, but the original connection had not voted. Test a voter leaving and rejoining, and show that a retry succeeds after a departure frees a seat in a full room. Abrupt-disconnect timing remains open. |

## Validation and sources

- Reviewed `main` at `ed0b5a7`: [the frontend](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/blob/ed0b5a72b3227e5e84519fa0b1fd75bcd95852ab/index.html#L209), the [README](https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-belfast-Ctrl-Alt-Deceased/blob/ed0b5a72b3227e5e84519fa0b1fd75bcd95852ab/README.md#running-a-room), and the [backend API contract](api-contract.md#connecting). GitHub reported all seven issues open. The checkout later switched to a feature branch; the findings describe `main` and the deployed app, not that feature branch.
- Inline JavaScript syntax check passed. The [deployed HTML](https://ai-assisted-coding-training.github.io/ai-assisted-training-belfast-Ctrl-Alt-Deceased/) matched the audited `main` checkout byte for byte.
- A live WebSocket smoke test used four temporary rooms with two connections each. It checked independent rosters and results, duplicate-name connections, vote changes, pre-reveal privacy, shared reveal, post-reveal vote refusal, promotion after reveal and fresh rejoin identity. The test did not exercise the browser UI, full-room behaviour, shared tickets or rejoining after previously voting.
- No GitHub issues were changed during this audit.

## Claude Opus assessment and next actions

Claude Opus 5.5 reviewed the audit findings independently; it did not rerun the tests. It agreed that none of the issues is ready to close and flagged the main risks of premature closure: treating the merged PR as completion of #6, treating roster/vote isolation as ticket isolation, and treating an HTTP 403 refusal as proof of browser feedback.

1. **Record progress on #6 and #7.** Comment on the existing issues rather than creating duplicate stories for existing acceptance criteria. Use `Part of #6` or `Part of #7` for partial PRs, not closing keywords.
2. **Coordinate the shared round contract for #6 first.** Agree how ticket details, voting-open state and the eligible voter list are shared across clients and facilitator handover. If the backend team needs its own tracking issue, link it to #6 rather than copying the story.
3. **Resolve the capacity contract for #7.** Confirm the deployed admission limit, atomic handling of the last place, and the browser-visible refusal and retry behaviour. This can be coordinated in parallel with #6.
4. **Run separate-browser acceptance tests before closing either story.** Prioritize late arrivals, pre-reveal handover, empty rounds, four-way ticket isolation, the last-place race, retry and rejoin after voting. Reassess the epic after its remaining scope has been delivered.
