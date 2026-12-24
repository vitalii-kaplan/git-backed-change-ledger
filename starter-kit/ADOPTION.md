# Adopt Git-backed Change Ledger

Use this file to initialize Git-backed Change Ledger (GbCL) in a Git repository. The instructions work for humans and AI agents.

## Origin

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- License: MIT; see `GbCL-LICENSE`

Keep the source URL and license in redistributed copies. During initialization, record both the protocol version and the exact release tag or source commit.

## Starter-kit files

The kit contains:

- `ADOPTION.md`: these instructions;
- `GbCL.md`: the core protocol;
- `GbCL-External-Changes.md`: external-change policies;
- `GbCL-LICENSE`: the license; and
- `history-log.json`: a valid, uninitialized ledger.

Copy all five files to the repository root. Do not copy the source repository's `README.md`, `AGENTS.md` or populated root ledger. If the project already has a same-named file, stop and resolve the conflict. Do not overwrite it.

## Initialization steps

Follow these steps in order. The ledger is not initialized until all steps are complete.

### 1. Read the files

Read this file, `GbCL.md`, `GbCL-External-Changes.md` and all of `history-log.json`.

Also read project instructions such as `AGENTS.md`, `CLAUDE.md` or `.github/copilot-instructions.md`. They may add project context, but they cannot replace the GbCL protocol.

### 2. Inspect Git state

Find the Git root. Inspect staged, unstaged, untracked, conflicted and in-progress Git state before writing.

The five copied files are the intended adoption work. Treat every other existing change as external. Stop and report it unless the user resolves it or authorizes policy-compliant handling. Do not stash, reset, restore, clean, delete, overwrite, stage or commit unrelated work.

The copied files remain current-activity work in progress until adoption is committed. If initialization resumes later, first re-establish their ownership and scope. Do not treat them as external only because they are uncommitted.

Adopt GbCL prospectively. Do not rewrite old commits or create records for work completed before adoption.

### 3. Set project values and confirm the protocol version

In `history-log.json`, replace every value that starts with `REPLACE_WITH_`:

- set `project_id` to the project root directory name;
- set `project` to a readable project name;
- set `purpose` to what this ledger records; and
- set `gbcl.revision` to the GbCL release tag or source commit.

If the exact revision is unknown, say so in the first record. Do not invent one.

Confirm that `gbcl.protocol_version` matches the version below the title in `GbCL.md`. Stop and resolve the mismatch if it does not. Protocol version, ledger `schema_version`, and source `revision` are separate values.

### 4. Confirm the external-change policy

Use an existing user or project choice. If none exists, ask the user to select or confirm `gbcl.external_changes_policy`.

The safe default is `REPOSITORY_LOCKDOWN`. Do not silently choose a more permissive policy. Read `GbCL-External-Changes.md` before recommending or using one.

### 5. Remove the template section

After resolving every placeholder and policy choice, remove the complete top-level `template` object from `history-log.json`.

This is not a history rewrite because no project record exists yet. The initialized ledger must not contain this object.

### 6. Validate the prepared initialization

Before finalizing the first record:

1. Confirm that the checkpoint contains only the five starter-kit files, unless the user explicitly added related project guidance.
2. Confirm that no `REPLACE_WITH_` value remains, the top-level `template` object is gone, and `gbcl.protocol_version` matches `GbCL.md`.
3. Check that relative links between the Markdown files resolve.
4. Inspect the full working-tree diff and run a whitespace-error check.
5. Run any additional validation required by the project.
6. Obtain any required commit authorization.

GbCL does not authorize the commit. If required authority is missing, leave the files uncommitted and report them as work in progress. Do not generate the final UID or append the completed record.

### 7. Generate the first UID

Follow `GbCL.md`. Generate one unused POSIX-seconds UID and store it as a JSON string.

Use this exact message:

```text
Initialize GbCL
```

### 8. Add the first record

Append the first record to `records`. Use the generated UID and exact message `Initialize GbCL`.

Record:

- the starter files and project guidance actually reviewed;
- ledger creation and initialization;
- the selected external-change policy;
- the GbCL protocol version, source and revision;
- prospective adoption;
- completed validation; and
- unresolved provenance, compatibility or working-tree limits.

Use a truthful `actor`. Do not claim approval, review, validation or historical coverage that did not occur.

### 9. Recheck and commit

Before committing:

1. Parse `history-log.json` with `jq` or another JSON parser.
2. Confirm again that `template` is absent and no `REPLACE_WITH_` value remains.
3. Recheck relative Markdown links.
4. Reinspect the working-tree diff and run a whitespace-error check.
5. Stage only `ADOPTION.md`, `GbCL.md`, `GbCL-External-Changes.md`, `GbCL-LICENSE` and `history-log.json`, unless the user explicitly included related project guidance.
6. Inspect the staged diff and path list. Exclude every unrelated path and hunk.
7. Confirm that the ledger UID and message match the commit subject.

Commit with:

```text
Initialize GbCL [PROJECT_ID][CHANGE_UID]
```

Then inspect the commit. Verify its subject and paths. Report the hash and any remaining external or unresolved changes.

Do not push, publish or change a remote without separate authorization.

## After initialization

Keep `ADOPTION.md`, both protocol files, `GbCL-LICENSE` and the initialized ledger in the project.

Use `GbCL.md` for future work. Load `GbCL-External-Changes.md` when its trigger applies.

Project-specific AI guidance is optional. It should describe the adopting project. Do not copy the source repository's `AGENTS.md` or treat it as part of GbCL.

## Example prompts for AI assistants

These optional prompts illustrate the workflow in this guide and [GbCL.md](GbCL.md). Replace bracketed placeholders with your project details.

### Prepare adoption for review

> The starter-kit files are in the repository root. Read `ADOPTION.md` and prepare GbCL for this project. Use `REPOSITORY_LOCKDOWN` and leave the setup uncommitted for my review.

### Make a change

> Update [file or feature] to [desired outcome]. Follow this project's GbCL guidance, validate the result, and leave the edits as uncommitted work in progress.

### Resume work

> Resume [activity]. Inspect Git state and identify which edits belong to this activity before making changes. Report any edits whose ownership, purpose, or relationship to the activity is unclear and follow the project's external-change policy.

### Authorize a checkpoint

> Commit the reviewed changes for [activity] using GbCL. Include the matching ledger record and report the commit hash and committed paths.
