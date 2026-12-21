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

The corresponding commit uses the same values:

```text
[example-project][1735689600] Update evidence checklist
```

The ledger records the activity, reviewed material, changes, findings, validation, and limitations. The commit contains the ledger update together with the files described by that record.

## Core principles

- **One logical change, one record, one commit.** Related source and generated files belong together.
- **Stable linkage.** The project ID, change UID, and message connect the ledger record and commit.
- **Append-only history.** Later corrections receive new records; earlier records are preserved.
- **Evidence-based reporting.** Record only reviews and validation that actually occurred.
- **Explicit boundaries.** Separate confirmed findings, assumptions, limitations, and external actions.
- **Careful staging.** Inspect existing changes and stage only the paths belonging to the activity.
- **Privacy by design.** Do not place secrets or unnecessary sensitive identifiers in the ledger or commit subject.

## Basic workflow

1. Read the project guidance and existing `history-log.json`.
2. Inspect Git status and identify unrelated or pre-existing changes.
3. Generate an unused POSIX-seconds change UID and choose the shared message.
4. Make one scoped logical change and perform appropriate validation.
5. Append its detailed record to `history-log.json`.
6. Validate the ledger and inspect the working-tree and staged diffs.
7. Commit the related files with `[PROJECT_ID][CHANGE_UID] MESSAGE`.
8. Verify the resulting commit and report its hash.

See [GbCL.md](GbCL.md) for the complete method. If unrelated changes are present, follow [GbCL-External-Changes.md](GbCL-External-Changes.md) before editing or committing.

## Adopting GbCL in a project

1. Add `GbCL.md` and, when external-change policies are needed, `GbCL-External-Changes.md` to the project or reference a controlled copy.
2. Create a project-root `history-log.json` with a stable `project_id`, schema version, project purpose, policy configuration, and `records` array.
3. Add project-specific guidance describing when future contributors should read the ledger and which project sources remain authoritative. Create that guidance for the adopting project; do not copy this repository's `AGENTS.md` as part of GbCL.
4. Apply GbCL prospectively. Do not rewrite old commits merely to retrofit UIDs.
5. Validate each ledger update with a JSON parser and review the exact staged scope before committing.

Projects can retain their own descriptive ledger fields. GbCL defines the linkage and maintenance rules rather than forcing every project into an identical domain schema.

## Repository contents

- [GbCL.md](GbCL.md) — normative method, record structure, commit format, workflow, and integrity rules.
- [GbCL-External-Changes.md](GbCL-External-Changes.md) — conditional policies for safely handling changes outside the current activity.
- [history-log.json](history-log.json) — append-only GbCL history for the development of this methodology.
- [AGENTS.md](AGENTS.md) — project-local context for AI contributors maintaining this repository; it is not part of the GbCL protocol or an adoption template.
- [LICENSE](LICENSE) — repository license.

## Project status

GbCL is being developed as a practical protocol and reusable template. The methodology is usable now, but its schema and supporting guidance may evolve through new append-only changes. Projects adopting it should record the version and local policy they rely on.

## License

This project is available under the terms in [LICENSE](LICENSE).
