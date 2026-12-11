# Plan Document Guidance

This document is the primary, authoritative definition of the plan format. Its
parent document is the [`kexxer-work-notes` README](../README.md).

This is guidance version `1.6.1`.

A plan holds the execution details for focused work within a project. A project
may have multiple plans and starts with a
[roadmap](roadmaps-document-guidance.md). Work notes preserve handoffs and
history.

## Location and Lifecycle

- Keep each plan inside its project folder, following the
  [work-notes repository guidance](work-notes-repository-guidance.md).
- A current project's plan lives at
  `projects/active/YYYY-MM-DD--<codename>--<repo-dir>/`.
- Use `<codename>--plan.md` for the project's only plan or its main plan, even
  when other plans exist. At most one plan per project uses this short form.
- For other plans, use `<codename>--<plan-name>--plan.md`. Choose a short,
  lowercase, hyphenated plan name that distinguishes its scope.
- Use the project's lowercase, hyphenated codename in every plan filename so
  editor tabs identify the project. The folder supplies the date and repository.
- Do not create separate repository-based plan folders or plan lifecycle
  directories. Completed plans stay with the project while other work continues.
- Before completing a plan, resolve remaining TODO items explicitly. Preserve
  its Done items and add `Completed: YYYY-MM-DD` below the other header lines.
- The project folder determines overall project status. An individual plan may
  be complete while its project remains active.
- When the project is completed, its plans move with the entire project folder.
  Check links to material outside the folder after the move.

## Document Shape

- Give each plan a short descriptive `#` title.
- Link to this guidance using its authoritative Kexxer URL. Do not embed or
  duplicate the guidance in the plan.
- Add `Guidance version: <version>` below the link, recording the version the
  plan was last synchronized with.
- Before editing a plan, compare its recorded version with this guidance. If it
  is older or missing, read the current guidance and bring the plan into
  compliance before updating its recorded version. Do not update the version
  merely because newer guidance exists.
- Add `Codename: <codename>` and `Primary repository: <repo-dir>` below the
  version line, matching the project folder's identity. List related
  repositories when relevant to the plan.
- When the project has a roadmap, add a `Roadmap:` link to
  `<codename>--roadmap.md`. The roadmap links back to the plan; keep detailed
  checklists in the plan.
- Use the `## Overview`, `## Facts`, `## TODO`, and `## Done` sections in that
  order after the plan details. Add a `## Cancelled` section after `Done` only
  when an item is cancelled.

## Working Sections

- Use simple bullet lists for `Overview`, `Facts`, and `Done`.
- Use a numbered list for `TODO`, ordered by execution priority with
  prerequisites before dependent work. Renumber when actions change order. The
  list number only gives the order; the [TODO id](#todo-ids) identifies the
  item.
- Prefer list items shorter than 140 characters. Split or simplify longer items.
- Keep plans short and easy to scan. Move durable explanation into repository
  documentation.
- Use `Overview` for the plan's goal and scope.
- Use `Facts` for current, confirmed context, constraints, decisions, and
  blockers that apply to any remaining work, not only the next step.
- Before adding a fact, ask whether omitting it would change how any remaining
  step is understood or carried out. If not, leave it out of `Facts`.
- Keep investigation chronology, exhaustive inventories, and detailed completed
  work in the project's work notes. Link to durable procedures in source
  documentation instead of copying them into `Facts`.
- Review `Facts` as work progresses; remove stale items and avoid repeating
  information already clear from `TODO` or `Done`.
- Use `TODO` only for unfinished actions. Group acceptance criteria with their
  task instead of giving every implementation detail its own number.
- Move completed actions from `TODO` to concise bullets in `Done`; drop their
  list numbers, keep their ids, and do not duplicate them in both sections.
  Preserve detailed history in project work notes when shortening completion
  records.
- Move an action that will not be done from `TODO` to `Cancelled`, as a bullet
  that keeps its id and ends with a short reason.
- Update facts and actions as the work changes instead of preserving outdated
  plan state.
- If a working section is empty, write `- Nothing yet.` for a bulleted section
  or `1. Nothing yet.` for `TODO`. A placeholder has no id.

## TODO Ids

- Give every TODO item a stable id: three digits with leading zeros, in
  parentheses, right after the list number, such as `1. (004) ...`. An id stays
  with its item when the list is reordered and when the item moves to `Done`
  (`- (004) ...`) or `Cancelled`.
- Ids are unique within one plan. Assign them in numeric order starting at
  `001`. A new item gets one more than the highest id the plan has ever used,
  counting `TODO`, `Done`, and `Cancelled`.
- Never renumber or reuse an id, even for a cancelled item. Rewording or
  adjusting an item keeps its id. When an item is split, the original keeps its
  id and each new part gets a fresh one.
- Put the id before any tag, such as `1. (004) [commit] ...`.
- A full reference names the project codename, the plan name, and the id, such
  as `glass verification 004`. Omit the plan name for the project's main plan,
  as in `glass 004`. Refer to an item by its id, never by its list number.

## Starting Structure

```markdown
# Plan Title

[Plan guidance](https://github.com/kexxer-ui/kexxer-work-notes/blob/main/docs/plan-document-guidance.md)

Guidance version: 1.6.1

Codename: Glass

Primary repository: example-repository

Roadmap: [Glass roadmap](glass--roadmap.md)

## Overview

- Briefly state the goal and scope.

## Facts

- Record current context and constraints that apply to the remaining work.

## TODO

1. (003) List the next unfinished action in execution order.

## Done

- (001) Name an action that is finished; it keeps its id.

## Cancelled

- (002) Name an action that will not be done, and why.
```

Omit the `Roadmap` line when the project has no roadmap. Omit `Cancelled` when
nothing is cancelled.
