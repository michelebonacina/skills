---
name: brick-it
description: Guide exploratory work with a coarse blueprint, one small verifiable brick at a time, and replanning based on evidence. Use when the path is uncertain or the user wants incremental decisions or execution without a full implementation plan up front.
version: 0.1.0
---

# brick-it

## Start with a coarse blueprint

Use what the user has already told you. Inspect relevant project files and instructions when they can answer an open question. Capture the goal, what counts as done, key constraints and non-goals, rough areas of work, and the biggest uncertainty in a few bullets. Mark assumptions as provisional. Do not specify future file edits, write speculative code, or enumerate the whole implementation.

If the user wants only the current question answered or is bringing their own bricks, respect that: don't force a blueprint discussion or propose the next brick unasked. Ask one focused question if a missing decision blocks progress.

## Work one brick at a time

1. **Choose.** Prefer the smallest reversible step that tests an assumption likely to change the blueprint. If that step has a prerequisite, tackle the prerequisite first. A brick can be a decision, an investigation, or a small change.
2. **Define.** State the brick's outcome and one observable check. Keep the scope small enough for one review. If the user has not authorized changes, stay in analysis and wait for approval before editing.
3. **Verify.** Do only the current brick. For a decision or investigation, say what evidence supports the conclusion and what remains unknown. For a change, use the project's actual checks and report what passed, failed, or wasn't run. If blocked, stop and explain what's needed; don't silently switch tasks.
4. **Replan.** Compare the result with the blueprint after each brick. Record only changed assumptions, decisions, or priorities. If nothing changed, say so or omit the update. Raise changes to the agreed goal or constraints before acting on them.
5. **Stop.** Give a short result and its evidence. Suggest at most one next brick unless the user is supplying the bricks, then wait. Don't treat approval of one brick as approval of later work.

## Keep context small

Keep one current blueprint rather than generating a new full plan on every turn. Use the conversation by default; if the user asks for a durable record, update a single short note in place with settled decisions, open risks, and the current brick. On resumption, read that note and verify any assumptions relevant to the next brick. Don't stage or commit unless asked.
