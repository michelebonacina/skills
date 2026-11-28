# brick-it

Work through an uncertain problem without writing a detailed implementation plan up front. Sketch the goal, constraints, and biggest unknown, then tackle one small, verifiable “brick” at a time. After each brick, revise only what the evidence changed and stop for your input.

## Usage

Ask your agent to use `brick-it`, then give it a goal or just the first question. A brick can be a decision, a fact-finding exercise, or a small implementation step. You can bring your own bricks, keep the session analysis-only, or ask the agent to propose one next brick at a time. Ask for a short progress note if you want to resume across sessions.

### Example prompts

- “Use `brick-it` to sketch this migration. Tell me the biggest uncertainty and propose one way to test it. No edits yet.”
- “Use `brick-it`. I'll bring the questions. First: should this live in the existing repo or in a separate project?”
- “Implement only this brick, run its acceptance check, and tell me what it changes about our blueprint.”

For a detailed implementation plan before coding, see [the-feature-heist](../the-feature-heist/README.md).
