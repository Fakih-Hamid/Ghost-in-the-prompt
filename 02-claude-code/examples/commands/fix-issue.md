---
description: Analyze and fix a GitHub issue
argument-hint: <issue number>
---

Fix GitHub issue #$ARGUMENTS.

1. Read the issue with `gh issue view $ARGUMENTS`.
2. Understand the problem. If it's unclear, stop and ask your questions.
3. Find the relevant files in the codebase.
4. Write a test that reproduces the bug and check that it fails.
5. Fix the code until the test passes.
6. Run the linter and the type-check.
7. Summarize what you changed and why, in 5 lines max.

Don't commit: I'll review first.
