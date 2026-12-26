# Kexxer Work Notes

[README guidance](https://github.com/kexxer-ui/kexxer-readme/blob/main/docs/readme-document-guidance.md)

Guidance version: 0.4.0

## Overview

`kexxer-work-notes` defines lightweight conventions for organizing projects and
their work notes, plans, and roadmaps, maintained collaboratively by people and
AI agents.

Each project has one folder containing the working documents it needs. Plans
hold execution details, roadmaps show phases and outcomes, and work notes
preserve handoffs and concise history. Durable knowledge belongs in source
repository documentation. Working documents may live in a separate private
work-notes repository.

## Developer Notes

### Work Notes Repository Guidance

- [Work Notes Repository Guidance](docs/work-notes-repository-guidance.md)
  defines project naming, organization, and lifecycle.
- Project folders live in `projects/active/` or `projects/completed/`; move the
  whole folder when a project is completed.
- An optional numeric prefix, such as `2-work-notes`, places the work-notes
  directory near the top of an alphabetically sorted workspace.

### Formatting Check

- Run `npm install` once in a new clone; it installs the husky pre-commit hook.
- The hook runs `prettier --check` on staged Markdown and JSON files and blocks
  the commit when one needs formatting; fix it with
  `npx prettier --write <path>`.
- Work-notes repositories may adopt the same check; see the
  [work-notes repository guidance](docs/work-notes-repository-guidance.md#formatting-check).

### Repository Version File

- A root `.kexxer-work-notes.yaml` records `repository-guidance-version`, the
  guidance version the repository layout was last synchronized with.
- Compare it with the current guidance before reorganizing; update it only after
  the layout actually complies.

### Confluence Equivalents

- Confluence can mirror project folders and documents using translated names and
  links.
- The local file is the master; reconcile Confluence edits before updating the
  mirrored page.
- [Confluence Guidance](docs/confluence-guidance.md) defines mirroring, naming,
  and synchronization rules.

### Work Tracking Equivalents

- A bug or work tracker, such as Jira, is optional. When a project uses one, any
  commit that changes application behavior is associated with a work item.
- [Work Tracking Guidance](docs/work-tracking-guidance.md) defines which commits
  need one, when to settle it, and how estimates are handled.

### Marcia, Marcia, Marcia!

- Every example in this repository's documents uses the codename `tropicana`, no
  I mean, `glass` (`Glass` in titles). It is illustrative, not a real project's
  codename.

### Work Notes Document Guidance

- [Work Notes Document Guidance](docs/work-notes-document-guidance.md) is the
  primary, authoritative definition of the work-note format.
- A project's optional `<codename>--work-notes.md` covers that project, with
  exactly one primary repository and context about other affected repositories.
- Keep work notes inside the project folder; each links to the guidance instead
  of embedding a copy, and records the version it was synchronized with.

### Plan Document Guidance

- [Plan Document Guidance](docs/plan-document-guidance.md) is the primary,
  authoritative definition of the plan format; each plan links to it instead of
  embedding a copy.
- Plans use concise Overview, Facts, TODO, and Done sections, plus Cancelled
  when needed; TODO is numbered in execution order, while the other sections use
  bullets. Each TODO item has a stable three-digit id that follows it to Done or
  Cancelled.
- Start with `<codename>--plan--01.md` even for one plan. Use `--plan--02.md`
  and higher indexes, in creation order, for later stages or parallel work; the
  roadmap holds the work order. Cite a TODO as `glass 02 004` for Plan 02,
  item 004. See [Branch Naming](docs/plan-document-guidance.md#branch-naming)
  for the matching feature branch.

### Roadmaps Document Guidance

- [Roadmaps Document Guidance](docs/roadmaps-document-guidance.md) defines
  project roadmaps with phases and outcomes.
- Start each project with one `<codename>--roadmap.md` inside the project
  folder; it may be minimal, with only details and an overview, at first.
- Each roadmap links to the authoritative guidance instead of embedding a copy.

### Today Document Guidance

- [Today Document Guidance](docs/today-document-guidance.md) is the primary,
  authoritative definition of the daily overview; `today.md` links to it instead
  of embedding a copy.
- One `today.md` at the work-notes repository root is rewritten each morning
  from the active projects; past days are kept in `daily-archive/`.

### Agent Instructions Guidance

- [Agent Instructions Guidance](docs/agent-instructions-guidance.md) is the
  primary, authoritative definition of a short, tool-neutral orientation for AI
  sessions at a work-notes repository root.
- It names what to read first and the workspace-specific facts, and links to the
  guidance instead of restating it.
- Choose the instruction mechanism your tool supports; see the guidance's
  [tool-specific options](docs/agent-instructions-guidance.md#tool-options).
