# Today Document Guidance

This document is the primary, authoritative definition of the daily overview
format. Its parent document is the [`kexxer-work-notes` README](../README.md).

This is guidance version `1.0.0`.

The today document is a very short overview of one working day, kept at the root
of the work-notes repository. It is rewritten each morning by an AI agent from
the active projects' [work notes](work-notes-document-guidance.md),
[plans](plan-document-guidance.md), and
[roadmaps](roadmaps-document-guidance.md), and it guides a short daily stand-up.
It can also serve as the starting point for a new AI session: it says where the
work stands without reading every project.

## Location and Lifecycle

- Keep exactly one `today.md` at the root of the work-notes repository,
  following the
  [work-notes repository guidance](work-notes-repository-guidance.md). It is not
  a project: it has no project folder, roadmap, or plan.
- Keep the archive of past days in `daily-archive/`, one file per day named
  `today-YYYY-MM-DD.md`. The date is the day the file covered, not the day it
  was archived.
- The archives are the only history of these days. Keep each as written and do
  not edit it afterward. Commit them to the work-notes repository, which may be
  private and local.
- Do not log updates to `today.md` in a project's work notes. Log project work
  in that project's work notes, under the date it was done.

## Document Shape

- Give the document the title `# today` and write it as brief lowercase notes.
- Link to this guidance using its authoritative Kexxer URL. Do not embed or
  duplicate the guidance in the document.
- Add `Guidance version: <version>` below the link, recording the version the
  document was last synchronized with.
- Before editing `today.md`, compare its recorded version with this guidance. If
  it is older or missing, read the current guidance and bring the document into
  compliance before updating its recorded version. Do not update the version
  merely because newer guidance exists.
- Add `date: YYYY-MM-DD (weekday)` below the version, recording the day the
  document is for.
- Follow the date with these `##` sections, in this order:
  `what happened yesterday`, `stand-up notes` (optional),
  `suggestions for today`, `postponed`, `done today`, and `active projects`.
- Keep every bullet to one short line. Each section holds 2 to 10 bullets;
  `done today` is empty in the morning, and `stand-up notes` may be empty or
  omitted.
- Start each bullet with the project's codename, such as `glass:`, except in
  `stand-up notes`.
- Number the items in `what happened yesterday` and `suggestions for today`. The
  numbers exist only so a person can refer to an item, such as "suggestion 2";
  they do not mean order or priority. Use bullets in the other sections.
- Do not refer to plan TODO numbers, which change; describe the action instead.

## Sections

- `what happened yesterday` summarizes the work notes' entries for yesterday
  across all active projects, one item per outcome. It feeds the stand-up.
- `stand-up notes` holds free notes the person adds for the stand-up, such as a
  design decision or a question. An agent does not write to it.
- `suggestions for today` lists the next unfinished actions from the plans' TODO
  sections and roadmaps, most important first.
- `postponed` lists suggestions that are blocked or waiting, each with its
  reason.
- `done today` receives a suggestion when it is done, as a plan TODO moves to
  its Done section. Do not keep an item in both sections.
- `active projects` lists every folder in `projects/active/` in folder order as
  `codename - repo: what it does`, one line under 80 characters. Derive the
  description from the project roadmap's overview.

## Morning Refresh

- Copy `today.md` to `daily-archive/today-YYYY-MM-DD.md`, using the date in its
  `date` field. The file covers the previous working day, so after a weekend
  this is the last workday.
- Set the `date` field to today.
- Replace `what happened yesterday` from the work notes' entries for the date
  the archived file covers. Clear `stand-up notes`, which the archive keeps.
- Refresh the suggestions from the plans: drop what is done, keep what is still
  open, and add the next unfinished actions.
- Keep each postponed item that is still blocked. Move one that is unblocked
  back to the suggestions.
- Empty `done today`.
- Update `active projects` from `projects/active/`.

## Starting Structure

```markdown
# today

[Today guidance](https://github.com/kexxer-ui/kexxer-work-notes/blob/main/docs/today-document-guidance.md)

Guidance version: 1.0.0

date: 2026-11-11 (wednesday)

## what happened yesterday

1. glass: created the project folder and roadmap
2. glass: chose the approach and recorded it in the plan

## stand-up notes

- question for the team: which environment should verification use?

## suggestions for today

1. glass: confirm the goal and constraints with the team
2. glass: draft the verification plan

## postponed

- glass: deploy the change; waiting on approval

## done today

## active projects

- glass - example-repository: an example project that shows the formats
```
