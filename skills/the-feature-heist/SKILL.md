---
name: the-feature-heist
description: Elicit requirements from a one-sentence seed through a guided, code-aware interview (broad questions first, then specific ones), then write a detailed implementation plan into a timestamped markdown file (.plans/yyyymmdd-hhmm-slug.md) split into sequential steps with concrete file changes, code snippets, acceptance checks, and one proposed commit per step. Use when asked to plan a feature, break down a big change into steps, or produce an implementation plan before coding.
version: 0.1.0
---

# the-feature-heist

## Overview

Turn a rough feature idea into a **step-by-step implementation plan stored as a markdown file**. The plan is the contract for the work: each step is independently executable, verifiable, and maps to exactly one commit.

Planning happens in two phases:

1. **Interview** — the user supplies only a short seed (one sentence, title-like). The agent inspects the code, then asks **broad → specific** questions, one round at a time, until the requirements are unambiguous. The user never has to pre-write a specification.
2. **Authoring** — the collected answers become the plan file, with concrete code snippets and one commit per step.

This skill writes plans only. It does **not** implement the feature unless the user explicitly asks to execute a step afterwards.

Project-agnostic: the plan is derived from inspecting the actual repo, never from assumptions about stack, folder layout, or framework.

## Trigger examples

- "Plan this feature before we start coding."
- "I need to add user invitations to the app." *(a short seed is enough — do not ask for a full spec)*
- "Break this change into steps I can apply one at a time."
- "Write an implementation plan for adding X."
- "Draft a plan file for the refactor."

## Output contract

| Property | Value |
|---|---|
| Location | `.plans/` at the repo root (create the folder if missing) |
| Filename | `<yyyymmdd-hhmm>-<slug>.md` — timestamp first, kebab-case slug of the feature |
| Timestamp | Current local time of the machine, not a guessed date |
| VCS | `.plans/` is expected to be git-ignored; do not commit plan files |
| Step size | One step ≈ one reviewable commit |
| Code | Concrete snippets for every non-trivial change |
| Interview | Rounds of ≤ 4 questions, broad → specific, each with a proposed default |

Get the timestamp from the shell so it is never fabricated:

```bash
mkdir -p .plans
STAMP=$(date +%Y%m%d-%H%M)
echo ".plans/${STAMP}-<slug>.md"
```

```powershell
# Windows PowerShell equivalent
New-Item -ItemType Directory -Force .plans | Out-Null
Get-Date -Format "yyyyMMdd-HHmm"
```

Slug rules: lowercase, kebab-case, 3–6 words, derived from the feature (`add-oauth-login`, `refactor-order-pipeline`).

If `.plans/` is not yet ignored, tell the user once and offer the one-line fix (only add it with their confirmation):

```bash
grep -qxF '.plans/' .gitignore || echo "add  .plans/  to .gitignore to keep plans out of commits"
```

## Workflow

### Step 1 — Accept the seed

One sentence is the expected input. Do **not** ask the user to write a specification, and do not refuse a vague request — vagueness is what the interview exists to resolve.

Seed forms that are all acceptable:

- "Add OAuth login."
- "The order list needs CSV export."
- "Refactor the payment pipeline so it supports retries."

Derive a working title and candidate slug from the seed, and skip to Step 2 immediately. The only thing worth asking at this point is a blocking *identity* question (e.g. two different subsystems could match the seed).

### Step 2 — Reconnaissance pass (before any question)

A plan written without reading the code is fiction. Do this silently, before the first interview round, so every question is grounded in the real codebase:

- Locate the entry points, modules, and configs the feature touches.
- Read the files that will actually change (or the closest analogue if the feature is new).
- Discover the repo's conventions: naming, error handling, test layout, validation commands.
- Read `AGENTS.md` (or equivalent) for build/test/lint commands and boundaries.
- Note existing patterns to reuse (helpers, base classes, DTOs, migrations).

Output of this pass is **not** a plan but a findings list you will use twice: to skip questions the code already answers, and to make the remaining questions concrete (naming real files, real symbols, real constraints).

If the feature cannot be placed in the codebase at all after this pass, say what is missing and ask about the target area — that is the only legitimate blocking question here.

### Step 3 — Interview: broad → specific

Run the interview in **rounds**. One round per message, then wait for the answers. Never dump the whole questionnaire at once.

#### Round structure

| Round | Focus | Typical questions |
|---|---|---|
| 1 | Outcome | What must be possible when this is done? Who or what triggers it? What does "done" look like? |
| 2 | Boundaries | What is explicitly out of scope? Must-have vs nice-to-have? Which existing behaviour must not change? |
| 3 | Data & contracts | New/changed schema or persisted data? Migration and backfill? API, event, or config-contract changes? Back-compat needed? |
| 4 | Constraints | May new dependencies be added? Performance/security/authorization limits? Platform or version targets? |
| 5 | Edge cases & rollout | Failure paths, permissions, empty/partial states, feature flag, observability, docs |

