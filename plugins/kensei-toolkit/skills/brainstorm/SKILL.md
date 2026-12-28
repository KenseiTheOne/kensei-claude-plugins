---
name: brainstorm
description: Collaborative design dialogue before implementation — turns an idea into a validated design through focused questions, honest challenge, approach exploration, and incremental validation. Use when the user explicitly asks to brainstorm or design together — "brainstorm", "let's brainstorm", "help me design", "explore options for", «брейншторм», «побрейнштормим», "давай обсудим идею", "помоги спроектировать", "продумай со мной". Not for routine implementation requests or quick questions.
argument-hint: "[topic or idea]"
---

# Brainstorm — turn an idea into a design through dialogue

Collaborative and conversational. The deliverable is a decision the user stands behind, captured in a brainstorm doc — plus a standalone implementation plan when the outcome is something to build. Implementation is a separate decision at the end, made by the user. If `$ARGUMENTS` is non-empty, it's the topic — start from it instead of asking what to brainstorm.

If `.claude/brainstorm-rules.md` exists in the project, read it first: its preferences, constraints and docs location supplement this process without replacing the phases.

## Scale check

- **Small** — a utility, a single component, an isolated tweak. Compress: quick context check, at most one clarifying question, one recommended approach with an alternative mentioned in passing, design in a single message. No brainstorm doc or plan file unless the user asks. End by asking whether to implement now.
- **Large** — a feature, a system, an architectural decision. Full process below.

Unsure which — ask.

## Asking questions

The user's attention is the scarce resource, so each AskUserQuestion call should earn its round-trip:

- **One decision per question**, with options the user would actually pick between; the recommended one goes first.
- **Group independent questions** in one call (up to 4). Ask a question on its own when its options depend on an earlier answer.
- **No empty options** like "Needs changes": they add a round-trip with nothing in it. Corrections come through Other or as a chat message, sometimes while a question is open; either one overrides the option picked.

## Phase 1 — Understand

1. Gather context first: relevant files, docs, recent commits. Look also for what already solves something close — the user's other projects within reach, and known products. Delegate a wide sweep to an Explore agent.
2. **Why before how.** When the request names a solution ("a web page for statuses") without saying what it is for, first ask which real situation it should help in, with "nothing specific yet" among the options. Questions about features wait for that answer.
3. Then ask what the context doesn't answer: constraints, success criteria, integration points.

## Phase 2 — Challenge

Before designing, stress-test the idea:

- What assumptions is it standing on, and which are unverified?
- What's the simplest thing that could work instead — including "do nothing", dropping a part of the idea, or an existing tool?
- What's the riskiest part, and what breaks if it's wrong? If a check takes minutes, run it now, before designing on top of it.

If the idea isn't worth building or a far simpler path exists, say so directly with reasoning — "don't build it" is a legitimate outcome. If the user proceeds anyway, continue without relitigating.

## Phase 3 — Explore approaches

Open with the problem in two sentences, so a misreading surfaces here; the challenge can go in the same message. Then propose 2–3 genuinely different approaches with trade-offs, the recommended one first and why. Where something existing already solves the problem, make one approach an adaptation of it and name the source. The user picks before you move on.

## Phase 4 — Design

**Put the disputable decisions in front of the user.** A long design with "all good?" at the end gets approved unread, and the choices buried in it come back after implementation. Present the design in short batches. Open each with the 2–4 decisions you made that the user might dispute, each with the best argument for the option you rejected, and ask about exactly those. Tests, edge cases and internals go straight into the doc; mention only the ones that change what the user gets. A batch with nothing to dispute needs no question.

**Show visuals instead of describing them.** For screens and anything else judged by eye, offer something to look at before the technical part: a `preview` sketch in the question for a simple layout, a prototype page (an artifact where available, a local HTML file otherwise) for look and feel. The doc then records what was accepted.

Backtrack freely when something doesn't hold up, including parts already accepted.

## Phase 5 — Capture and hand off

Leave code untouched until the user chooses to start. Stay out of plan mode (no EnterPlanMode): approving a plan there starts the edits at once, and here saving and starting are separate choices.

1. **Settle what is still open.** Ask, in one call, every open question the user can answer now. Only what depends on the work itself or on someone else stays open.
2. **Choose the docs directory.** Brainstorm docs are the user's personal notes, so they stay out of the project unless the project already keeps them there:
   1. the location set in `.claude/brainstorm-rules.md`, if any;
   2. else the project's existing `docs/brainstorms/` — only if that directory already exists;
   3. else `~/docs/brainstorms/`.

   Create directories only under `~/docs/brainstorms/`, at a location set in `brainstorm-rules.md`, or where the user asked.
3. **Write the brainstorm doc** as `<dir>/YYYY-MM-DD-<slug>.md`: problem and constraints, chosen approach and why, rejected alternatives with one-line reasons, the design, open questions.

   **Nothing to build** — the outcome is "don't build it", a cheaper trial first, or an answer to a question: the doc holds the conclusion, the trial if there is one, and when to come back to it. Show its path and stop; write no plan and skip the steps below.
4. **Write the implementation plan** next to it as `<dir>/YYYY-MM-DD-<slug>-plan.md`. Its reader — a fresh session, a subagent, this session after its context was compacted — has no memory of this dialogue, so it must stand on its own:
   - a link to the brainstorm doc and a 2–3 sentence goal
   - context the executor would otherwise have to rediscover: repo/project path, key files and entry points, conventions that matter — real paths, names and commands
   - ordered steps; each names the files it touches, how to do it, how to verify it is done (a command, a test, an observable behavior), and any open question that blocks it
   - acceptance criteria for the whole change
   - out of scope — what was deliberately left out, so the executor doesn't "helpfully" add it
5. **Show both paths and ask** via AskUserQuestion — "Design and plan are saved. What's next?" — saying that corrections to the plan go in Other or in chat; apply them and ask again.
   - **Board and start** — invoke `/kensei-toolkit:board <plan path>`, then begin the first task; this choice is the user's go
   - **Board only** — the same board, and implementation waits for the user's word. The board is an artifact the user follows from any device; answers and acceptance stay in chat
   - **Start here** — implement in this session, following the plan file step by step
   - **Save only** — stop here, and give the launch lines for later, with the plan's absolute path:
     ```
     claude "Implement the plan in /abs/path/to/…-plan.md — read it and the brainstorm doc it links first"
     claude "/kensei-toolkit:board /abs/path/to/…-plan.md"
     ```

   Implementation starts only on an explicit **Start here** or **Board and start**.

## Early exit

If mid-process the user says "enough, just do it" or clearly wants to move on: summarize the decisions so far in a few bullets, write the brainstorm doc and the plan from what's known without further questions (what is unknown goes in as open), and proceed to their requested action. An explicit "just do it" counts as **Start here**; "enough" alone does not — save and ask what's next.

## Language

Use the language the user writes in for everything they read: the dialogue, AskUserQuestion questions and options, the brainstorm doc and the plan file. Translate this skill's own wording too, option names like **Start here** included.
