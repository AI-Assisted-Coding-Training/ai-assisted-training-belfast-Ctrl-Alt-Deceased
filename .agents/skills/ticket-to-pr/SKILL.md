---
name: ticket-to-pr
description: >-
  Take a GitHub backlog ticket from fetch through planning, implementation, checks, and pull request creation in one request. Use when the user wants the full ticket-to-PR workflow and will review the pull request at the end.
---

# Ticket to Pull Request

Run all three steps in order without asking for approval to advance. A request to run the full workflow authorizes implementation and opening a pull request for the specified ticket; a fetch-only or plan-only request does not. Keep the issue number, acceptance criteria, and plan in context. Pause only if required information is missing, a material requirement needs clarification, or a blocker prevents safe completion.

## 1. Fetch the ticket

Ask for the GitHub issue number or URL if it is missing. Invoke [backlog-assistant](../backlog-assistant/SKILL.md) and follow only its Fetch workflow. Use the issue link, scope, and acceptance criteria to plan the work.

## 2. Plan the implementation and review

Read the relevant code and repository instructions. Plan the smallest changes that satisfy the acceptance criteria, the checks that will verify them, and what the pre-PR sub-agent review should look for. Clarify material ambiguity rather than inventing requirements. Continue directly to implementation once the plan is clear.

## 3. Implement, review, and open the pull request

Implement the plan and run the planned checks. If the plan needs to change, revise it and continue as long as the work stays within the ticket's scope.

### Review by a sub-agent on a different model family

Do not review your own diff. Delegate the review to a sub-agent (the `code-review` agent type) that always runs on **`gpt-6.2-sol`** (GPT family), a different family from the Claude model that normally does the implementation. Different families have different blind spots, so the reviewer is less likely to share the implementer's mistakes. Do not substitute `gpt-6.3-astra`.

- Set the sub-agent's `model` to `gpt-6.2-sol`; this skill is a user-level requirement that authorizes the override. If the implementer is itself a GPT model, stop and ask the user which non-GPT model to use instead.
- Give it the issue link, acceptance criteria, plan, planned checks, actual check results, and the repository instructions. Ask for high-confidence bugs, unmet acceptance criteria, and instruction violations only.
- Tell the user the reviewer model (`gpt-6.2-sol`) and why it was chosen, before opening the PR and again in the final report.
- Fix findings in scope and rerun affected checks. If a required check cannot pass or a finding remains unresolved, report the blocker instead of opening the PR.

Invoke [create-pull-request](../create-pull-request/SKILL.md) to commit, push, and open the PR. Pass along the issue reference and actual check results. Return the PR link, a brief change summary, the check results, the reviewer model and why it was chosen, so the user can review the implementation on GitHub. Do not merge the PR or enable automation.
