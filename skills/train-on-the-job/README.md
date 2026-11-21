# train-on-the-job

Helps you learn a language, framework, or other technical skill by building a real project. It tracks what you understand, apply, and demonstrate independently separately from what the project delivers.

## Usage

Tell the agent what you want to build, what you want to learn, and your starting experience. Agree on one small step at a time. The agent verifies the step, explains what happened, and waits for questions or an explicit request to continue. You can pause, resume, or end training whenever you wish.

Choose how hands-on you want to be, and change modes as you go:

- **Demonstration (default):** The agent implements the agreed step and explains its decisions.
- **Guided implementation:** You participate in design, implementation decisions, or interpreting checks.
- **Learner implementation:** You write the code from agreed goals and constraints; the agent reviews it.
- **Independent design and review:** You design and implement the change; the agent reviews both.

## Example prompts

These are prompts for your agent, not shell commands.

```text
Use train-on-the-job to teach me Go while we build the project I need. I'm new to Go; let's start with one small step.
Use train-on-the-job in learner implementation mode. Give me the next goal and acceptance criteria, then review my attempt.
Use train-on-the-job to resume my training, review my progress, and suggest the next step.
```

## Resuming across sessions

During setup, the agent offers to keep concise progress and history notes in `.docs/totj/` or another location you choose. It asks for permission to create and routinely update them, and separately before changing Git exclusions. You can choose a local exclusion such as `.git/info/exclude`, or a shared `.gitignore` rule. Ignoring files does not untrack them, encrypt them, or back them up in Git. If you decline notes, training can continue, but progress may not persist across sessions.

The agent can also propose an opt-in `AGENTS.md` reminder to load the skill and notes in future sessions. This does not authorize code edits. Review it before accepting: a tracked reminder may affect teammates. The skill must be installed and discoverable, and loading is not guaranteed. Request the skill by name if needed.

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
