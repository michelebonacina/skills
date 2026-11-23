# diff-and-dish

Reviews file changes and proposes a git commit message, relevant validation checks, and documentation updates. It can also draft migration guidance for breaking changes. It works across stacks and always asks for explicit confirmation before staging and committing the updated files with the proposed message.

## Usage

Run it after editing, creating, or deleting files. Your agent may select it automatically, but you can also request it by name. Review the proposed commit message and run any relevant checks that haven't already been run. At the end of the response, the agent asks whether to stage the updated files and commit with that message. It never commits without your explicit confirmation; if you confirm, it stages only the intended files and creates the commit.

## Example prompts

These are prompts for your agent, not shell commands.

```text
Use the diff-and-dish skill to review my changes and suggest a commit message.
Use diff-and-dish to check whether this configuration change needs migration notes or documentation updates.
Yes, stage the updated files and commit them with the proposed message.
```

## Project-level preferences

To encourage consistent automatic use, add this instruction to your project's `AGENTS.md` (or your agent's equivalent instructions file):

```markdown
After editing, creating, or deleting files, load the available `diff-and-dish` skill and follow its post-edit workflow, including proposing a commit message. Always ask for my explicit confirmation before staging and committing, and never commit without it.
```

To opt out instead, use this instruction:

```markdown
Do not automatically load or follow `diff-and-dish` after file changes, and do not propose a commit message unless I explicitly request one.
```

These instructions are not a guaranteed on/off switch. For a one-time exception, ask your agent to skip the workflow or not propose a commit message. To keep the skill out of automatic selection entirely, remove all installed copies from locations your agent discovers, then reload or restart the agent if needed.

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
