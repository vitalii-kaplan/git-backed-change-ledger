# Proposal: Work-in-Progress Sessions and GbCL Commit Checkpoints

## Status

This document records the proposal that led to the work-in-progress and commit-checkpoint rules adopted in the accompanying GbCL protocol revision. It provides design context but is not itself normative; the requirements are defined by `GbCL.md` and `GbCL-External-Changes.md`.

The proposal was developed while GbCL was being used in the `2026-12-GbCL-protocol` research project and was subsequently brought to this source repository for implementation.

## Problem

The current GbCL workflow generates a change UID and selects the commit message before file editing begins. It then appends the ledger record and creates the corresponding commit as part of the same completed logical change.

In an interactive work session, however, a user may want to review several provisional edits before authorizing a commit. During that period:

- tracked files may contain deliberate work-in-progress changes;
- the outcome and appropriate validation may not yet be known;
- the final commit scope and message may still change; and
- the user or project policy may not yet authorize a commit.

Appending a completed ledger record before the outcome and validation are known can make the record premature or inaccurate. Automatically committing every edit can also exceed the authority granted for the session.

## Proposed principle

GbCL should distinguish an active work-in-progress state from a completed GbCL checkpoint.

> Identified file changes may remain uncommitted while one logical activity is in progress. GbCL establishes the durable ledger--Git association when that activity is finalized as an authorized commit.

The dirty working tree is therefore not automatically a protocol violation. It is a temporary, non-checkpoint state. The durable GbCL representation continues to consist of one completed ledger record and its corresponding Git commit.

## Proposed core rules

1. A participant may make and review provisional edits within one identified logical activity before creating its ledger record.
2. Work-in-progress changes are not yet a completed GbCL checkpoint and need not be represented by a completed record in `history-log.json`.
3. GbCL does not itself grant authority to create a commit. Commit authority comes from the user, repository policy, automation policy, or another applicable source of authorization.
4. When authorization is required but has not been given, the participant must leave the edits uncommitted and report their work-in-progress status.
5. The final change UID and shared message should be selected during checkpoint preparation, after the intended scope and outcome are sufficiently stable.
6. Validation appropriate to the completed change should be performed before the final ledger record is written.
7. The completed ledger record and all tracked files it describes must still be committed together.
8. A separate logical activity must not be silently mixed into pending work. Its boundary must be identified and handled under the applicable project and external-change policy.
9. A participant resuming a dirty repository must not assume that unexplained changes belong to the activity. Ownership, scope, and status must first be re-established.
10. Abandoned or uncommitted work is outside the committed GbCL history unless a separately authorized durable record or checkpoint is created for it.

## Proposed checkpoint workflow

For a file-changing logical activity:

1. Read the project guidance and existing ledger.
2. Inspect Git state and identify external, pre-existing, and in-progress changes.
3. Define the intended logical activity and its initial target scope.
4. Make and review provisional edits within that activity.
5. Perform validation appropriate to the intended completed outcome.
6. Obtain any commit authorization required by the user or project policy.
7. Generate one unused POSIX-seconds change UID and select the final shared message.
8. Append one truthful ledger record describing the completed activity, reviewed material, material changes, findings, validation actually performed, and limitations.
9. Parse and inspect the ledger and complete working-tree diff.
10. Recheck repository state for concurrent or external changes.
11. Stage only the related paths, including `history-log.json`.
12. Inspect the staged diff and path list.
13. Create the commit using `[PROJECT_ID][CHANGE_UID] MESSAGE`.
14. Verify the resulting commit and report its hash, subject, actual path list, validation, limitations, and remaining changes.

If authorization is withheld at Step 6, the workflow pauses with an explicitly reported work-in-progress state. It does not proceed to ledger finalization or commit creation.

## Relationship to external-change policies

`GbCL-External-Changes.md` should distinguish three states:

- **Current activity work in progress:** deliberate, identified changes belonging to the active logical activity. These are not external changes.
- **External changes:** work known to pre-date the activity or to have been produced independently of it.
- **Unresolved changes:** changes whose ownership, purpose, or relationship to the activity has not been established. These must not be treated as current activity changes without evidence.

