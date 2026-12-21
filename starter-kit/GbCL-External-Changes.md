# GbCL External-Change Policies

## Purpose

This playbook defines how Git-backed Change Ledger (GbCL) work proceeds when a repository already contains changes that do not belong to the current activity. It supplements [`GbCL.md`](GbCL.md) and should be loaded into the working context only when external changes are detected.

The policy aims to preserve existing work, prevent accidental mixed commits and allow each project to choose an appropriate level of automation.

## When to load this playbook

Inspect the repository state at two checkpoints:

1. before making any file change; and
2. immediately before staging or committing.

Load and apply this playbook if either checkpoint detects staged, unstaged, untracked, conflicted or newly appearing changes that are not already identified as part of the current GbCL activity.

If the second checkpoint reveals a change that was absent from the first checkpoint, treat it as concurrent external work. Re-evaluate the policy before proceeding; do not assume that the newly changed file belongs to the current activity.

## Definitions

- **Current activity changes** are file changes deliberately produced for the active GbCL record.
- **External changes** are changes that existed before the activity or appeared independently while it was in progress.
- **Target files** are files that the current activity needs to read-modify-write, stage or commit. `history-log.json` is always a target file for a file-changing GbCL activity.
- **Disjoint changes** affect files outside the current activity's target set.
- **Overlapping changes** affect a target file, even if the visible edits appear to be on different lines.
- **Project scope** is the project root directory identified by `project_id`.
- **Repository scope** is the complete Git worktree, which may contain several projects.

## Configuration

Each project may select one policy in the top-level `gbcl` object of its `history-log.json`:

```json
"gbcl": {
  "external_changes_policy": "TARGET_LOCKDOWN"
}
```

If the setting is absent, invalid or unreadable, apply `REPOSITORY_LOCKDOWN`.

`REPOSITORY_CAPTURE` cannot be authorized by a project-level setting. It requires an explicit repository-wide policy because it can affect other projects.

## Policy levels

The levels progress from least autonomous to most autonomous.

### `REPOSITORY_LOCKDOWN`

Stop before changing files if any external change exists anywhere in the repository. Report the affected paths and repository states. Do not edit, stage, unstage, stash, reset, clean or commit anything.

Use this as the safe fallback when a project has not selected another policy.

### `PROJECT_LOCKDOWN`

External changes outside the current project may remain untouched. Stop before changing files if any external change exists inside the current project.

Report out-of-project changes as informational context. Never include them in the project's commit or ledger.

### `TARGET_LOCKDOWN`

Proceed when external changes are disjoint from the current target files, whether they are inside or outside the project. Leave those changes untouched and stage only explicit current-activity paths.

Stop if:

- a target file is already changed;
- `history-log.json` is already changed;
- an external staged entry overlaps a target path; or
- the separation between external and current changes is uncertain.

Disjoint staged changes must not enter the current commit. Use an explicit-path commit or another verified isolation mechanism, then confirm the actual committed path list.

### `HUNK_ISOLATION`

Proceed in an already modified target file only when the external and current edits can be separated into unambiguous hunks. Stage and inspect the current activity's hunks individually.

Stop if a hunk contains mixed ownership, if one edit depends on the other, or if the resulting staged file would not be internally valid. Do not use hunk isolation for a pre-modified `history-log.json`; ledger ownership must be resolved or captured explicitly.

The final report must identify that hunk isolation was used and that external edits remain uncommitted.

### `PROJECT_CAPTURE`

Before starting the requested activity, capture all eligible pre-existing changes inside the current project in a separate GbCL commit. Leave changes outside the project untouched. After verifying the capture commit, begin the requested activity with a new UID and record.

The capture commit must:

- use the message `Capture pre-existing project changes`;
- contain its own GbCL record and UID;
- list the captured paths and their Git states;
- state that the changes pre-dated the activity;
- avoid attributing their authorship or correctness to the capturing agent; and
- record the limits of review and validation.

If a pre-existing `history-log.json` is valid and appendable, its existing changes and the new capture record may be committed together with explicit provenance limitations. If it is invalid, conflicted or cannot be interpreted safely, stop.

### `REPOSITORY_CAPTURE`

Capture eligible pre-existing changes across the repository before starting the requested activity. This policy is valid only when a repository-wide configuration explicitly authorizes it.

Group captured changes into separate project-specific commits wherever project boundaries can be determined. Each project's ledger describes only that project's capture. Do not use the current project's ledger to describe files belonging to another project.

Stop when a changed path cannot be assigned safely, a required project ledger is unavailable or the repository-wide capture procedure is undefined. Never approximate repository capture with a blind `git add -A`.

## Universal stop conditions

The configured policy does not override repository-integrity or security safeguards. Stop and report before writing or committing if any of the following applies:

- unresolved merge conflicts or unmerged index entries;
- a merge, rebase, cherry-pick or revert is in progress;
- suspected credentials, access tokens, private keys or other secrets appear in candidate files;
- a file changes while it is being reviewed, validated or staged;
- the project or repository boundary cannot be determined;
- a symlink, submodule or generated artifact has an unexplained state change;
- the ledger is invalid, conflicted or cannot be updated without ambiguous ownership; or
- the selected policy would require authority outside the current project that has not been granted.

These conditions also apply to `PROJECT_CAPTURE` and `REPOSITORY_CAPTURE`.

## Operational procedure

When external changes are detected:

1. Stop the normal GbCL workflow before editing or staging further.
2. Identify the Git root, project root and configured policy.
3. Capture the status at path and staging-state level without modifying it.
4. Classify each change as inside or outside the project, disjoint or overlapping, and staged, unstaged, untracked or conflicted.
5. Check the universal stop conditions.
6. Apply the configured policy exactly.
7. Recheck status immediately before staging or committing.
8. Stage explicit paths or hunks only; do not use broad staging commands in a dirty repository.
9. Inspect the staged diff and path list before the commit.
10. After committing, inspect the commit's actual path list and report all external changes that remain.

Do not automatically stash, reset, restore, clean, delete or overwrite external changes. These operations alter worktree or index state and require separate authorization when they are not an explicit part of the selected policy.

## Reporting severity

Report the outcome independently of the policy name:

- `INFO` — external changes were detected, remained disjoint and were safely excluded.
- `WARNING` — hunk isolation or an authorized capture policy was used; explain what remains and the provenance limits.
- `ERROR` — work stopped because the configured policy or a universal condition prohibited safe continuation.

Reporting severity describes what occurred; it does not select the behaviour.

## Capture-record example

An external-change capture record should not claim that the capturing agent created or substantively approved the captured work:

```json
{
  "id": "2025-01-01-capture-pre-existing-project-changes",
  "change_uid": "1735689600",
  "date": "2025-01-01",
  "actor": "AI assistant",
  "message": "Capture pre-existing project changes",
  "activity": "Captured changes that existed before the current activity.",
  "reviewed": [
    "Git status, file-level diff and candidate commit scope"
  ],
  "changes": [
    "Committed the pre-existing project working state without attributing its contents to the current task."
  ],
  "validation": [
    "Confirmed the capture commit contains only the reported project paths."
  ],
  "limitations": [
    "The provenance and substantive correctness of the captured changes were not established."
  ]
}
```

After a capture commit, the requested activity always receives a different UID, message, ledger record and commit.

## Origin and license

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- License: MIT; see `GbCL-LICENSE`
