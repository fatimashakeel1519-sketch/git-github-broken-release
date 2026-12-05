# Changelog

## Documented final state
- Added project workflow, assignment checklist, submission folder, and release recovery guidance.
- Demonstrated a merge conflict in `conflict-demo.txt`; resolved it with a merge commit on the second branch.
- Added and then reverted a deliberately faulty release-note file.

## Fault injection and recovery evidence
- Faulty commit: `645a7e273a1b629089ba4de9d0ec1b645bdd7f7c`
- Revert commit: `3a18dea9296c1fb0a8b3ebecab7a18a1fffac6cf`
- Conflict-resolution merge commit: `392cb82d8a2e4b09929e88405fa40b7fc6cfdbd8`

## Release history (planned labels)
- `v1.0.0` — baseline
- `v1.0.1` — urgent fix
- `v1.1.0` — final documented state

**Important:** These version labels are not published Git tags or GitHub Releases yet. Publish them in GitHub Releases and attach the correct commit after verifying the final state. Do not present the planned labels as completed releases.
