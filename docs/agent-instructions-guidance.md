# Agent Instructions Guidance

This document is the primary, authoritative definition of the agent instructions
file for a work-notes repository. Its parent document is the
[`kexxer-work-notes` README](../README.md).

This is guidance version `1.0.0`.

An agent instructions file is a short document at the root of a work-notes
repository that orients an AI session at its start. It points to where the
current work stands and to the guidance that defines the repository, and it
holds only the facts and rules that belong to that one workspace. It does not
repeat the guidance.

## Location and Lifecycle

- Keep one file at the root of the work-notes repository, named `CLAUDE.md` for
  Claude Code. A tool that reads another name, such as `AGENTS.md`, may use the
  same content under that name.
- The file is not a project document: it has no project folder, roadmap, or
  plan.
- Start AI sessions in the work-notes repository so the file is read at the
  start of the session. A session started elsewhere may not read it.
- A change takes effect in the next session, not the current one.
- Keep it short. It is read into every session, so each line costs context.
  Prefer a link to the guidance over restating a rule.
- Do not put secrets, credentials, or personal data in it.

## Document Shape

- Give the file a descriptive title using a single `#` heading.
- Link to this guidance using its authoritative Kexxer URL. Do not embed or
  duplicate the guidance in the file.
- Add `Guidance version: <version>` below the link, recording the version the
  file was last synchronized with.
- Before editing the file, compare its recorded version with this guidance. If
  it is older or missing, read the current guidance and bring the file into
  compliance before updating its recorded version. Do not update the version
  merely because newer guidance exists.
- Follow the version with these `##` sections, in this order: `Start Here`,
  `Where Things Live`, and optionally `Rules`.
- `Start Here` tells the agent what to read first. When the repository keeps a
  [today document](today-document-guidance.md), name it, and say what it holds.
- `Where Things Live` lists only facts that differ between workspaces: the full
  workspace directory, where the source repositories are, where the guidance
  documents are, and whether documents are mirrored in Confluence. Link to the
  [work-notes repository guidance](work-notes-repository-guidance.md) for the
  layout, project folder names, lifecycle, and document formats, and to the
  [Confluence guidance](confluence-guidance.md) for mirroring, rather than
  restating them.
- Confluence is optional. Tell the agent that the owner may mirror some
  documents there, and that a document with a `Confluence:` link in its header
  has a page while one without it does not.
- `Rules` holds standing rules that apply to every session in this repository
  and that no guidance document already states. Keep each to one short bullet.
  Omit the section when there are none; do not copy rules from the guidance.
- Keep personal preferences that apply to all of a person's work in their own
  user-level instructions, not in a repository file.

## Starting Structure

```markdown
# Work Notes

[Agent instructions guidance](https://github.com/kexxer-ui/kexxer-work-notes/blob/main/docs/agent-instructions-guidance.md)

Guidance version: 1.0.0

## Start Here

- Read `today.md` first: it has the date, what happened yesterday, suggestions,
  postponed items, and the active projects.

## Where Things Live

- The workspace directory is `<full-workspace-directory>`. The source
  repositories sit beside this repository in it.
- The layout, project folder names, and document formats are defined by the
  [work-notes repository guidance](../kexxer-work-notes/docs/work-notes-repository-guidance.md).
- Each document links its own guidance and records the version it follows.
- The owner may mirror some documents in Confluence. A document whose header has
  a `Confluence:` link has a page; one without it does not. The local file is
  the master. See the
  [Confluence guidance](../kexxer-work-notes/docs/confluence-guidance.md).

## Rules

- Do not edit anything under `projects/completed/`.
```
