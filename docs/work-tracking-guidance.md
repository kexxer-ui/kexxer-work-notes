# Work Tracking Guidance

This document is the primary, authoritative definition of how commits relate to
a bug or work tracking system, such as Jira. Its parent document is the
[`kexxer-work-notes` README](../README.md).

This is guidance version `1.0.0`.

The [plan guidance](plan-document-guidance.md) defines `[commit]` TODOs. This
guide defines how those commits are tied to work items in the tracker the
project uses.

## Optional Tracking

- A tracker is always optional. A project or repository that has no bug or work
  tracking system has no work items, no keys in commit titles, and nothing below
  applies to it.
- Work notes are personal. Never cite work-notes paths in work items, commit
  messages, or code comments.
- The tracker's conventions belong to the repository and the owner. This
  guidance defines only the habit of associating commits with work items.

## Which Commits Need a Work Item

- Any commit that changes application behavior is associated with a work item.
- Version-only commits and documentation-only commits usually are not. Treat
  other commits that cannot change behavior, such as formatting or comment-only
  changes, the same way.
- When it is unclear whether a commit changes behavior, assume it does and ask
  the owner.

## One Work Item per Commit

- Prefer one work item per behavior-changing commit. The commit is the unit of
  work and its work item describes it.
- A work item may be created from above, for example by management, to push
  certain work. Such an item is often wrong or only stands for a concept.
  Splitting it, or replacing it with items that match the actual commits, is
  normal. Bugs are usually accurate already and are less likely to need this.
- Name the replaced item in the new item, such as "Replaces <key>", so the
  history stays traceable, even when the old item is deleted afterward.
- Never close, edit, split, or delete a work item without asking the owner.

## When to Settle the Work Item

- Decide at two points, both before writing a commit message.
  - **Plan time:** when a `[commit]` TODO is written, note whether it has a work
    item or needs one.
  - **Work time:** when starting a `[commit]` TODO, and at the latest right
    before the commit, know the commit's scope and whether a fitting work item
    exists. If one does not, offer to draft it from the TODO and let the owner
    create it.
- Record the work item's key on the `[commit]` TODO once it exists, so later
  sessions do not have to ask again.
- The commit title starts with the work item's key when there is one, so settle
  it before drafting the title. Follow the repository's own title format for
  everything else.
- Never invent a key. If it is missing, ask.

## Estimates

- Estimation culture, such as story points, is specific to each organization and
  team. Do not assume a scale or document one here.
- When the tracker uses estimates and one is needed, ask the owner what the
  convention is and follow it.
