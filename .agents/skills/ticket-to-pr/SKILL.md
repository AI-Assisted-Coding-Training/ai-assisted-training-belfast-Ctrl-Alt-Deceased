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

Read the relevant code and repository instructions. Plan the smallest changes that satisfy the acceptance criteria, the checks that will verify them, and what the pre-PR review should look for. Clarify material ambiguity rather than inventing requirements. Continue directly to implementation once the plan is clear.

## 3. Implement, review, and open the pull request

Implement the plan, run the planned checks, and review the diff against the ticket and repository instructions. Fix issues in scope and rerun affected checks. If the plan needs to change, revise it and continue as long as the work stays within the ticket's scope. If a required check cannot pass or a review finding remains unresolved, report the blocker instead of opening the PR.

Invoke [create-pull-request](../create-pull-request/SKILL.md) to commit, push, and open the PR. Pass along the issue reference and actual check results. Return the PR link, a brief change summary, and the check results so the user can review the implementation on GitHub. Do not merge the PR or enable automation.
