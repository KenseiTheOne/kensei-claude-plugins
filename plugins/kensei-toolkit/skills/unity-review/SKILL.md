---
name: unity-review
description: Unity-specialist code review of a change — read-only reviewers look through Unity lenses (performance, memory and lifecycle, Unity architecture, platform) checked against the project's real platforms and packages, a fresh agent tries to refute every finding, and the confirmed ones are reported by severity with file:line and a failure scenario. Modes — quick, perf, arch, full. Scope — uncommitted work with untracked files, given paths, or a ref or range. Use when the user asks for a Unity review — "unity review", "review this for performance", «юнити-ревью», «проверь на перф», «ревью по юнити». Generic bug-hunting and code style belong to /code-review; inside a project with its own review skill (such as pw-review), that skill is the main review and this one adds the Unity lenses it lacks.
argument-hint: "[quick|perf|arch|full] [paths | ref | a..b] [focus]"
---

# unity-review — Unity lenses on a change

How to run a review is yours to decide. This skill adds the two things a general review misses:

- **the Unity lenses** in `lenses.md`: what a Unity specialist looks for and a generic reviewer
  does not (frame cost, object and asset lifetime, serialization and engine semantics, platform
  limits), with severities calibrated to the target platforms;
- **a refutation pass**: a fresh agent tries to disprove every finding before it is reported.

Generic bugs, naming and style are `/code-review`'s job. The whole skill is read-only: it
reports, and fixing is a separate request. Talk to the user in their language.

## Arguments

`$ARGUMENTS` (or the request in words) may hold a mode, a scope and a focus, in any order.

| Mode | Lenses |
|---|---|
| `quick` | all four in one reviewer, Critical and Warning only |
| `perf` | Performance, Memory & lifecycle («проверь на перф», «по памяти», GC) |
| `arch` | Unity architecture, Platform |
| `full` | all four, Suggestions too |

