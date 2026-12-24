# Proposal for Message-First GbCL Commit Subjects

## Status

Proposed for GbCL 1.2 on 2026-12-24.

Adopted in GbCL 1.2. See [GbCL.md](../GbCL.md) for the current rule and historical formats.

## Rationale

GitHub's repository file list displays abbreviated commit subjects. Under GbCL 1.1, the project ID and change UID appear first and can take up most of the available space. Placing the message first makes the purpose of the change visible when the subject is shortened.

## Proposed rule for GbCL 1.2

Update the protocol version to **1.2** and use the following subject format for new checkpoints under that version:

```text
MESSAGE [PROJECT_ID][CHANGE_UID]
```

For example:

```text
Update evidence checklist [example-project][1735689600]
```

The ledger's `message` field still contains the exact message text, excluding the separating space and the bracketed suffix. The project ID, change UID, and message retain their roles in linking the record and commit.

## Proposed section in GbCL.md

Add an **Obsolete Rules by Protocol Version** section to [GbCL.md](../GbCL.md). List each superseded rule under the version that used it and explain how it applies when reading historical records.

### GbCL 1.1

When inspecting checkpoints created under GbCL 1.1, recognize the following commit subject format:

```text
[PROJECT_ID][CHANGE_UID] MESSAGE
```

Preserve existing commits and ledger records. Apply the subject rule in effect for each checkpoint, so a repository that adopts 1.2 can retain its earlier 1.1 history.

## Adoption

On approval, update the current commit-subject rule and examples, and synchronize the published starter-kit documents and protocol-version metadata with the 1.2 revision. The ledger schema stays at its existing version because the change affects the commit subject format.