The two status checkpoints should remain: before beginning or resuming an activity, and immediately before staging or committing. When a session resumes with a dirty working tree, the first checkpoint must re-establish which changes, if any, are authorized work in progress.

Under `REPOSITORY_LOCKDOWN`, identified changes from the same active activity do not prevent that activity from continuing. The policy should prevent starting or mixing another activity when unresolved or external changes exist anywhere in the repository.

The existing universal stop conditions remain applicable. In particular, conflicts, in-progress Git operations, suspected secrets, concurrent modifications, and ambiguous ledger ownership cannot be reclassified as ordinary work in progress merely to continue.

## Proposed document changes

### `GbCL.md`

- Add the distinction between work in progress and a committed GbCL checkpoint.
- State that the protocol records stable, authorized checkpoints rather than every intermediate edit.
- Move UID generation and final message selection to checkpoint preparation.
- Add the authorization rule: GbCL does not independently authorize a commit.
- Replace the existing workflow with the proposed checkpoint workflow.
- Clarify that a dirty tree containing only identified current-activity work can be a valid temporary state.
- Preserve the requirement that the final ledger record and described files are committed together.
- Preserve the one-record--one-commit model for each completed logical change.

### `GbCL-External-Changes.md`

- Refine the definitions of current activity changes, external changes, and unresolved changes.
- Change the first checkpoint from only "before making any file change" to "before beginning or resuming an activity."
- Explain how an active work-in-progress state is re-established across sessions.
- Clarify the effect of each lockdown policy when identified work in progress already exists.
- Preserve the rule that unexplained or newly appearing changes cannot be silently claimed.

### Other portable and explanatory files

- Review `README.md` after the normative wording is settled and update its public explanation if needed.
- Review `starter-kit/ADOPTION.md` for initialization-specific authorization wording without weakening its clean-state and atomic initialization requirements.
- Promote the finalized root protocol documents to `starter-kit/` only after the root changes have been reviewed and validated as one coherent protocol revision.
- Do not place a required GbCL rule only in a project-specific `AGENTS.md`.

## Expected benefits

- Respects user and repository authority over commit creation.
- Allows iterative review before a stable checkpoint is recorded.
- Makes ledger descriptions and validation fields reflect the completed outcome rather than an early prediction.
- Avoids reserving stale UIDs and messages for work that changes direction or is abandoned.
- Retains the atomic association between the explanatory record and authoritative Git change.
- Better distinguishes temporary workspace state from durable project history.

## Risks and required safeguards

- Long-lived uncommitted work has weaker durability and may lose semantic context across sessions.
- Another participant may be unable to distinguish intended work from unrelated edits without re-establishing ownership and scope.
- A dirty tree may block unrelated activities under strict external-change policies.
- Abandoned work may remain outside GbCL history.
- Delaying UID generation removes an early task identifier that could otherwise be used by external tooling.

These risks should be addressed through explicit status reporting, scope re-establishment when work resumes, prohibition on silently mixing activities, and optional intermediate checkpoints when durable preservation is needed.

## Original implementation sequence

1. Finish and review the pending Section 3 manuscript changes in `2026-12-GbCL-protocol`.
2. Return to this GbCL source repository and review this proposal.
3. Update the root normative GbCL documents as a separate logical protocol change.
4. Reconcile any affected public explanation and adoption guidance.
5. Validate and deliberately promote the coherent protocol revision to `starter-kit/`.
6. Commit the protocol revision under this repository's GbCL process when explicitly authorized.
7. Copy the revised portable GbCL documents into `2026-12-GbCL-protocol`.
8. Record and commit that downstream protocol update as its own GbCL change when explicitly authorized.

This ordering keeps the manuscript correction, upstream protocol revision, starter-kit promotion, and downstream synchronization as distinguishable activities.

## Future design questions

- Should projects be able to require explicit commit authorization through a machine-readable setting, or is ordinary project guidance sufficient?
- Should an optional work-in-progress identifier exist before the final GbCL UID is generated?
- How should a project durably describe paused work without representing it as a completed ledger record?
- When should a long-running activity be divided into intermediate committed checkpoints?
- Which conformance checks should apply to session boundaries versus committed checkpoints?
