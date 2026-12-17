---
name: create-pull-request
description: Prepare a pull request from the user's current changes by reviewing the diff, running relevant checks, creating a clear commit and PR, and reporting the result. Use whenever the user asks to create or open a pull request from their changes.
---

# Create Pull Request

Turn the user's current repository changes into a focused, reviewable pull request. Preserve the user's work, describe only what the changes actually do, and never claim checks passed unless they were run successfully.

## Workflow

1. **Inspect the repository and changes.**
   - Check the current branch and working tree with `git status --short --branch`.
   - Review both staged and unstaged diffs. Identify untracked files without reading unrelated or sensitive files.
   - Check the base branch and existing pull requests with `gh` so you do not duplicate a PR.
   - If there are no relevant changes, or the changes do not have a clear purpose, stop and ask the user what to include or what outcome they want.
   - Treat existing user changes as theirs: do not discard, overwrite, or stage unrelated files.

2. **Prepare the change.**
   - Summarize the intended change from the diff and relevant repository context; do not invent requirements or outcomes.
   - Run the smallest relevant tests, lint, or build checks available. If no suitable checks exist, say so.
   - If on the repository's base branch, create a descriptive working branch before committing. Otherwise, keep the current branch unless it is clearly unrelated or already has a PR.
   - Stage only the files for this change by name. Review the staged diff before committing.

3. **Write a commit message.**
   - Follow the repository's commit style. Keep the subject concise and descriptive.
   - In the commit body, summarize the change and include one short, accurate fact about Christmas instead of a joke. Keep the fact separate from the change summary and never let it obscure the change. For example: "Christmas Day is observed on December 25 in many Christian communities."
   - Do not make a commit if there are no new changes to commit.

4. **Create the pull request.**
   - Push the working branch and open a PR against the correct base branch when the user's request is to create/open the PR.
   - Use a clear title and a body based on the actual diff: purpose, key changes, and checks performed (or not run). Link an issue only when one is known.
   - Follow any repository PR template if present. Do not merge the PR or enable automation unless explicitly asked.

5. **Report the result.**
   - Provide the PR link, a brief summary, and the checks that ran and their outcomes.
   - If a step fails, explain the failure and stop before presenting the PR as successfully created. Do not hide errors or silently change the plan.

## Safety

- Never use destructive Git commands or rewrite shared history.
- Never include secrets, generated files, or unrelated user changes in a commit.
- Do not force-push. If the branch cannot be pushed normally, explain why and ask how to proceed.
- A request to prepare a PR description is not permission to commit, push, or create the PR; stop at the requested scope.
