# Proposal for AI Prompt Examples in the Starter Kit

## Status

Proposed on 2026-12-24 during planning for the Reference Implementation section of the GbCL article.

Included in the GbCL 1.2 starter kit. See [Example prompts for AI assistants](../starter-kit/ADOPTION.md#example-prompts-for-ai-assistants).

## Rationale

The starter kit already explains adoption for humans and AI assistants. A short set of copy-ready examples would show users how to apply those instructions in conversation. In particular, separate examples for making edits and committing them would give users a clear way to authorize each action.

## Proposed placement

Add an optional section titled “Example prompts for AI assistants” to [starter-kit/ADOPTION.md](../starter-kit/ADOPTION.md). Keep the examples application-neutral and refer readers to the adoption guide and protocol for the full workflow. The examples illustrate the workflow introduced in GbCL 1.1 and retained in 1.2. They introduce no protocol or ledger schema requirements.

## Draft prompts

Replace bracketed placeholders with project-specific details.

### Prepare adoption for review

> The starter-kit files are in the repository root. Read `ADOPTION.md` and prepare GbCL for this project. Use `REPOSITORY_LOCKDOWN` and leave the setup as uncommitted work for my review.

### Make a change

> Update [file or feature] to [desired outcome]. Follow this project's GbCL guidance, validate the result, and leave the edits as uncommitted work in progress.

### Resume work

> Resume [activity]. Inspect the Git state and establish which edits belong to this activity before making changes. Report any changes whose ownership, purpose, or relationship to the activity is unclear and follow the project's external-change policy.

### Authorize a checkpoint

> Commit the reviewed changes for [activity] using GbCL. Include the corresponding ledger entry and report the commit hash and committed paths.
