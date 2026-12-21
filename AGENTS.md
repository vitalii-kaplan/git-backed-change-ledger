# AI contributor context

## Repository purpose

This repository develops and maintains the Git-backed Change Ledger (GbCL) protocol, methodology, examples, and reusable guidance. Its public GitHub name is [`git-backed-change-ledger`](https://github.com/vitalii-kaplan/git-backed-change-ledger).

This is the source project for GbCL, not merely an example project that uses it. Changes here may refine the protocol itself, its public explanation, or the project history that records its development.

## Project-local status

This file provides context for AI agents working in this repository. It is not part of the GbCL protocol and is not a template to copy into projects that adopt GbCL.

GbCL must remain complete and usable without this file. An adopting project may create its own AI or contributor guidance, but that guidance should describe the adopting project rather than reproduce this repository's `AGENTS.md`.

## Document roles

- Root `GbCL.md` is the working definition of the core protocol, including identifiers, ledger records, commit linkage, workflow, integrity, and scope.
- Root `GbCL-External-Changes.md` is the working conditional extension for handling changes that do not belong to the current activity.
- `starter-kit/` is the stable adoption snapshot. Its contents are the only files intended to be copied together into another repository.
- `README.md` is the public, human-facing introduction for people evaluating or adopting GbCL.
- `history-log.json` is the append-only development ledger for this repository. It records work on GbCL but does not define the protocol by itself.
- `AGENTS.md` supplies repository-specific context, document navigation, and editing guidance for AI contributors.
- `LICENSE` defines the repository's licensing terms.

## Authority and placement

A requirement needed to implement or use GbCL must never exist only in `AGENTS.md`. Put normative requirements in `GbCL.md` or, when they concern external working-tree changes, in `GbCL-External-Changes.md`.

The root protocol documents may contain work in progress. Promote a coherent, validated protocol state to the same-named files in `starter-kit/` deliberately; do not automatically mirror partial edits. Within an adopting repository, the copied starter-kit documents are that project's protocol reference.

Use `README.md` to explain the protocol concisely to a human reader. Do not rely on README wording alone to establish a normative rule. Use `history-log.json` to record what happened in this project, not to replace the protocol documents.

If the documents disagree, first identify whether the disputed statement is normative, explanatory, or historical. Correct the document that owns that type of information and reconcile any affected summaries or examples in the same logical change.

## Editing guidance

- Preserve the distinction between normative rules, public explanation, examples, and project-local contributor guidance.
- Keep terminology, field names, commit examples, and cross-references consistent across the repository.
- When a protocol change alters the public explanation, update `README.md` in the same logical change.
- Keep work-in-progress root protocol edits separate from the last stable starter-kit snapshot until promotion is intentional.
- When promoting a stable version, synchronize both protocol documents into `starter-kit/`, preserve the starter-kit origin and license notices, and validate the complete adoption flow.
- Do not make a protocol change only in `README.md` or `AGENTS.md`.
- Do not silently change ledger schemas, identifiers, compatibility expectations, or the meaning of existing fields.
- Preserve earlier `history-log.json` records. Record later corrections or refinements as new changes.
- Keep examples generic. Do not import private facts, sensitive identifiers, or domain-specific assumptions from projects that use GbCL.
- Treat existing user changes as external work unless they are explicitly included in the current activity.

## Validation

Choose checks appropriate to the files changed. For documentation and ledger changes in this repository:

- parse `history-log.json` with `jq`;
- check that relative Markdown links resolve;
- compare terminology, field names, and examples across affected documents;
- when changing `starter-kit/`, parse its `history-log.json`, check all placeholders and initialization instructions, and compare the promoted protocol content with the intended root version;
- run `git diff --check`;
- inspect the working-tree and staged path scope;
- confirm that normative changes are present in the protocol documents rather than only in `README.md` or `AGENTS.md`; and
- verify the ledger UID and message against the GbCL commit subject.

Record only checks that were actually completed. If a relevant check cannot be performed, preserve that fact as a limitation rather than implying success.
