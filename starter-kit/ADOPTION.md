# Adopt Git-backed Change Ledger

This file instructs a human or AI assistant how to initialize Git-backed Change Ledger (GbCL) in a Git repository. The instructions are application-neutral and do not require a particular AI product.

## Origin

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- License: MIT; see `GbCL-LICENSE`

Keep the source URL and license with redistributed copies. Record the exact release tag or source commit used during initialization.

## Files in the starter kit

The starter kit contains:

- `ADOPTION.md` — these initialization instructions;
- `GbCL.md` — the core protocol;
- `GbCL-External-Changes.md` — conditional external-change policies;
- `GbCL-LICENSE` — the license for the copied GbCL materials; and
- `history-log.json` — a valid but uninitialized project ledger.

Copy all five files into the root of the Git repository that will adopt GbCL. Do not copy the source repository's `README.md`, `AGENTS.md`, or populated root `history-log.json`. Do not overwrite same-named project files without first reviewing and resolving the conflict.

## Instructions for the initializing AI agent

Perform the following steps in order. Do not treat the copied template as an initialized ledger until every step is complete.

### 1. Read the protocol and template

Read this file, `GbCL.md`, `GbCL-External-Changes.md`, and the complete `history-log.json` before editing project files.

The adopting project may use `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, or another application-specific instruction file. Such files may provide project context, but they are not part of GbCL and cannot replace the protocol documents.

### 2. Inspect the Git state

Identify the Git root and inspect staged, unstaged, untracked, conflicted, and in-progress Git state before making changes.

The five copied starter-kit files are the intended adoption files. Treat every other existing change as external work. If any external change exists, stop and report it unless the user explicitly resolves it or authorizes a safe policy-compliant treatment. Do not stash, reset, restore, clean, delete, overwrite, stage, or commit unrelated work.

GbCL adoption is prospective. Do not rewrite earlier commits or manufacture ledger records for work completed before adoption.

### 3. Replace all placeholders

In `history-log.json`, replace every value beginning with `REPLACE_WITH_`:

- use the project root directory name for `project_id`;
- provide a readable project name in `project`;
- describe what the project ledger records in `purpose`; and
- record the GbCL release tag or source commit in `gbcl.revision`.

If the exact source revision cannot be established, record that limitation explicitly in the first ledger record. Do not invent a revision.

### 4. Select or confirm the external-change policy

Ask the user to select or confirm the project's `gbcl.external_changes_policy` when no choice has already been provided. The safe default is `REPOSITORY_LOCKDOWN`.

Do not silently choose a more permissive policy. Read `GbCL-External-Changes.md` before recommending or applying another policy.

### 5. Remove the template section

Remove the complete top-level `template` object from `history-log.json` after all placeholders and policy choices have been resolved.

Removing this initialization-only object does not rewrite project history because the ledger has not yet received its first committed record. The object must not remain in the initialized ledger.

### 6. Generate the first change UID

Generate one unused POSIX-seconds UID as specified by `GbCL.md`. Store it as a JSON string.

Use the message:

```text
Initialize GbCL
```

### 7. Add the initial ledger record

Append the first record to `records`. It must use the generated UID and the exact message `Initialize GbCL`.

The record must describe:

- the starter files and existing project guidance actually reviewed;
- creation and initialization of the project ledger;
- the selected external-change policy;
- the recorded GbCL source and revision;
- the fact that adoption is prospective;
- validation actually completed; and
- unresolved provenance, compatibility, or working-tree limitations.

Use a truthful actor value appropriate to the human and AI application involved. Do not claim approval, review, validation, or historical coverage that did not occur.

### 8. Validate and commit the starter files together

Before committing:

1. Parse `history-log.json` with a JSON parser such as `jq`.
2. Confirm that the top-level `template` object is absent and no `REPLACE_WITH_` value remains.
3. Check that relative links between the copied Markdown files resolve.
4. Inspect the working-tree diff and run a whitespace-error check.
5. Stage only `ADOPTION.md`, `GbCL.md`, `GbCL-External-Changes.md`, `GbCL-LICENSE`, and `history-log.json` unless the user explicitly included related project guidance in the same logical initialization.
6. Inspect the staged diff and confirm that no unrelated path or hunk is included.
7. Confirm that the ledger UID and message match the planned commit subject.

Create the commit using:

```text
[PROJECT_ID][CHANGE_UID] Initialize GbCL
```

After committing, inspect the actual commit, verify its subject and path list, report the commit hash, and report any external changes that remain. Do not push, publish, or modify a remote unless the user separately authorizes that action.

## After initialization

Retain `ADOPTION.md`, the protocol documents, `GbCL-LICENSE`, and the initialized `history-log.json` in the adopting project. Future work follows `GbCL.md`; load `GbCL-External-Changes.md` when its trigger conditions apply.

Project-specific AI guidance is optional and should describe the adopting project. It must not be copied from the GbCL source repository or treated as part of the protocol.
