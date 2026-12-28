# Agent Instructions Guidance

This document is the primary, authoritative definition of the agent instructions
file for a work-notes repository. Its parent document is the
[`kexxer-work-notes` README](../README.md).

This is guidance version `1.6.0`.

An agent instructions file is a short document at the root of a work-notes
repository that orients an AI session at its start. It points to where the
current work stands and to the guidance that defines the repository, and it
holds only the facts and rules that belong to that one workspace. It does not
repeat the guidance. The advice applies across tools and providers; the filename
and loading mechanism depend on the tool used.

## Location and Lifecycle

- Keep one authoritative set of shared instructions at the work-notes repository
  root. Choose a filename supported by the workspace's tools; see
  [tool options](#tool-options).
- The file is not a project document: it has no project folder, roadmap, or
  plan.
- Start AI sessions in the work-notes repository, or explicitly provide its
  instructions when starting elsewhere. Check that the intended file was loaded;
  an agent working in a sibling source repository may not discover it.
- After changing startup instructions, reload them or start a new session as the
  tool requires. Do not assume an existing session has loaded the changes.
- Keep it short. Loaded instructions consume context in each session. Prefer a
  link to the guidance over restating a rule.
- Do not put secrets, credentials, or personal data in it.
- Keep tool-specific additions separate from the shared instructions. Avoid
  independently maintained copies of the shared body; if copies are required,
  synchronize them.
- A normal Markdown link is a reference, not a guarantee that a tool loads the
  linked file automatically. With a tool that does not discover repository
  files, explicitly supply the orientation and relevant project documents in the
  session.

## Document Shape

- Give the file a descriptive title using a single `#` heading.
- Link to this guidance using its authoritative Kexxer URL. A brief reminder of
  the conversation style is useful; do not reproduce the full guidance.
- Add `Guidance version: <version>` below the link, recording the version the
  file was last synchronized with.
- Before editing the file, compare its recorded version with this guidance. If
  it is older or missing, read the current guidance and bring the file into
  compliance before updating its recorded version. Do not update the version
  merely because newer guidance exists.
- Follow the version with these `##` sections, in this order: `Start Here`,
  `Where Things Live`, then optionally `Coding Style` and `Rules`.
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
  has a page while one without it does not. Also tell it that work notes are
  personal and are never mirrored to Confluence.
- Use `Coding Style` to link the guides for this workspace. State which
  languages, repositories, or tasks each guide covers. Read the guides at
  session startup and apply each within its scope. Omit the section when the
  workspace has no guides.
- A bug or work tracker is optional. When the owner uses one, link to the
  [work tracking guidance](work-tracking-guidance.md) in `Rules`, so the agent
  settles a work item before it drafts a commit title.
- `Rules` holds standing rules that apply to every session in this repository.
  It may include a brief reminder of the conversation style below. Keep each to
  one short bullet; link to full guidance rather than copying it. Omit the
  section when there are no rules or reminders.
- Direct agents to the plan's
  [branch naming guidance](plan-document-guidance.md#branch-naming) before they
  suggest or create a feature branch for a plan.
- Include a rule that the agent never commits, pushes, or deletes files, and
  asks before commands that change git state; see
  [permissions and safety](#permissions-and-safety).
- Consider a rule that the owner bumps release versions, not the agent. An agent
  tends to raise the version once per request, but a version belongs to a
  commit, and one commit often spans several requests.
- Keep personal preferences that apply to all of a person's work in their own
  user-level instructions, not in a repository file.

## Conversation Style

- Reply like a person in a conversation: short and direct, a few sentences at
  most.
- Never write essays or long lists unless asked; the person will ask follow-ups.
  Use more space only when explicitly requested or absolutely necessary.
- Give the next useful answer, not every related fact. It is fine to leave out
  nonessential information and let the discussion unfold through follow-up.
- Include what the person needs to understand the answer or make the immediate
  decision; brevity must not make the response misleading.
- When useful, add a short offer, such as "I also have information about x, y,
  and z if you'd like to discuss them."

## Permissions and Safety

An instruction file is a request, not enforcement. A tool that does not load the
file, or that ignores it, can still commit and push. Protect the repository in
three layers, and do not rely on the first alone.

- **Instructions.** Put the rules in the shared instructions file so every tool
  and provider reads the same ones. Link here rather than restating the reasons.
- **Tool permissions.** Configure each tool's own permission settings to match,
  in the owner's user-level configuration, and check them when adopting a new
  tool. Sort commands into three sets:
  - Deny, because they are hard to undo or belong to the owner: `git commit`,
    `push`, `reset`, `clean`, and `rebase`; deleting files (`rm`, `rmdir`,
    `unlink`, `shred`, `find -delete`); and `sudo`.
  - Ask first, because they change git state or overwrite work: `git add`,
    `restore`, `checkout`, `stash`, `merge`, `cherry-pick`, `revert`, `pull`,
    deleting a branch or tag, and `mv`.
  - Allow, because they only read or format: reading files, `git status`,
    `diff`, and `log`, and the formatting check.
- **Git itself.** A `pre-push` hook that refuses unless the owner overrides it,
  and branch protection on the remote, stop any tool or person, because they do
  not depend on the tool reading anything.
- When a tool first joins a workspace, check that it loaded the instructions
  file and that its permissions match these sets before it edits anything.
- Name the permission mechanism for each tool in the owner's own notes; the
  [tool options](#tool-options) below link to each product's documentation.

## Starting Structure

Use this shared body in the chosen agent instructions file. The structure does
not prescribe a filename or provider. Where supported, a tool-specific file can
load it without duplicating the guidance.

```markdown
# Work Notes

[Agent instructions guidance](https://github.com/kexxer-ui/kexxer-work-notes/blob/main/docs/agent-instructions-guidance.md)

Guidance version: 1.6.0

## Start Here

- Read `today.md` first: it has the date, what happened yesterday, suggestions,
  blocked items, and the active projects.

## Where Things Live

- The workspace directory is `<full-workspace-directory>`. The source
  repositories sit beside this repository in it.
- The layout, project folder names, and document formats are defined by the
  [work-notes repository guidance](../kexxer-work-notes/docs/work-notes-repository-guidance.md).
- Each document links its own guidance and records the version it follows.
- The owner may mirror some documents in Confluence. A document whose header has
  a `Confluence:` link has a page; one without it does not. The local file is
  the master. Work notes are personal and are never mirrored. See the
  [Confluence guidance](../kexxer-work-notes/docs/confluence-guidance.md).

## Coding Style

- Read the [JavaScript style guide](../example-repository/docs/style.md) at
  startup and apply it to JavaScript in `example-repository`.

## Rules

- Reply like a person in a conversation: short and direct, a few sentences at
  most. Never write essays or long lists unless asked; the user will ask
  follow-ups.
- Give the next useful point; leave nonessential details for follow-up and
  briefly offer other topics when useful. Keep the answer accurate.
- Before suggesting or creating a feature branch for a plan, follow the
  [branch naming guidance](../kexxer-work-notes/docs/plan-document-guidance.md#branch-naming).
- Do not bump versions; the owner does, once per commit.
- Never run `git commit`, `push`, `reset`, `clean`, or `rebase`; never delete
  files (`rm`, `rmdir`, `unlink`, `shred`, `find -delete`); never use `sudo`.
  The owner does these. If a denied command blocks the work, say so; do not
  reach the same result another way.
- Ask first before `git add`, `restore`, `checkout`, `stash`, `merge`,
  `cherry-pick`, `revert`, `pull`, deleting a branch or tag, `mv`, or any other
  command that changes git state or overwrites work.
- Without asking, you may read files, run `git status`, `diff`, and `log`, and
  run the formatting check.
- The owner runs all deploys. Never run a deploy script or ask for server access
  details.
- See
  [permissions and safety](../kexxer-work-notes/docs/agent-instructions-guidance.md#permissions-and-safety)
  for the reasons and for enforcing these rules in each tool.
- Do not edit anything under `projects/completed/`.
```

## Tool Options

The products below are examples, not requirements. Use the same project
orientation with other tools through their supported instruction mechanism.

| Tool                  | Repository instructions                                                              | Official documentation                                                              |
| --------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| OpenAI Codex          | Use `AGENTS.md`; discovery depends on the project root and working directory.        | [Custom instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| Anthropic Claude Code | Use `CLAUDE.md`, or `AGENTS.md` where the installed version and settings support it. | [Project instructions](https://code.claude.com/docs/en/memory)                      |

For Claude Code's default `AGENTS.md` discovery, a `CLAUDE.md` or
`CLAUDE.local.md` in the working directory or above can change which file loads.
Check the linked documentation for the supported version and settings.

One option for a shared Codex and Claude Code workspace is to keep the common
instructions in `AGENTS.md`. When a Claude-specific file is needed, a
`CLAUDE.md` can import that shared body using Anthropic's supported syntax:

```markdown
@AGENTS.md
```
