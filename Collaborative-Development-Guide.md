# Collaborative Development & Branch Naming Guidelines

## Branch Types

- main — production-ready code (protected)
- release/x.y.z — used for preparing a new version (bug fixes only)
- hotfix/x.y.z-n — urgent fix for production
- feature/<desc> — new feature or functionality
- chore/<desc> — maintenance, dependencies, CI/CD updates
- refactor/<desc> — code cleanup or structure change without altering behavior
- docs/<desc> — documentation-only updates
- test/<desc> — testing or test framework updates

## Naming Rules

All branch names must:
- Follow the format: `<type>/<desc>`
- Be lowercase and use hyphens (-) as separators (no underscores, spaces, or camelCase)
- Be concise (≤ 50 characters after the prefix)
- Avoid personal names or ticket numbers in the branch name
- Optionally include a scope (like api/, mobile/, or ui/)

**Examples:**
- feature/user-authentication
- chore/ci-improvements
- refactor/data-layer-cleanup
- hotfix/null-pointer-crash
- release/2.4.0

## Commit Messages

Follow Conventional Commits to ensure clarity and automation in changelogs.

Format: `<type>(scope)?: <summary>`

Types include: feat, fix, docs, style, refactor, perf, test, chore, ci, revert.
Keep the summary under 72 characters, in the present tense, and without a period.
Add a body only when necessary to explain reasoning or impact.

**Examples:**
- feat(auth): add JWT refresh rotation
- fix(payments): handle 3DS failure callback
- chore(deps): update kotlin to 2.0.0

## Pull Requests

- PR titles should clearly describe the change and be prefixed by the branch prefix followed by ":" , e.g. “Feature: Add user authentication module”.
- PR descriptions should include: context, what (implementation summary), why (explanation of implementation choices) a, potentially future bugs or risks.
- All PRs must pass automatic checks and, in principle, undergo two reviews before merging; in exceptional cases, one review is sufficient.
- PRs must pass all CI checks. If a bug in sonar is found, consult the team.
- PRs should address the associated issue nothing more, nothing less.
- The SM ensures that developers review the PRs they've been assigned in a timely fashion, to not block other teammates.
- Any pull request that implements a large/important change set should be merged using the rebase strategy.

## Code Review

- Reviewers check for correctness, readability, performance, and test coverage.
- All comments should be addressed before merging.
- Use GitHub’s “suggestion” feature for inline improvements.
- Read the entire code, and comment on code that looks wrong or that you think could be improved. Ask questions when you do not understand a change. 
- **Remember to leave positive comments as well (e.g., congratulate the author for getting rid of an ugly hack).**
- When reviewing code for a new feature, check if design patterns are properly used and identify issues that may arise upon integration.
- When reviewing changes to existing code, the union of the code and the commit messages should explain the change in a way that will be understandable even several months later.
- Comments can and ideally should be prefixed with one word indicating the kind of comment it is, such as "Important" or "Nitpick" or "Question". Use prefixes consistently. Remember that your comments should talk about the code, not the author. Review the code reviewing section of the Collaborative Development lecture for many more tips on code reviews.


## Testing & CI/CD

- Every PR must include or update tests.
- CI must pass: build, unit tests, lint, format, and static analysis.
- Merges are blocked if coverage decreases below the threshold.


## Work In Progress (WIP)

- Use draft PRs for ongoing work.
- Avoid long-lived WIP branches; keep them short and frequently rebased.
- Use wip/ prefix only for temporary, non-mergable work.

## General Guidelines

- Rebase frequently to stay up-to-date.
- One feature → one branch → one PR.
- Reference issues in commits or PRs using Closes #123 if applicable.
- Maintain clarity, consistency, and traceability across the repository.

---

**Quick Template**

**Branch:**
`<type>/<short-desc>`

**Commit:**
`<type>(scope)?: <summary>`
(Optional body)

**PR Title:**
Short actionable summary

**PR Checklist:**
- [ ] Tests updated
- [ ] Docs updated (if needed)
- [ ] CI passed
- [ ] Reviewed and approved


Some of these guidelines were taken from the [Swent repository](https://github.com/swent-epfl/public)
