# diff-and-dish

Reviews file changes and proposes a Git commit message, relevant validation checks, and documentation updates, including migration notes for breaking changes. It never stages or commits unless you explicitly ask for it in the same message, and it asks for separate approval before applying documentation edits.

## Usage

Run it after editing, creating, or deleting files. Your agent may select it automatically, or you can request it by name. Review the proposed commit message and run any relevant checks that haven't already been run.

1. If documentation updates are proposed, the agent asks whether to apply them and waits for your explicit approval. You can approve all or part of the proposal, or skip it.
2. After that decision, or right away if no docs need updating, the agent shows the final file list and commit message. It asks separately before staging and committing. Approving docs does not authorize either Git action.

Approvals are single-use: an earlier "yes" to a commit, or a standing preference for automatic commits, does not authorise a later commit. Words such as "ok", "proceed" or "update the code" are not commit requests.

If you request more edits before approving either proposal, the agent refreshes the commit message and pending documentation updates to cover all relevant uncommitted work from the session. It keeps what still applies, removes what no longer does, and asks for fresh approval of the revised proposal.

## Example prompts

These are prompts for your agent, not shell commands.

```text
Use the diff-and-dish skill to review my changes and suggest a commit message.
Use diff-and-dish to check whether this configuration change needs migration notes or documentation updates.
Yes, apply the proposed documentation updates.
Skip the documentation updates this time.
Yes, stage the updated files and commit them with the proposed message.
```

## Project-level preferences

To encourage consistent automatic use, add this instruction to your project's `AGENTS.md` (or your agent's equivalent instructions file):

```markdown
After editing, creating, or deleting files, load the available `diff-and-dish` skill and follow its post-edit workflow. Never stage or commit unless I explicitly ask for it in the same message. Ask for my explicit confirmation before applying any proposed documentation updates, then ask separately before staging and committing.
```

To opt out instead, use this instruction:

```markdown
Do not automatically load or follow `diff-and-dish` after file changes, and do not propose a commit message unless I explicitly request one.
```

These instructions are not a guaranteed on/off switch. For a one-time exception, ask your agent to skip the workflow or not propose a commit message. To keep the skill out of automatic selection entirely, remove all installed copies from locations your agent discovers, then reload or restart the agent if needed.

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
