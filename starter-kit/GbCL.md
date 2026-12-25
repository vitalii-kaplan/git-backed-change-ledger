# Git-backed Change Ledger (GbCL)

**Protocol version:** 1.3

## Purpose

Git-backed Change Ledger (GbCL) links a structured project ledger to the exact file changes stored in Git.

The ledger explains a completed checkpoint: its purpose, scope, review, validation, findings and limits. The Git commit is the authoritative file change. A shared change UID and message link them without storing the commit hash in the ledger.

Use GbCL when Git history alone is too brief and a narrative log alone cannot show the exact changes.

## Core model

GbCL has two states:

- **Work in progress:** identified, uncommitted changes for one active activity.
- **Completed checkpoint:** one ledger record and one Git commit for a finished, authorized logical change.

Intermediate edits do not need completed ledger records. The durable link is created only at the checkpoint.

Each completed checkpoint has:

1. a record in `history-log.json`; and
2. a commit that includes the changed files and the ledger update.

The record and commit share the change UID and short message. The UID is the durable join key within the project ledger. Do not store the commit hash in the same record: it does not exist before the commit, adding it would change the commit, and rebases or cherry-picks may change it.

## Protocol versioning

The protocol version applies to the core rules in this file, `GbCL-External-Changes.md`, and the adoption requirements distributed with them.

Use `MAJOR.MINOR`:

- Increase `MAJOR` for an incompatible change to required records, linkage, workflow or policies.
- Increase `MINOR` for a backward-compatible rule, capability or clarification.
- Do not change the version for wording, formatting or typo fixes that do not change behavior.

The version shown below the title is authoritative. Keep it separate from:

- ledger `schema_version`, which identifies the ledger structure; and
- `gbcl.revision`, which identifies the exact source tag or commit.

When promoting a root protocol revision to `starter-kit/`, copy the same protocol version and record it in the starter ledger template.

## Identifiers and message

### Project ID

Choose a stable project ID at initialization and store it as `history-log.json.project_id`. An in-repository project directory name can serve as the initial value. Use the stored ID across clones, worktrees and directory renames. Existing projects retain their configured ID when upgrading.

### Change UID

During checkpoint preparation, generate the UID from the current POSIX time in whole seconds. Store it as a JSON string:

```json
"change_uid": "1735689600"
```

Generate it only after the scope and outcome are stable. Use one UID per completed checkpoint and never reuse it. If the value already exists, wait for the next second.

### Message

During checkpoint preparation, choose a short imperative message that describes the outcome. Use exactly the same capitalization and punctuation in the ledger and commit subject.

Keep details in the ledger, not in the subject.

### Commit subject

Use `MESSAGE [CHANGE_UID]` for every checkpoint, including initialization.

```text
Update evidence checklist [1735689600]
```

Separate the message and bracketed UID with one space. Store only the message text in the ledger's `message` field. Keep `project_id` in the ledger metadata.

## Ledger record

GbCL extends the project's append-only `history-log.json`. It does not replace existing descriptive fields. A typical record is:

```json
{
  "id": "2025-01-01-update-evidence-checklist",
  "change_uid": "1735689600",
  "date": "2025-01-01",
  "actor": "AI assistant",
  "message": "Update evidence checklist",
  "activity": "Updated the evidence checklist after reviewing the current source documents.",
  "reviewed": [
    "The files, evidence and instructions actually examined"
  ],
  "changes": [
    "A factual description of each material file or content change"
  ],
  "key_findings": [
    "Material conclusions that should remain available to future work"
  ],
  "validation": [
    "Checks actually performed and their results"
  ],
  "limitations": [
    "Outstanding checks, assumptions and boundaries"
  ]
}
```

Projects may add fields or omit optional fields that do not apply. Follow these rules:

- `id`: keep the project's readable semantic ID, if it uses one.
- `change_uid`: use the exact UID from the commit subject.
- `message`: use the exact message from the commit subject.
- `activity`: state the purpose and outcome.
- `reviewed`: list only what was reviewed. Do not imply human approval unless it occurred.
- `changes`: describe material changes, not only filenames.
- `key_findings`: record durable findings separately from actions.
- `validation`: list only completed checks and their results.
- `limitations`: record unresolved issues, assumptions and scope limits.

Store the project ID at the top level of the ledger.

```json
{
  "schema_version": "1.2",
  "project_id": "example-project",
  "gbcl": {
    "protocol_version": "1.3"
  },
  "records": []
}
```

## Workflow

GbCL does not authorize commits. Authority must come from the user, repository policy, automation policy or another applicable source.

For a file-changing activity:

