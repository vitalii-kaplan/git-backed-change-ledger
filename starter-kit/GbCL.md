# Git-backed Change Ledger (GbCL)

## Purpose

Git-backed Change Ledger (GbCL) is a change-management method that connects a human- and AI-readable project ledger with the exact file changes stored in Git.

The ledger explains the purpose, context, scope, review, validation, findings and limitations of a completed change. The associated Git commit is the authoritative representation of the files changed by that activity. A shared change UID and message connect the two without storing a commit hash in the ledger.

GbCL is intended for projects where a conventional Git history alone is too terse, while a narrative activity log alone cannot show the exact underlying file changes.

## Core model

Each completed logical change has two linked representations:

1. A structured record in `history-log.json` describing the work for people and automated agents.
2. A Git commit containing the files changed by that work, including the updated ledger.

The record and commit share:

- a stable project ID;
- a change UID; and
- the same short message.

The change UID, rather than the Git commit hash, is the durable join key. Commit hashes are not stored in the same ledger record because the hash does not exist until the commit is created, adding it would change the commit, and hashes may change after a rebase or cherry-pick.

## Identifiers and message format

### Project ID

Use the project root directory name as the project ID. This makes commits from different projects distinguishable in a shared repository.

Historical records and commits retain the project ID used when they were created. Renaming a project directory does not justify rewriting existing history.

### Change UID

Generate the change UID from the current POSIX time in whole seconds and store it as a JSON string:

```json
"change_uid": "1735689600"
```

Generate one UID for each completed logical change and never reuse it. If another change has already received the same value, wait for the next second and generate a new UID.

### Message

Use a short imperative message that describes the outcome of the change. The message must be identical, including capitalization and punctuation, in the ledger record and commit subject.

Keep the message concise enough for a readable one-line Git history. Put detailed reasoning in the ledger rather than expanding the commit subject.

### Commit subject

Use this exact structure:

```text
[PROJECT_ID][CHANGE_UID] MESSAGE
```

Example:

```text
[example-project][1735689600] Update evidence checklist
```

## Ledger record

GbCL extends an append-only `history-log.json`; it does not replace the project's existing descriptive fields. A typical record is:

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

Projects may retain additional fields or omit inapplicable optional fields. The following rules apply:

- `id` remains a readable semantic identifier if the project already uses one.
- `change_uid` is the exact POSIX-seconds UID used in the commit subject.
- `message` is the exact short message used in the commit subject.
- `activity` explains the overall purpose and outcome.
- `reviewed` lists only material actually reviewed; it must not imply human approval unless that approval occurred.
- `changes` describes the material changes rather than merely listing filenames.
- `key_findings` separates durable findings from actions taken.
- `validation` records checks actually completed, not intended checks.
- `limitations` preserves unresolved issues, assumptions and scope boundaries.

The top level of the ledger should declare the stable project ID and its schema version where practical:

```json
{
  "schema_version": "1.1",
  "project_id": "example-project",
  "records": []
}
```

## Change workflow

For each completed logical change:

1. Read the project guidance and existing ledger before editing.
2. Inspect `git status` and identify pre-existing or unrelated changes.
3. Generate one unused POSIX-seconds change UID.
4. Select the short message that will be shared by the record and commit.
5. Make the scoped file changes.
6. Perform validation appropriate to the affected files.
7. Append one ledger record containing the UID, message, detailed changes and validation results.
8. Validate the ledger syntax and inspect the working-tree diff.
9. Stage only the related paths, including `history-log.json`; do not use broad staging when unrelated changes may exist.
10. Inspect the staged diff and confirm that it represents one logical change in one project.
11. Create the commit using the GbCL subject format.
12. Verify the resulting commit and report its hash as the current Git location of the change.

The ledger update and all files it describes belong in the same commit. Editable sources and their regenerated outputs should also be committed together when they form one completed change.

## External changes

Inspect Git status before editing and again immediately before staging or committing. If either checkpoint finds changes that do not belong to the current activity, load and follow [`GbCL-External-Changes.md`](GbCL-External-Changes.md) before proceeding.

Each project may configure one uppercase external-change policy in its ledger:

```json
"gbcl": {
  "external_changes_policy": "TARGET_LOCKDOWN"
}
```

The available project policies are `REPOSITORY_LOCKDOWN`, `PROJECT_LOCKDOWN`, `TARGET_LOCKDOWN`, `HUNK_ISOLATION` and `PROJECT_CAPTURE`. `REPOSITORY_CAPTURE` requires separate repository-wide authorization and cannot be enabled by one project's configuration.

If the project policy is absent, invalid or unreadable, use `REPOSITORY_LOCKDOWN`. The external-change playbook defines the behaviour of every level, universal stop conditions, capture provenance and reporting severity.

## Scope and atomicity

A GbCL commit should represent one stable, reviewable checkpoint, not every intermediate edit. Several drafting iterations may be combined when they lead to one completed outcome. A later correction receives a new UID, ledger record and commit.

In a repository containing several projects:

- keep a commit within one project whenever practical;
- split unrelated project changes into separate records and commits;
- exclude unrelated or pre-existing user changes; and
- stage explicit paths rather than the entire repository.

A read-only investigation does not require a commit unless it produces a durable project record. If a material finding is appended to the ledger without changing another file, the ledger-only change is itself committed under GbCL.

## Review, privacy and publication

The ledger may contain more detail than the commit subject, but it must still avoid unnecessary secrets and sensitive identifiers. Commit subjects are repository-wide metadata and should never include passwords, access tokens, full financial account numbers, passport numbers or similarly sensitive details.

`reviewed` and `validation` provide evidence of what was examined and checked. They do not claim human acceptance, external submission or publication unless those events are explicitly confirmed.

A GbCL commit is local repository history. Pushing, publishing, submitting documents or sending correspondence are separate actions and require their own authorization and evidence.

## Finding linked changes

Find a change by UID:

```bash
git log --all --grep='1735689600'
```

Find changes for a project:

```bash
git log --all --grep='\[example-project\]'
```

Find a change by words from its shared message:

```bash
git log --all --grep='Update evidence checklist'
```

After locating the commit, use `git show COMMIT` to inspect the authoritative file-level change and the matching ledger update.

## History integrity

Apply GbCL prospectively. Do not rewrite earlier commits merely to add UIDs or convert old ledger records. Older changes may remain unlinked unless a separate, clearly described migration is justified.

The same UID may point to a different commit hash after a legitimate rebase or cherry-pick because the UID and message remain part of the commit subject. If several branches contain the same UID, branch context determines which commit is relevant.

## Variants

GbCL names the Git-backed implementation of the broader linked-ledger pattern. The same model can be adapted to another version-control system or to a database-backed change store by retaining the essential properties: a structured explanatory ledger, an authoritative representation of the underlying change, and a shared stable UID and message linking them.

## Origin and license

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- License: MIT; see `GbCL-LICENSE`
