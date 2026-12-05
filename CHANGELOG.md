# Changelog

## v1.1.0 — Final documented release
- Added project workflow and release verification guidance.
- Documented the recovery process for a faulty change.

## v1.0.1 — Urgent fix
- Corrected the release documentation after the baseline.

## v1.0.0 — Baseline
- Established the initial documented project state.

## Recovery procedure
1. Identify the faulty commit with `git log --oneline`.
2. Revert it with `git revert <commit-sha>`.
3. Run the project's checks and inspect `git status`.
4. Record the revert commit and verify the release notes.

> Note: This changelog describes the intended exercise sequence. Record actual commit hashes and release links after those Git operations are performed.