No mode given: `quick` for up to ~15 files, `full` for more. Say which one ran, and don't ask.
Unity problems cut across lenses (a repeated Addressables load is memory, architecture and
platform at once), so split reviewers by **groups of files, never by lens**: one reviewer for
up to ~15 files, one more per further ~15. Every reviewer looks through all the mode's lenses.
More than ~60 files: tell the user the count and the largest directories, and offer to narrow
the scope before spending the agents.
Scope: paths, a ref (the branch's work since `merge-base` plus uncommitted), or a range.
Without one, it is the uncommitted work plus untracked files; on a clean tree, the branch's work
against the default branch. Anything else is a focus for the reviewers.

## A project review skill comes first

When the repository has its own review skill (`.claude/skills/*review*/SKILL.md`, such as
PerfectWar's `pw-review`) and the user did not type `/unity-review` themselves:

- a general review goes to that skill;
- a request for a lens it lacks (performance, memory, platform) runs only those lenses here. Say
  in one line that `<name>` is the main review and this run adds only those lenses.

Project domain categories ("lifecycle NFE") do not count as Memory & lifecycle, which is about
Unity object and asset lifetime, GC and leaked handles.

## Project facts

Reviewers judge against what the project really uses, so read these once (paths under the
Unity project root, the folder with `Assets/` and `ProjectSettings/`) and pass them on as one
line. Write "Unknown" for anything not found.

- **Unity version and render pipeline**: `ProjectVersion.txt` and `Packages/manifest.json`.
- **Target platforms and scripting backend**: build profiles under `Assets/`, and the
  per-platform `scriptingBackend` map in `ProjectSettings.asset` (1 = IL2CPP). Default
  platform fields (`AndroidMinSdkVersion` and the like) prove nothing.
- **Domain reload**: `m_EnterPlayModeOptions` in `EditorSettings.asset`. An odd value means
  reload is off; before Unity 6 this also needs `m_EnterPlayModeOptionsEnabled: 1`.
- **Packages in use**: Entities, Burst, Jobs, Addressables, Input System, UI Toolkit, UniTask, a
  DI container. Burst and Jobs count only when an `.asmdef` references them or the code uses
  them. A scope file inherits that from its nearest `.asmdef`.
- **Managed stripping level**: `managedStrippingLevel` per platform in `ProjectSettings.asset`
  (absent: the platform default). Whether reflection by name breaks on IL2CPP depends on it.
- **SRP Batcher**: `m_UseSRPBatcher` in the URP / HDRP pipeline asset. Whether per-object
  materials or a `MaterialPropertyBlock` cost batching depends on it.

Example: `Unity 6000.3.13f1 | URP, SRP Batcher on | Android (IL2CPP, stripping Minimal) | domain reload off | Entities, Burst, UI Toolkit`.

Review `.cs`, `.asmdef`, UI Toolkit and shader files. Read `.prefab`, `.unity`, `.asset` and
`.meta` only for serialized references: a renamed field or deleted script breaks assets outside
the change, so reviewers grep all of `Assets/` for the affected GUIDs and field names. No Unity
project in scope: say so, suggest `/code-review`, and stop.

## Reviewers and refutation

Spawn the reviewers in parallel (`general-purpose`, effort `xhigh`). Each gets the facts line,
its file list, how to get the diff, the focus, the mode's lens names, and this frame, kept
verbatim, because that agent type can write:

```
You are a senior Unity engineer reviewing one change through the lens(es): <lenses>.
Read the severity section, "Not findings" and your lens section(s) in <skill dir>/lenses.md
first.

You are read-only. The tools you may call are exactly these:
- Read, Grep, Glob, and ToolSearch only to load the Unity MCP tools below;
- Bash for read-only commands only: git diff (without --output), git log, git show,
  git ls-files, git rev-parse, git merge-base, git grep, git blame, git status, git cat-file,
  and grep, find (without -delete or -exec), ls, cat, head, tail, wc, sed -n;
- Unity MCP tools (mcp__<server>__<name>) whose <name> starts with get_, find_, list_ or
  read_, plus ping and status.
Never open scenes, run menu items, save, compile or enter play mode — say what such a tool
would have shown instead.

Review the changed lines, and read whatever else you need to judge them: callers, overrides,
the systems that schedule this code, related prefabs and UXML. Check a claim about how Unity or
a package behaves against its source in <unity root>/Library/PackageCache/<package>@*/ when it
is there, not from memory.

A finding is about code the change adds or modifies, or existing code whose behaviour it
breaks. Check what the project actually uses before a finding that depends on it; never suggest
adopting a technology it does not use. At most 15 findings, most severe first, each with:
severity, lens, path:line (from the repository root), problem, a concrete failure scenario
(what the player or developer sees, on which platform, at what scale), and the smallest fix.
No location or no concrete scenario — not a finding. Nothing qualifies — say "No findings" and
what you checked.
```

Merge the findings and drop duplicates (same location and cause; keep the more specific
scenario and note both lenses). Then spawn one fresh agent (effort `xhigh`) with the facts
line, the file lists and every finding, and this task, prefixed with the read-only part of the
frame above ("You are read-only. …" through "… would have shown instead.") verbatim:

```
Try to refute each finding. Read the severity section and "Not findings" in
<skill dir>/lenses.md first. Open the code at the cited location and around it, follow callers
and the project facts it relies on, and check engine or package behaviour against
Library/PackageCache when it is there. A finding is refuted when the cited line does not do what
it claims, the failure scenario cannot happen (the path is not hot, the event is unsubscribed
elsewhere, the platform is not a target, the package is not used), or the issue predates the
change and the change does not make it worse.
For each finding answer confirmed | refuted | uncertain, with one line of evidence (path:line),
and set its severity by the scale in lenses.md. A refuted part of a finding does not lower the
part that is confirmed: drop the false claim and rate what remains.
Then check the fixes against each other: a fix that relies on code another finding shows to be
broken (use a counter the other finding says is never reset), or two fixes that contradict each
other. Report each such pair.
```

Keep confirmed findings, list uncertain ones separately, drop refuted ones (count them), and
amend the fixes the verifier paired.

## Report

In the chat, no score:

1. The mode, the scope, the file count and the facts line.
2. Confirmed findings by **Critical**, **Warning** and **Suggestion**, each with `path:line`,
   lens, problem, scenario and fix.
3. **Unconfirmed**: the uncertain ones, with the verifier's doubt.
4. One line: how many were refuted, which lenses ran, and that generic bugs were not reviewed.

Nothing survived: say the change looks clean through these lenses and name what was checked.
Offer to fix specific findings; change nothing until asked.