1. Read the project guidance and ledger.
2. Inspect Git state. Identify current work, external work and unresolved work.
3. Define one activity and its initial target paths.
4. Make and review provisional edits for that activity.
5. Run validation appropriate to the intended outcome.
6. Obtain any required commit authorization.
7. Generate an unused UID and choose the final message.
8. Append one truthful record. Include the activity, reviewed material, changes, findings, completed validation and limits.
9. Parse the ledger. Inspect the full working-tree diff.
10. Recheck Git state for concurrent, external or unresolved changes.
11. Stage only related paths, including `history-log.json`.
12. Inspect the staged diff and path list. Confirm one logical change in one project.
13. Commit with `MESSAGE [CHANGE_UID]`.
14. Verify the commit. Report its hash, subject and actual paths.

If authorization is required but missing, stop after Step 5. Leave the edits uncommitted, report them as work in progress, and do not generate the final UID, append the completed record, stage or commit.

Commit the ledger update and every file it describes together. Commit editable sources with regenerated outputs when they form one completed change.

## External and unresolved changes

Inspect Git state before starting or resuming an activity and again before staging or committing.

Identified work from the same activity may remain uncommitted. It is not external work. If you find external or unresolved changes, follow [`GbCL-External-Changes.md`](GbCL-External-Changes.md).

A project may set one policy in its ledger:

```json
"gbcl": {
  "protocol_version": "1.3",
  "external_changes_policy": "TARGET_LOCKDOWN"
}
```

Project policies are `REPOSITORY_LOCKDOWN`, `PROJECT_LOCKDOWN`, `TARGET_LOCKDOWN`, `HUNK_ISOLATION` and `PROJECT_CAPTURE`. `REPOSITORY_CAPTURE` needs separate repository-wide authorization.

If the setting is missing, invalid or unreadable, use `REPOSITORY_LOCKDOWN`. The external-change document defines all policy behavior, stop conditions, capture rules and reporting levels.

## Scope and atomicity

Commit stable, reviewable and authorized checkpoints, not every edit. Several drafts may form one checkpoint. A long activity may use intermediate checkpoints when each boundary is coherent and separately authorized. Each checkpoint gets its own UID, record and commit.

Do not mix a separate activity into pending work. Identify its boundary and apply the project and external-change policies. When resuming a dirty repository, first re-establish the owner, purpose and activity relationship of existing changes.

Abandoned or uncommitted work is outside committed GbCL history unless an authorized durable checkpoint records it.

In a multi-project repository:

- keep each commit within one project where practical;
- split unrelated project work into separate records and commits;
- exclude unrelated or pre-existing work; and
- stage explicit paths, not the whole repository.

A read-only investigation needs no commit unless it creates a durable project record. If only the ledger changes, commit that ledger-only checkpoint under GbCL.

## Review, privacy and publication

Do not put secrets or unnecessary sensitive identifiers in the ledger or subject. Never include passwords, tokens, private keys, full financial account numbers, passport numbers or similar data in commit subjects.

`reviewed` and `validation` show what was examined and checked. They do not prove human acceptance, submission or publication unless those events are confirmed.

A commit changes local history only. Pushing, publishing, submitting or sending needs separate authorization and evidence.

## Find linked changes

Find a UID:

```bash
git log --all --grep='1735689600'
```

Find commits that updated a project ledger from the Git repository root.

```bash
git log --all -- path/to/project/history-log.json
```

If multiple projects use the same UID, filter the UID search by ledger path.

```bash
git log --all --grep='1735689600' -- path/to/project/history-log.json
```

Find words from the message:

```bash
git log --all --grep='Update evidence checklist'
```

Then use `git show COMMIT` to inspect the authoritative change and matching ledger update.

## History integrity

Apply GbCL prospectively. Do not rewrite old commits only to add UIDs or convert old records. Old changes may remain unlinked unless a separate migration is justified.

After a legitimate rebase or cherry-pick, the same UID may point to a different hash. If several branches contain the UID, use branch context.

## Obsolete Rules by Protocol Version

Apply the subject rule in effect when each checkpoint was created. Use `MESSAGE [CHANGE_UID]` starting with the checkpoint that adopts 1.3. Readers of mixed-version history should recognize the 1.3 format and the earlier formats below. Before upgrading, update any tooling that requires a project ID in the subject.

### GbCL 1.2

Starting with the checkpoint that adopted 1.2, the message came first and the project ID was required.

```text
MESSAGE [PROJECT_ID][CHANGE_UID]
```

### GbCL 1.1

Version 1.1 and the implicit 1.0 baseline put the identifiers first:

```text
[PROJECT_ID][CHANGE_UID] MESSAGE
```

Preserve those commits and ledger records. The project ID, UID and message still link them.

## Variants

GbCL is the Git implementation of the linked-ledger pattern. Another version-control system or database may use the same pattern if it keeps a structured ledger, an authoritative change representation, and a shared stable UID and message.

## Origin and license

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- License: MIT; see `GbCL-LICENSE`
