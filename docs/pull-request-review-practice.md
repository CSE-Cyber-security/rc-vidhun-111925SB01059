# Pull Request and Code Review Practice

## Purpose
This guide records a simple workflow for proposing and reviewing changes with GitHub pull requests.

## Before opening a pull request
- Create a separate branch for one focused change.
- Keep the change small and explain why it is needed.
- Check the changed files for mistakes, secrets, and unrelated edits.
- Run the relevant checks or tests.

## Pull request description
A useful pull request description should include:
- **What changed:** summarize the files or behavior changed.
- **Why:** explain the reason for the change.
- **How to test:** list the checks performed and their results.
- **Review notes:** call out anything that needs special attention.

## Code review checklist
- Does the change match its stated purpose?
- Is the code or documentation clear and maintainable?
- Are edge cases and error handling considered?
- Are tests or verification steps appropriate?
- Does the change introduce unrelated files or expose sensitive data?

## Responding to feedback
1. Read each comment carefully and ask for clarification when needed.
2. Make the requested correction in the same feature branch.
3. Reply with what was changed and how it was verified.
4. Re-run relevant checks and request another review.

## Practice review notes
For this documentation-only change:
- The guide is organized into preparation, description, review, and feedback steps.
- No application code is changed.
- Manual verification: read through the Markdown headings and checklist for clarity.
