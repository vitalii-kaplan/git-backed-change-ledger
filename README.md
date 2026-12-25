# Git-backed Change Ledger (GbCL)

Git-backed Change Ledger (GbCL) is a lightweight change-management method that connects a structured project history with the exact files stored in Git.

Git shows precisely what changed. A GbCL ledger explains why the change was made, what was reviewed, how it was validated, what was learned, and what remains unresolved. A shared change UID and message connect the ledger record to its Git commit.

## Why use GbCL?

Conventional commit messages are usually too short to preserve the context needed by future maintainers or AI agents. Narrative activity logs can hold that context, but they do not prove which files changed.

GbCL combines both:

- `history-log.json` is the human- and machine-readable explanation of the work.
- The Git commit is the authoritative file-level change.
- A stable change UID and identical short message link the two.

This creates a durable project memory without putting mutable commit hashes inside the ledger.

## How it works

Each completed logical change receives one POSIX-seconds UID. The ledger record stores that UID and a concise imperative message:

```json
{
  "change_uid": "1735689600",
  "message": "Update evidence checklist"
}
```

The corresponding commit uses the same message and UID.

```text
Update evidence checklist [1735689600]
```

GbCL 1.3 keeps the project ID in the ledger metadata and uses the same subject format in single-project and multi-project repositories. Earlier checkpoints keep their original subjects.

The ledger records the activity, reviewed material, changes, findings, validation, and limitations. The commit contains the ledger update together with the files described by that record. Provisional edits may remain uncommitted while an identified logical activity is being developed and reviewed. The durable GbCL checkpoint is created only when the activity is stable and an applicable user or project policy authorizes the commit.

GbCL uses a `MAJOR.MINOR` protocol version. This is separate from the ledger schema version and the exact source tag or commit used by an adopting project.

## Core principles

- **One logical change, one record, one commit.** Related source and generated files belong together.
- **Work before checkpoints.** Intermediate edits may remain identified work in progress until a stable checkpoint is ready.
- **Commit authority remains external.** GbCL structures an authorized commit but does not independently authorize one.
- **Stable linkage.** The change UID and exact message connect the ledger record and commit.
- **Append-only history.** Later corrections receive new records; earlier records are preserved.
- **Evidence-based reporting.** Record only reviews and validation that actually occurred.
- **Explicit boundaries.** Separate confirmed findings, assumptions, limitations, and external actions.
- **Careful staging.** Inspect existing changes and stage only the paths belonging to the activity.
- **Privacy by design.** Do not place secrets or unnecessary sensitive identifiers in the ledger or commit subject.

## Basic workflow

1. Read the project guidance and existing `history-log.json`.
2. Inspect Git status, identify existing changes, and define the activity's scope.
3. Make and review the scoped edits, then perform appropriate validation.
4. Obtain any commit authorization required by the user or project policy.
5. Generate an unused POSIX-seconds change UID and choose the final shared message.
6. Append the detailed completed record to `history-log.json`.
7. Validate the ledger and inspect the working-tree and staged diffs.
8. Commit the related files with `MESSAGE [CHANGE_UID]`.
9. Verify the resulting commit and report its hash.

If commit authorization is not available, leave the edits uncommitted and report them as work in progress without finalizing a ledger record. See [GbCL.md](GbCL.md) for the complete method. If external or unresolved changes are present, follow [GbCL-External-Changes.md](GbCL-External-Changes.md) before editing or committing.

## Adopting GbCL in a project

Copy the contents of [`starter-kit/`](starter-kit/) into the root of the Git repository that will adopt GbCL. Then ask an AI assistant:

> Initialize GbCL for this repository. Read and follow `ADOPTION.md`. Inspect the existing Git state before changing files, do not include unrelated work, initialize `history-log.json`, and create the first GbCL commit.

[`starter-kit/ADOPTION.md`](starter-kit/ADOPTION.md) contains application-neutral instructions for both the user and the initializing AI agent. The copied `history-log.json` is valid JSON with an initialization-only `template` section; initialization replaces its placeholders, confirms the protocol version, removes that section, and adds the first project record.

Apply GbCL prospectively. Do not rewrite old commits merely to retrofit UIDs. Project-specific AI guidance may be created for the adopting project, but this source repository's `AGENTS.md` is not part of GbCL and must not be copied as an adoption requirement.

Projects can retain their own descriptive ledger fields. GbCL defines the linkage and maintenance rules rather than forcing every project into an identical domain schema.

## Repository contents

- [GbCL.md](GbCL.md) — working core protocol maintained by this source project.
- [GbCL-External-Changes.md](GbCL-External-Changes.md) — working conditional external-change policies maintained by this source project.
- [`starter-kit/`](starter-kit/) — stable, portable files to copy into an adopting repository; development changes in the root protocol files are promoted here deliberately.
- [history-log.json](history-log.json) — append-only GbCL history for the development of this methodology.
- [AGENTS.md](AGENTS.md) — project-local context for AI contributors maintaining this repository; it is not part of the GbCL protocol or an adoption template.
- [LICENSE](LICENSE) — repository license.

## Project status

The working protocol and stable starter kit both use **1.3**. Adopting projects should record the protocol version, exact source revision, and local policy they use.

## Release notes

Dates reflect when each protocol version was recorded in this repository.

- **1.3 — 25 December 2026.** Simplified commit subjects to the message and change UID. The project ID stays in the ledger, and earlier subjects keep their original format.
- **1.2 — 24 December 2026.** Put the message first in new commit subjects and documented how to read older identifier-first subjects. Added four starter-kit prompts for preparing adoption, editing, resuming work, and authorizing a checkpoint.
- **1.1 — 23 December 2026.** Distinguished uncommitted work in progress from authorized checkpoints, clarified how to resume work in a dirty repository, and introduced explicit protocol versioning.
- **1.0 — 21 December 2026 (implicit baseline).** Established the ledger-to-commit link, external-change policies, and a portable starter kit for new projects.

## License

This project is available under the terms in [LICENSE](LICENSE).
