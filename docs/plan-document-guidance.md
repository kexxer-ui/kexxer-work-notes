# Plan Document Guidance

This document is the primary, authoritative definition of the plan format. Its
parent document is the [`kexxer-work-notes` README](../README.md).

This is guidance version `1.11.0`.

A plan holds the execution details for focused work within a project. A project
may have multiple plans and starts with a
[roadmap](roadmaps-document-guidance.md). Work notes preserve handoffs and
history.

Plans are working documents and change constantly. A plan can split, merge, or
be cancelled after any step, and the order of the plans changes with it. Expect
this: record what was learned, adjust the plans and the roadmap, and carry on.

## Location and Lifecycle

- Keep each plan inside its project folder, following the
  [work-notes repository guidance](work-notes-repository-guidance.md).
- A current project's plan lives at
  `projects/active/YYYY-MM-DD--<codename>--<repo-dir>/`.
- Name the first plan `<codename>--plan--01.md`, even if the project has only
  one plan. Use the project's lowercase, hyphenated codename.
- Give each additional plan the next unused index in the project, such as
  `glass--plan--02.md` and `glass--plan--03.md`. Use at least two digits. The
  index is the order of creation and nothing more: it says nothing about the
  order of the work, which the roadmap's `Plans:` list holds. See
  [plan indexes and stages](#plan-indexes-and-stages).
- Do not create separate repository-based plan folders or plan lifecycle
  directories. Completed plans stay with the project while other work continues.
- Before completing a plan, resolve remaining TODO items explicitly. Preserve
  its Done items and add `Completed: YYYY-MM-DD` below the other header lines.
- The project folder determines overall project status. An individual plan may
  be complete while its project remains active.
- When the project is completed, its plans move with the entire project folder.
  Check links to material outside the folder after the move.

## Plan Indexes and Stages

A project can use successive plans for stages of work. For example, Plan 01
might prepare a database and Plan 02 might deploy a service that uses it. State
that dependency in Plan 02. Plans can also cover parallel work, such as
documentation and testing.

The roadmap describes outcomes in phases. A plan can span several phases, and
several plans can support one phase.

A plan's index identifies it; it does not order it:

- The index is assigned once, as the next unused number, and never changes. It
  is never reused, whether or not the plan has started or was cancelled.
- The order of the work lives in the roadmap's `Plans:` list. Reorder that list
  whenever the work changes; no plan is renamed or renumbered.
- A plan may be created, split, merged, or cancelled at any time. A new plan
  gets the next unused index, so its index can be higher than plans that come
  after it in the roadmap.
- To split a plan, create the new plan with the next unused index. Move the
  unfinished TODOs to it. Cancel each moved TODO in the original, with a pointer
  to the new plan, so its id stays used. The original keeps its index and its
  Done items.
- To merge plans, move the unfinished TODOs into one of them and cancel the
  others' TODOs the same way. Keep the emptied plan, marked completed or
  cancelled, so its index and citations stay valid.
- Rewording a plan's `#` title is allowed. If its scope changes enough that the
  old title would mislead, create a new plan instead.
- TODO ids never change within a plan. A moved TODO gets a fresh id in the new
  plan, as the [TODO ids](#todo-ids) rules describe for a split.

When adopting indexes, keep existing plan numbers where available, and list the
plans in the roadmap in work order. Preserve TODO ids.

## Branch Naming

- Use one feature branch per plan in each repository where you implement it.
- Prefix the plan filename with `feature/` and remove the final `.md`. Keep the
  project codename, double hyphens, and full plan index, including leading
  zeros.
- Before creating the branch, check its name against the plan filename. For
  example, `glass--plan--02.md` maps to `feature/glass--plan--02`.

## Document Shape

- Include the plan index and a short description in the `#` title, for example
  `# Plan 01: Prepare the Database`.
- Link to this guidance using its authoritative Kexxer URL. Do not embed or
  duplicate the guidance in the plan.
- Add `Guidance version: <version>` below the link, recording the version the
  plan was last synchronized with.
- Before editing a plan, compare its recorded version with this guidance. If it
  is older or missing, read the current guidance and bring the plan into
  compliance before updating its recorded version. Do not update the version
  merely because newer guidance exists.
- Add `Codename: <codename>` and `Primary repository: <repo-dir>` below the
  version line, matching the project folder's identity. A plan changes one
  repository, the primary repository, and ends with one deployment of it. Work
  in another repository gets its own plan. List related repositories when they
  are not changing in this plan but change in ways that matter to it, such as
  work that must land before or after.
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
- Cite the project codename, plan index, and TODO id, as in `glass 02 004` for
  item `004` in Plan 02. Include the index even for a single plan so the
  reference stays clear as the project grows. Use the stable TODO id regardless
  of the item's current list position.

## Starting Structure

```markdown
# Plan 01: Prepare the Database

[Plan guidance](https://github.com/kexxer-ui/kexxer-work-notes/blob/main/docs/plan-document-guidance.md)

Guidance version: 1.11.0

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
