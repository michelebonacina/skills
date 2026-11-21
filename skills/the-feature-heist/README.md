# the-feature-heist

Turns a one-sentence feature idea into an implementation plan. Use it when you want to clarify requirements or break a large change into reviewable steps before writing code.

## Usage

1. Give the agent a one-sentence description of the feature. It inspects the repo and asks a few questions at a time, from broad goals to implementation details, with a suggested default for each question.
2. Review the agreed scope before the agent writes a timestamped plan at `.plans/<yyyymmdd-hhmm>-<slug>.md`. Add `.plans/` to `.gitignore` if you want to keep plans out of commits.
3. Review the plan. Each step includes concrete file changes, code snippets, an acceptance check, and a proposed commit message. Ask the agent explicitly to execute a step when ready; it implements that step, checks it, and updates the plan before stopping.

## Example prompts

These are prompts for your agent, not shell commands.

```text
Use the-feature-heist skill to plan adding user invitations to the app.
Use the-feature-heist skill to plan the OAuth login feature — the seed is enough, ask me what you need.
Use the-feature-heist skill to execute step 2 of the newest plan in .plans/.
```

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
