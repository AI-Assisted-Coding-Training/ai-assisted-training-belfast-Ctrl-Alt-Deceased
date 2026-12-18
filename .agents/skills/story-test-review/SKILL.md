---
name: story-test-review
description: >-
  Review a user story for unclear acceptance criteria, risks, and unknowns, and suggest test scenarios traceable to their sources. Use when asked to assess a story's testability or derive scenarios from acceptance criteria.
---

# Story Test Review

Review the story and propose tests. Do not edit the story, write or run tests, or update the backlog unless separately requested.

## Review the story

1. Use the supplied story, file, or issue reference. If no story can be identified, ask for the story or its reference. If the story is available but incomplete, review what is present and flag what is missing. Cite the story and any supporting sources you used.
2. Keep the story's acceptance criterion IDs. If criteria are unnumbered, assign review-local IDs (`AC-1`, `AC-2`, ...) in source order and pair each with a short quote or faithful summary. If there are no explicit criteria, say so and reference specific story statements (`ST-1`, `ST-2`, ...); do not promote them to acceptance criteria.
3. Identify vague, missing, or conflicting behavior that affects what can be tested. For each gap (`G-1`, ...), cite the affected criterion or statement, state what is unknown, and give the decision or evidence needed to resolve it. Identify plausible risks (`R-1`, ...) separately, explaining the failure mode and its impact. Label inferred risks as such; they are not requirements.
4. Propose scenarios for the stated behavior and relevant failure or boundary cases. Use only expected outcomes supported by the story or an applicable cited source. If an outcome depends on an open question, mark the scenario **Blocked**, link the gap, and state what must be decided. If the scenario explores an inferred risk without a defined pass condition, mark it **Exploratory**, link the risk, and state what to observe instead of inventing an outcome.

## Report

- **Story and criteria**: Cite the story and list its criterion or statement IDs with their text or summaries.
- **Unclear criteria and unknowns**: List gap IDs, affected sources, and the decisions or evidence needed. Put gaps that block acceptance first.
- **Risks**: List risk IDs, affected sources, and potential impact.
- **Proposed test scenarios**: Use the table below. Use **Ready** for scenarios with a supported expected outcome. Link each row to a criterion or story statement, or to an identified gap or risk.

| Scenario ID | Source IDs | Given / When | Expected result or observation | Status |
|---|---|---|---|---|
| TS-1 | AC-1 | Preconditions / action | Observable result supported by AC-1 | Ready |

End with any criteria that lack a ready scenario and why. Distinguish proposed scenarios from tests that have actually run.
