---
name: multi-finding-review-fix
description: "Triage and implement a prioritized list of audit findings against a known base commit, with reproducible verification and clean isolation of pre-existing failures."
owner: user
updated: 2026-12-07
---

1. Create or use an isolated worktree and reset/rebase it onto the exact target base commit named by the review.
2. For each finding, inspect the real base code first and reproduce the trigger or prove the path is unreachable. If the live path is already guarded, state that and only fix any remaining latent hazard.
3. Implement the smallest fix per finding; add targeted tests where behavior is testable.
4. Run the project's real checks: full test suite, typecheck/lint, and generated-artifact builds.
5. If some tests fail, create a clean worktree at the untouched base commit and run the same failing tests there. Report failures reproduced at base as pre-existing and unrelated.
6. For generated UI bundles, rebuild and use git diff --exit-code to prove the checked-in output is fresh.
7. Commit locally only, never push/deploy, and report files changed, commands run, pass/fail counts, and any remaining pre-existing failures.
