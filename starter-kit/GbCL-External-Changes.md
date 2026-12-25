# GbCL External-Change Policies

## Purpose

Use this playbook when a repository has external or unresolved changes. It supplements [`GbCL.md`](GbCL.md).

The rules protect existing work, prevent mixed commits and define how much automation a project allows.

## When to use it

Inspect Git state:

1. before starting or resuming an activity; and
2. immediately before staging or committing.

At the first check, identify any existing work from the same activity. Use this playbook if either check finds external or unresolved staged, unstaged, untracked, conflicted or newly appearing changes.

If a change appears after the first check and was not deliberately made for the current activity, treat it as concurrent external work. Reapply the policy. Do not claim it as current work.

## Definitions

- **Current activity work in progress:** deliberate, identified work for the active activity. It may come from this session or a resumed session. It is not external only because it is uncommitted.
- **External changes:** work known to pre-date the activity or to have been made independently.
- **Unresolved changes:** work whose owner, purpose or relationship to the activity is unknown. Do not treat it as current work without evidence.
- **Target files:** files the activity must modify, stage or commit. `history-log.json` is always a target for a file-changing activity.
- **Disjoint changes:** changes outside the target files.
- **Overlapping changes:** changes in a target file, even on different lines.
- **Project scope:** the project root directory containing the project's `history-log.json`.
- **Repository scope:** the complete Git worktree, which may contain several projects.

## Configuration

Set one policy in the top-level `gbcl` object:

```json
"gbcl": {
  "external_changes_policy": "TARGET_LOCKDOWN"
}
```

If the setting is missing, invalid or unreadable, use `REPOSITORY_LOCKDOWN`.

A project setting cannot authorize `REPOSITORY_CAPTURE`. That policy needs explicit repository-wide authorization.

## Policies

The policies go from least to most autonomous.

### `REPOSITORY_LOCKDOWN`

Continue the same activity if the only existing changes are its identified work in progress.

Stop before writing if any external or unresolved change exists anywhere in the repository. Report its path and Git state. Do not edit, stage, unstage, stash, reset, clean or commit. Do not start or mix another activity.

Use this policy when no valid policy is configured.

### `PROJECT_LOCKDOWN`

Continue the same activity if the only in-project changes are its identified work in progress.

External or unresolved changes outside the project may remain untouched. Report them as information. Stop before writing if any external or unresolved change exists inside the project. Never include out-of-project work in the project's ledger or commit.

### `TARGET_LOCKDOWN`

Continue if external and unresolved changes are disjoint from all target files. Leave them untouched and stage only explicit current-activity paths. A target already changed only by the same activity does not cause a stop.

Stop if:

- a target contains external or unresolved changes;
- `history-log.json` contains external or unresolved changes;
- an external staged entry overlaps a target; or
- ownership or separation is uncertain.

Do not include disjoint staged work. Use an explicit-path commit or another verified isolation method. Check the actual committed paths afterward.

### `HUNK_ISOLATION`

Continue identified work from the same activity normally.

If a target also has external edits, continue only when current and external edits form clear, independent hunks. Stage and inspect the current hunks one by one.

Stop if ownership is unresolved, a hunk mixes owners, one edit depends on another, or the staged file would be invalid. Do not isolate hunks in a pre-modified `history-log.json`; resolve or explicitly capture ledger ownership first.

Report that hunk isolation was used and that external edits remain uncommitted.

### `PROJECT_CAPTURE`

Before the requested activity, capture eligible pre-existing external changes inside the project in a separate GbCL commit. Do not capture current-activity work as pre-existing work. Resolve unresolved changes first. Leave out-of-project changes untouched.

The capture commit must:

- use `Capture pre-existing project changes`;
- have its own UID and GbCL record;
- list captured paths and Git states;
- say that the work pre-dated the activity;
- avoid claims about authorship or correctness; and
- state review and validation limits.

If the existing `history-log.json` is valid and appendable, commit its existing edits with the capture record and state the provenance limits. Stop if it is invalid, conflicted or unsafe to interpret.

After verifying the capture commit, start the requested activity with a new UID and record.

### `REPOSITORY_CAPTURE`

Use this only with explicit repository-wide authorization.

Before the requested activity, capture eligible pre-existing external changes across the repository. Do not capture current-activity work. Resolve unresolved changes first.

Create separate project commits where project boundaries are clear. Each ledger describes only its own project. Never use one project's ledger for another project's files.

Stop if a path cannot be assigned safely, a required ledger is missing, or the repository-wide procedure is undefined. Never use blind `git add -A` as repository capture.

## Always stop for these conditions

No policy overrides these conditions. Stop before writing or committing if:

- the index has unresolved conflicts or unmerged entries;
- a merge, rebase, cherry-pick or revert is in progress;
- candidate files may contain credentials, tokens, private keys or other secrets;
- a file changes while it is reviewed, validated or staged;
- the project or repository boundary is unknown;
- a symlink, submodule or generated file changes without explanation;
- the ledger is invalid, conflicted or has ambiguous ownership; or
- the policy needs authority outside the project and that authority is missing.

These stops also apply to both capture policies. Do not reclassify a stop condition as ordinary work in progress.

## Procedure

When you find external or unresolved changes:

1. Pause the normal GbCL workflow.
2. Identify the Git root, project root and configured policy.
3. Record each path and its staging state without changing it.
4. Classify each change as current, external or unresolved; inside or outside the project; disjoint or overlapping; and staged, unstaged, untracked or conflicted.
5. Check the universal stop conditions.
6. Apply the configured policy exactly.
7. Recheck status before staging or committing.
8. Stage explicit paths or hunks. Do not use broad staging in a dirty repository.
9. Inspect the staged diff and path list.
10. After committing, inspect the actual committed paths and report remaining external or unresolved work.

Do not automatically stash, reset, restore, clean, delete or overwrite external or unresolved work. These actions need separate authority unless the selected policy explicitly includes them.

## Reporting

Report the outcome separately from the policy:

- `INFO`: external or unresolved changes stayed disjoint and were excluded.
- `WARNING`: hunk isolation or authorized capture was used. State what remains and its provenance limits.
- `ERROR`: a policy or universal condition stopped the work.

The severity reports what happened. It does not choose the policy.

## Capture-record example

Do not claim that the capturing agent created or approved captured work:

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

The requested activity always gets a different UID, message, record and commit.

## Origin and license

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- License: MIT; see `GbCL-LICENSE`