Adapt the sequence to the feature: skip rounds the code or the answers already settle, expand a round that turns out to be load-bearing.

#### Rules for each question

- **At most 4 questions per message**, numbered, ordered broad → specific.
- Every question carries a **`Default:`** — a proposed answer derived from the reconnaissance findings. The user can accept it, so no question may be unanswerable.
- Prefer **multiple choice** (`a) … b) … c) …`) with the recommended option marked. Open-ended questions are the exception, reserved for intent.
- Say **why it matters** in one clause when the trade-off is not obvious ("this decides whether step 3 needs a migration").
- **Never ask what the code answers.** State it as a finding instead: "I found session tokens signed with HS256 in `src/auth/session.ts`; I'll keep that unless you say otherwise."
- **Never propose an implementation** during the interview. Collect decisions; ordering and code come later.
- New uncertainty opened by an answer becomes a targeted follow-up in the next round.

#### Example round

```markdown
Got it — CSV export of the order list. I read `src/orders/` and `src/api/routes/orders.ts`.
Three questions to shape the plan:

1. **Export source** — the same rows the list endpoint returns, or all orders regardless of filters?
   a) Exactly the current filters and sort (recommended — reuses `listOrdersQuery`)
   b) All orders, ignoring filters
   Default: (a)

2. **Size limit** — the list endpoint paginates at 100. Should the export stream everything?
   a) Stream all rows, no cap (recommended)
   b) Cap at a fixed number of rows and reject larger exports
   Default: (a) — this decides whether step 3 uses a streaming writer or a buffer.

3. **Format** — RFC 4180 with quoted fields and header row?
   a) Yes, plus UTF-8 BOM for Excel (recommended)
   b) Plain, no BOM
   Default: (a)
```

#### Exit conditions

Stop interviewing when any of these hold:

- All five rounds' topics are resolved by user answers, code findings, or accepted defaults.
- The remaining uncertainties are non-blocking — move them to **Open questions** with `blocking? no`.
- The user says **`defaults`** (accept every proposed default) or **`enough`** / **`stop interview`** — then write the plan and flag every defaulted decision in the plan's decision table.

Guardrails: if a feature is still ambiguous after ~5 rounds, do not keep drilling — propose narrowing the scope to a first slice and confirm that narrowed scope instead. If an answer reveals the request is much larger than the seed implied (multiple sub-features, cross-team impact), say so and propose splitting into phases before writing.

#### Coverage checklist (self-check before leaving the interview)

- [ ] Outcome and definition of done
- [ ] In scope / out of scope
- [ ] Affected subsystems identified by path
- [ ] Data and contract changes (or explicit "none")
- [ ] Compatibility / migration stance
- [ ] Dependency and constraint stance
- [ ] Failure and permission behaviour
- [ ] Rollout, observability, and doc impact
- [ ] Success criteria that can be verified

### Step 4 — Read back the scope, get approval

Before writing the file, send a short readback — 5–8 bullets: goal, in-scope, out-of-scope, key decisions, biggest risk. Ask for a single confirmation, then write the plan. This catches misunderstandings while they are still cheap to fix.

If the interview is spread across sessions or the user wants to see progress early, create the plan file now with `Status: Draft` from what is settled so far and grow it — but confirm the scope readback before writing the implementation steps.

### Step 5 — Decide the step split

Split by **deliverable slice**, not by file. Good seams:

- foundation (schema/types/config) → core logic → integration/wiring → UI or API surface → docs/tests
- refactor-then-behaviour (behaviour-preserving move first, semantics second)
- vertical slice per capability when the feature has independent sub-features

Each step must satisfy:

- **Compiles/works on its own** — no step leaves the repo in a broken state unless it is explicitly a paired step.
- **Reviewable in isolation** — roughly ≤ 400 changed lines; split further if larger.
- **Verifiable** — has a concrete acceptance check (a command, a test, or an observable behaviour).
- **Commit-sized** — one commit, with the proposed message written in the step.

Ordering rule: riskiest/uncertain step early, or isolated behind a flag, so surprises surface before the surface area grows.

### Step 6 — Write the plan file

Use this skeleton. Keep the header table and the step structure — they make the plan machine-readable for later execution.

````markdown
# <Feature title>

| Field | Value |
|---|---|
| Created | yyyy-mm-dd hh:mm |
| Slug | `yyyyMMdd-HHmm-<slug>` |
| Status | Draft \| In progress \| Done |
| Steps | N |
| Branch suggestion | `feat/<slug>` |

## 1. Brief

> <the seed sentence, verbatim>

## 2. Goal

One paragraph: what changes for the user/system when this plan is complete.
Definition of done in 2–4 bullets.

## 3. Decisions from the interview

