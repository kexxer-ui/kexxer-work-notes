# Today Document Guidance

This document is the primary, authoritative definition of the daily overview
format. Its parent document is the [`kexxer-work-notes` README](../README.md).

This is guidance version `1.6.0`.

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
- Add `Kexxer Work Notes version: <version>` below the guidance version,
  recording the `version` in the `kexxer-work-notes` repository's `package.json`
  that the work-notes repository was last reviewed against. When the current
  version differs, review every guidance document whose version changed, list
  the documents that record an older `Guidance version` (today, roadmap, plan,
  work notes, and agent instructions in each repository), bring them into
  compliance or ask when a change needs a decision, and only then update the
  recorded version. Any change to the guidance must bump that version.
- Add `date: YYYY-MM-DD (weekday)` below the Kexxer Work Notes version,
  recording the day the document is for.
- Follow the date with these `##` sections, in this order: `starting prompt`,
  `what happened yesterday`, `stand-up topics` (optional), `stand-up notes`
  (optional), `today relevant facts` (optional), `done today`,
  `suggestions for today`, `blocked`, `stand-up topics for tomorrow` (optional),
  and `active projects`.
- Keep every bullet to one short line. Each list section holds 2 to 10 bullets;
  `done today` is empty in the morning, and the optional sections may be empty
  or omitted.
- Start each bullet with the project's codename, such as `glass:`, or with
  `no project:` for a task that belongs to no project, such as reviewing the
  sprint. The exceptions are `stand-up notes` and `today relevant facts`.
- Number the items in `what happened yesterday` and `suggestions for today`. The
  numbers exist only so a person can refer to an item; they do not mean order or
  priority. Use bullets in the other sections.
- Give each of those items an id in parentheses after its number, such as
  `1. (001) glass: ...`. Ids are three digits with leading zeros, unique within
  the document, and assigned in order as items are first written. An id stays
  with its item when the list is reordered and when the item moves to
  `done today` (`- (001) glass: ...`), so a person can say "001" without
  confirming which item the shifting number means. A new item gets one more than
  the highest id used so far today. Never reuse an id within the document.
- Describe the action or cite the codename, plan index, and stable TODO id, such
  as `(glass 02 004)`. The daily item keeps its own id.

## Sections

- `starting prompt` holds one copyable prompt for starting a new day's
  discussion, in a code block on a single line, written with proper
  capitalization. Use tool-neutral wording such as "the applicable agent
  instructions" rather than a tool-specific filename. Customize the workspace
  directory and time zone. The prompt tells the agent to load current guidance
  and active project records, read any coding style guides listed in the
  workspace agent instructions, follow the conversation style in the agent
  instructions, refresh an older daily overview, preserve same-day entries, read
  source repository instructions before project work, check whether the Kexxer
  Work Notes version changed and review the documents that are behind, and
  finish with a brief recap, blockers, and the next useful decision or action to
  discuss.
- `what happened yesterday` summarizes the work notes' entries for yesterday
  across all active projects, one item per outcome. It feeds the stand-up.
- `stand-up topics` lists what to raise at today's stand-up, such as a question
  for the team. It is filled each morning from `stand-up topics for tomorrow`.
  An agent does not write to it.
- `stand-up notes` holds free notes the person adds for the stand-up, such as a
  design decision or a question. An agent does not write to it.
- `today relevant facts` holds only facts that change how today's work is done,
  such as "production deployments are blocked". Keep a fact while it is true,
  drop it when it is not, and keep durable facts in the plans. An agent may
  write to it.
- `done today` receives a suggestion when it is done, as a plan TODO moves to
  its Done section. Do not keep an item in both sections.
- `suggestions for today` lists the next unfinished actions from the plans' TODO
  sections and roadmaps, most important first.
- `blocked` lists suggestions that cannot proceed because they are blocked or
  waiting, each with its reason.
- `stand-up topics for tomorrow` collects topics the person wants to raise at
  the next stand-up as they come up during the day. An agent does not write to
  it.
- `active projects` lists every folder in `projects/active/` in folder order as
  `codename - repo: what it does`, one line under 80 characters. Derive the
  description from the project roadmap's overview.

## Morning Refresh

- Use the workspace's local date and time zone. If `today.md` already covers
  today, preserve today's entries and reconcile only outdated information;
  perform the following rollover only when it covers an earlier day.
- Copy `today.md` to `daily-archive/today-YYYY-MM-DD.md`, using the date in its
  `date` field. The file covers the previous working day, so after a weekend
  this is the last workday.
- Set the `date` field to today.
- Restart the ids at `001` for the new day; the archive keeps yesterday's.
- Retain `starting prompt`, updating it only when startup instructions change.
- Replace `what happened yesterday` from the work notes' entries for the date
  the archived file covers. Clear `stand-up notes`, which the archive keeps.
- Move the bullets of `stand-up topics for tomorrow` into `stand-up topics`,
  replacing its old bullets, then empty `stand-up topics for tomorrow`. The
  archive keeps both as they were.
- Refresh the suggestions from the plans: drop what is done, keep what is still
  open, and add the next unfinished actions.
- Keep each blocked item that is still blocked. Move one that is unblocked back
  to the suggestions.
- Keep each fact in `today relevant facts` that is still true, drop the rest,
  and add new ones from the work notes and plans.
- Empty `done today`.
- Update `active projects` from `projects/active/`.

## Starting Structure

````markdown
# today

[Today guidance](https://github.com/kexxer-ui/kexxer-work-notes/blob/main/docs/today-document-guidance.md)

Guidance version: 1.6.0

Kexxer Work Notes version: 0.15.1

date: 2026-11-11 (wednesday)

## starting prompt

```text
Start in `<work-notes-directory>` and prepare for today's discussion. Read `today.md`, the applicable agent instructions, and the current local Kexxer guidance they reference, including the today, repository, roadmap, plan, and work-note guidance. Read the coding style guides listed in the workspace agent instructions and apply each within its stated scope. Compare the Kexxer Work Notes version recorded in `today.md` with the `version` in the `kexxer-work-notes` repository's `package.json`. If it changed, compare each guidance document's current version with the `Guidance version` recorded in every document that follows it (today, roadmap, plan, work notes, and the agent instructions in each repository), list those that are behind, bring them into compliance or ask me when a change needs a decision, then record the new version. Follow the conversation style in the agent instructions: reply like a person, briefly, and I'll ask for more. Review each active project's roadmap, plan facts and remaining actions, and recent work notes. Use today's date in `<time-zone>`; if `today.md` covers an earlier day, archive it unchanged and refresh it according to the guidance, retaining this starting prompt. If it already covers today, preserve today's entries and reconcile only outdated information. Before working on a source repository, read its README and applicable agent instructions. Finish with a brief account of where we left off, today's main blockers, and the most useful next decision or action to discuss.
```

## what happened yesterday

1. (001) glass: created the project folder and roadmap
2. (002) glass: chose the approach and recorded it in the plan

## stand-up topics

- glass: ask the team which environment verification should use

## stand-up notes

- decision: verification uses the test environment

## today relevant facts

- production deployments are blocked until approval

## done today

## suggestions for today

1. (003) glass: confirm the goal and constraints with the team
2. (004) glass: draft the verification plan
3. (005) no project: review the sprint's open tasks

## blocked

- glass: deploy the change; waiting on approval

## stand-up topics for tomorrow

- glass: ask whether the deploy needs a second approver

## active projects

- glass - example-repository: an example project that shows the formats
````