| Topic | Decision | Source |
|---|---|---|
| Export source | Reuse current filters via `listOrdersQuery` | user |
| Export size | Stream all rows, no cap | default accepted |
| Token algorithm | Keep HS256 (`src/auth/session.ts`) | code finding |

Source values: `user` (explicit answer), `default accepted`, `code finding`. Every decision taken without an explicit answer must appear in this table — it is where the user vetoes wrong assumptions.

## 4. Context & assumptions

- What exists today (files, modules, behaviour) — with paths.
- Assumptions taken where requirements were silent (each one marked so the user can veto it).
- `TODO: confirm` for anything unresolvable from the code.

## 5. Out of scope

- Explicitly excluded work, so scope creep is visible during execution.

## 6. Files affected

| File | Change type | Step |
|---|---|---|
| `src/auth/login.ts` | modify | 2 |
| `src/auth/oauth.ts` | new | 3 |

## 7. Implementation steps

### Step 1 — <imperative title>

- [ ] Status: todo

**Intent** — why this step exists and what it enables next.

**Changes**

| File | Action | Notes |
|---|---|---|
| `path/to/file` | modify | add `X` before `Y` |

**Code**

```<lang>
// path/to/file — before
<current code>

// path/to/file — after
<new code>
```

<new file example, when the step creates one>

**Acceptance check**

```bash
<command to run>            # e.g. test filter, lint, build, manual check
```
Expected: <observable result>

**Commit**

```
<type>(<scope>): <subject ≤ 72 chars>
```

**Rollback** — how to undo this step alone (revert commit, drop migration, feature flag off).

---

### Step 2 — <imperative title>
…same structure…

## 8. Risks & mitigations

| Risk | Impact | Mitigation |
|---|---|---|

## 9. Verification plan

- Per-step checks are in each step.
- End-to-end: <commands / manual scenario that proves the feature works>.
- Regression surface: <areas most likely to break>.

## 10. Open questions

- [ ] <question> — blocking? yes/no
````

Snippet requirements:

- Show **before/after** for modifications; whole snippets for new files.
- Copy real surrounding code from the inspected files — never invent identifiers, imports, or APIs.
- Keep snippets minimal but runnable-looking: include imports if the step adds new ones.
- Mark uncertainty inline: `// TODO: confirm signature with FooService.find()`.

### Step 7 — Review the plan with the user

Before finishing, report:

- Path of the created file.
- Number of steps and their titles (one line each).
- Every decision taken as a default (so it can be vetoed).
- Open questions that need a decision.
- Anything discovered in the repo that contradicts the request.

Ask the user to confirm or amend the plan before any implementation starts.

## Executing a plan later

When the user says "execute step N" / "apply the plan" / "run the next step":

1. Read the plan file; check its **Decisions from the interview** table first — a wrong `default accepted` decision can invalidate several steps, so raise it before editing anything. Then pick the requested step (lowest unchecked by default).
2. Restate the step's intent, files, and commit message before editing.
3. Implement exactly that step — do not fold in later steps.
4. Run the step's acceptance check.
5. Update the plan: tick the checkbox, set `Status`, append to a short execution log (date, commit hash or note if not committed).
6. Propose the step's commit message (via `diff-and-dish` if available) and wait for approval.
7. Stop. One step per user request unless told "continue".

If reality diverges from the plan (file moved, API changed, step too big), **update the plan file first**, note the deviation, then implement. Never silently deviate.

## Safeguards

- **Never demand a full specification up front.** The seed is one sentence; extracting the rest is the agent's job, not the user's.
- **Never dump the whole questionnaire at once.** One round, ≤ 4 questions, wait for answers.
- **Never ask a question the code can answer** — inspect first, then ask; report findings instead of interrogating.
- **Never fabricate file paths or symbols.** Verify each path with a read or listing before it enters the plan.
- **Never write the plan into a tracked location** — respect `.plans/`; do not replace it with `docs/` because `docs/` feels more conventional.
- **Do not implement while planning** unless asked; a plan that is half-applied is worse than no plan.
- **Do not include secrets, tokens, or real credentials** in snippets, even from the repo; use placeholders.
- **Existing plan for the same feature** — check `.plans/` first; offer to continue/update the newest matching file instead of creating a near-duplicate.
- **Filename collisions** (same minute) — append `-2` rather than overwriting.
- **Oversized feature** — if the plan exceeds ~10 steps, propose splitting into phases (`## Phase A …`) or separate plan files per phase.

## Cross-project portability notes

- No assumption about language, framework, package manager, or test runner; all commands come from the repo's own conventions (`AGENTS.md`, CI config, manifests).
- Works in non-git directories: create `.plans/`, warn that ignoring it is moot, continue.
- Works in monorepos: keep one plan at the repo root and mention affected packages in the files table, unless the user wants per-package plans.
