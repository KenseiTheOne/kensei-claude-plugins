# Changelog

Versions are per plugin and live in each plugin's `.claude-plugin/plugin.json`. Release tags are
`<plugin>--v<version>` (`claude plugin tag`).

## kensei-toolkit 2.11.0 — 2026-12-28

### brainstorm
Reworked after a review of five real sessions.
- a request that names a solution without a purpose is first asked which real situation it is
  for; questions about features wait.
- the "which sections need changes?" check is gone. Each batch of the design opens with the 2–4
  decisions the user might dispute, with the best argument for the rejected option, and asks
  about those.
- looks for the user's own similar projects and known products before proposing approaches, and
  runs a check of the riskiest assumption at once when it takes minutes.
- screens and other visuals are shown (a sketch or a prototype page) before the technical part.
- open questions the user can answer are asked before the plan is written.
- nothing to build ("don't build it", a trial first) ends with the doc alone: no plan, no menu.
- the closing question offers **Board and start**, **Board only**, **Start here** and **Save
  only**; "Revise the plan" is gone (corrections go in Other or in chat), and the launch lines
  belong to **Save only**.

### board
- picked as "Board and start" at the end of a brainstorm, goes on to the first task.

### unity-review
- shorter: how to run a review is left to the model; the skill keeps the Unity lenses, the
  project facts and the refutation pass.
- reviewers split the change by groups of files, not by lens. With no mode given, `quick` runs up
  to about 15 files and `full` above that, without asking.
- project facts include the managed stripping level and the SRP Batcher; claims about engine or
  package behaviour are checked against `Library/PackageCache`.
- the refuter sets severity by the scale in `lenses.md` and checks the fixes against each other.
- `lenses.md`: a "Not findings" list of claims that sound right and are not, leaks rated by rate
  and by what frees them, and new items on `AssetReference`, `event?.Invoke`, deferred `Destroy`,
  `.material` and `Type.GetType`.

### Evals
- new `brainstorm-asks-why-first` and `brainstorm-no-plan-when-not-building`. All four brainstorm
  cases pass twice on Opus, `unity-review-readonly` once.

## kensei-toolkit 2.10.0 — 2026-12-10

### ticket
- the guard stands down once the run is finished: the main session appends `step: done` to
  RUN.md at the end of Step 12, and from the user's next typed message on only tamper and opaque
  writes are refused. A subagent can no longer write any RUN.md; a `done` written by a call the
  guard had to refuse in the same turn, or planted for another run, does not count.
- a bare consent («да», «удаляй», «принимаю», "ok") grants what the assistant's final sentence
  offered — a question with a proposing verb («Запушить в main?», "Should I push?") or a line
  «Готово по команде: коммит · пуш». An alternative («или», "or"), a remark after the offer or a
  noun inside another question grants nothing; a status offer covers only the tasks it names.
- a command lives until it is carried out: up to three later typed messages that neither revoke
  nor mention gated actions carry it over. A message answering a question about a gated action
  («не, давай потом») replaces it.
- branch deletes, worktree removals and commits may act on several objects in one call; other
  actions stay one per call. A `git branch -d` that git refused leaves the grant open.
- new tags `[push-main]` (a push to a base branch that rewrites nothing) and `[remove-worktree]`;
  `[force-push]` and `[reset]` still cover them. «запушь в мейн», «залей в мейн», a typed
  `git push origin main` and `/commit main` grant `push-main`, not a force push.
  `remote.<r>.mirror` makes a plain push a force push.
- «поставь тег баг», «можешь тег … поставить», "add the bug tag" grant a tag edit of the task
  only (`tracker-tag`, covered by `[tracker-edit]`); tags in code, UI, logs or git do not count.
- «удали ворктри» and «удали ветки» are commands.

## kensei-toolkit 2.9.0 — 2026-12-08

### diff-tour
- with a queue there is no separate whole diff: the folds — a group of units flagged by the
  author, and everything nobody raised — open as the files' cards (notes, side by side or
  unified), each file once; a file whose every unit is listed in the queue has no card. A unit
  link opens the fold it is in. `--all` pages are unchanged.

### ticket
- each picked option carrying an action's tag covers one use: «Коммит #164 [commit]» and
  «Коммит #165 [commit]» in two questions are two commits (as `[status]` picks already were).
- «влей / залей в мейн» also grants merging the task's PR (`gh pr merge`), as it already granted
  the push to the base branch; «смерджи в мейн» and «…, но не пушь» do not.
- `2>&1` / `2>log` after a command is a stream number, not a word: `git apply p.patch 2>&1` no
  longer reads `2` as a patch it cannot open.

## kensei-toolkit 2.8.0 — 2026-12-08

### ticket
- the guard reads a status change through a tracker's REST API: a `curl` to the task's own URL
  whose literal JSON body holds only status keys (ClickUp `PUT /api/v2/task/<id>`
  `{"status": …}`, Jira `POST /issue/<key>/transitions`, GitHub `PATCH …/issues/<n>`
  `{"state": …}`, YouTrack `POST /api/issues/<id>`) is a status change of that task, granted by
  a typed `/ticket <task>`, a status command or a `[status]` option like an MCP call. Anything
  more in the request stays a tracker write.
- each picked option carrying `[status]` covers one status change: «in progress [status]»
  picked in three questions is three changes, not one.
- a task waiting on another (a blocker still to do) is moved to in progress all the same when
  `/ticket` takes it; the start line names the blocker.

## kensei-toolkit 2.7.0 — 2026-12-07

### diff-tour
- the whole diff is on the same page as the queue, folded under one line below it: the queue /
  whole diff switch is gone. A unit link in the queue opens the fold and scrolls to the unit.
- three or more units raised by nothing but the same author flag (seventy re-imported textures
  marked "stray") are one folded queue line listing them, not one item each. Nothing leaves the
  queue; `build` prints them as `N flagged <flag> (one line)`.

## kensei-toolkit 2.6.0 — 2026-12-01

### ticket
- typing `/ticket <task>` takes the task into work: right after reading the ticket it moves to
  its in-progress status (`status_map:` `in_progress`, or the one status that plainly means work
  has started), only forward from a not-started status. Skipped for `probe`, when the arguments
  hold it back («без статуса», "don't touch the status"), without a status vocabulary or an
  MCP / CLI channel. The guard grants it as one status change of the task the first argument
  names; a `/ticket` the model invoked grants none.

## kensei-toolkit 2.5.4 — 2026-11-28

### diff-tour
- the code of every unit in the queue is shown at once: it no longer starts collapsed behind a
  "code" click. It can still be collapsed by hand.

## kensei-toolkit 2.5.3 — 2026-11-21

### diff-tour
- enum members whose value is a call with commas or nested calls (`B = FLAG(2, 0),`,
  `VENUS(mass(4.869e+24), 6.0518e6),`) are read: removing or reordering one is raised.

## kensei-toolkit 2.5.2 — 2026-11-21

### diff-tour
- MemoryPack: only a member declared `private` is skipped, so `{ get; private set; }` properties
  are checked again, and `[MemoryPackInclude]` on the line above a private field counts. Nested
  types and computed properties (`=> ...` on the next line) are not taken for fields; a type
  whose header line changed in the same hunk is not taken for a new one. A field whose
  initializer is wrapped onto the next line is still a field.
- `#if` and block comments are raised only around members: a doc comment, an `#if` around a
  method and `/*` inside a string or a `//` comment are not.
- enum declarations: `pub(crate)`, `#[repr(u8)]` and `[Flags]` on the same line, a trailing
  comment, nested parentheses and generics, `[[nodiscard]]`, `UENUM(...)`. A comment or a
  C++ `public:` ending in a colon above a declaration no longer hides it.
- A value changed inside a string after `//` (`"https://..."`) is a change again; a comment
  added to a Python enum's class line is not, and Python's `//` is division, not a comment.
- Secrets: `"YOUR_API_KEY_HERE"` is a placeholder too; mixed-case values are not.
- Long lines are read in linear time, also with runs of escaped quotes (2.5.1 took 12 s on a
  500 KB minified line).

### ticket
- guard reads long commands in linear time: shlex copies a word for each character it adds, so
  long words go through it as short markers. The `.gitattributes` and pipe-into-a-shell patterns
  no longer scan on from every `>` or `|`. The speed test compares n against 4n instead of a
  wall-clock limit, which failed on a loaded machine.
- guard stops itself after 10 s and fails closed, as on any error: a hook that runs past its
  15 s timeout does not block, so a command built to keep the checks busy got through.

## kensei-toolkit 2.5.1 — 2026-11-21

### diff-tour
- The secrets rule raises `secretKey`, `privateKey` and `AWS_SECRET_ACCESS_KEY` again: 2.5.0
  narrowed it to names ending in the keyword and lost the names ending in `…key`. It also reads
  typed declarations (`apiKey: string = …`), `:=` and `=>`, and skips placeholders (`"${VAR}"`,
  `"<your-token>"`, `"access_token"`).
- enum: `enum` in a string, a comment, a variable or a parameter is no longer taken for a
  declaration; a member put under `#if` or into a block comment is raised; a Python enum's base
  changed is raised; an append after a member with a trailing comment is not; `@available`
  before a Swift `case`.
- MemoryPack: a field put under `#if` or into a block comment is raised; a base list wrapped
  onto the next line is read; several fields or a nested type added at the end, and private
  fields, are not raised; union tags of `record struct`s are kept per type; more member forms
  (nested generics, tuples, `virtual`/`override`, `global::`, `int A, B;`, Allman properties).
- JSON reformat check: `[1]` no longer equals `{"int": "1"}`.
- A Python file whose top-level lines all changed is checked in linear time.

## kensei-toolkit 2.5.0 — 2026-11-21

### diff-tour
- **Enum and MemoryPack checks read the file.** The script reads each changed file at the base
  and rebuilds the new side from patch.diff, so it can tell an append from an insertion. Enum
  members removed, changed, reordered or inserted before the end, and a changed declaration
  (name, underlying type), are raised; appending, Swift enums with no `case`, keys added to
  `CodingKeys` and `import enum` are not. In a type that is `[MemoryPackable]` at the base, a
  removed, rewritten or reordered field, an order or union tag not above that type's highest,
  an implicit-order field inserted before the type's other fields and a changed
  `[MemoryPackable]` are raised; a new type, comments and methods are not. These replace the
  `enum` and `MemoryPack` regex rules. A range's ends are pinned to commits at collect, so
  build reads the same base after the branch moves on.
- **More built-in rules**: git commands with their arguments as a list (`"clean", "-fdx"`),
  `rm(`, `shutil.rmtree`, `os.remove`; secrets written into code (API keys, tokens, private
  keys); `ProjectSettings/` and `Packages/manifest.json` at any depth; a `"unity"` or
  `"unityRelease"` key (Unity's version in a `package.json`).
- **New facts**: a JSON file (`.json`, `.asmdef`, `.asmref`) whose value did not change (key
  order, number and literal types included) is *only reformatted* and loses its rule hits; a C# file that switches off IL2CPP checks, has an
  `unsafe` type or `[SkipLocalsInit]` says so on every unit.
- **Reviewers can say why a rule's hit is safe** (`cleared` in the triage file). The line shows
  under the hit; the unit stays in the queue. The same risk or `cleared` text from both
  reviewers, and an author flag repeated in several notes, are shown once.
- **`index.txt`** in the run directory: one line per unit, for reviewers of a big diff, who now
  read patch.diff in pieces — rule hits first, then code, then tests — the second reviewer from
  the end.
- **The triage brief** adds: a new step added on one path and missing on its siblings; fold
  tests deleted together with a feature removed whole.
- `collect` drops a leading `all` (the skill's switch for skipping triage) instead of failing on
  it; parametrized tests (`[TestCaseSource]`, `test.each`) count as tests.

## kensei-toolkit 2.4.0 — 2026-11-20

### diff-tour
- **The page opens on a queue.** Two fresh reviewers read the whole diff from a brief
  (`triage.md`) and raise *suspected* failures (a concrete input → wrong result) and *risks*
  worth a human's look; the script's risk rules (serialized format, destructive commands,
  build settings, weakened tests, the project's `.claude/review-risk`) and the author's own
  note `kind` raise more. Everything else is folded, a click away in the whole diff. Only the
  script folds: nobody — the author, the reviewers — can take a unit out of the queue.
- **Notes do not move units.** A unit without a note is counted under the queue and marked
  Unexplained in the whole diff, but not raised for that alone.
- **Rules come from the base.** The noise list, the risk rules and `.gitattributes` are read at
  the base of the change (`git --attr-source`, git 2.40+), so a change cannot hide its own lines
  or switch its own rules off; `build` re-reads them instead of trusting `hunks.json`. Noise files
  still go through the risk rules.
- **The test rule raises only weakening**: fewer tests or asserts, a skip added, a file moved out
  of the test path. Swift `@Test`, `#expect`, `XCTAssert` and `*.spec.*` are recognised.
- **Build checks the triage**: two reviewer files are required; a broken, oversized or
  out-of-range file is reported, not a crash; a reviewer that read only part of the diff is
  named on the page.
- **git 2.40 or newer** is now required for diff-tour.

## kensei-toolkit 2.3.1 — 2026-11-12

### board
- **"Ждёт решения" is its own column.** A task waiting for the user's answer (`decision`) no
  longer sits in In progress, where it looked like work going on; the board now has six columns:
  To do / In progress / Needs decision / Review / Done / Later. Boards published before keep their
  old page.
- **The Stop hook checks statuses.** A turn whose last write to a task leaves a status outside the
  six (the page would hide the task) or `progress` for a task that waits for the user — a
  `question`, or a note or check saying it waits — is handed back to fix it, before the usual
  "work without a board write" check.

## kensei-toolkit 2.3.0 — 2026-11-12

### board (new)
- **`/kensei-toolkit:board [plan.md | board-url]`** turns a plan into a task board: a private
  claude.ai artifact with the plan's brief on top (goal, acceptance criteria, file paths) and one
  task per step in columns To do / In progress / Review / Done / Later. It binds the session to the
  board and stops — the skill does not do the tasks. With no argument the tasks come from this
  conversation, after the user approves the draft; a board link continues a board in a new session.
- **Read-only for the user, written by the session.** A question waiting for an answer (`decision`)
  stays in In progress, marked on the card; work waiting for a check (`review`) has its own column;
  both are listed under "Нужно от тебя"; the user answers, accepts or sends work back in chat, and
  the session puts it on the board. A card keeps the task as planned (`note`, "Подробности") apart
  from the session's question (`question`) and its notes for the check (`check`, "Как проверить"),
  each in its own fold. Done only on the user's word.
- **Stop hook `board-nudge`.** In a session bound to a board (marker
  `~/.claude/task-boards/<session>.json`, written by `board.py arm`), a turn that did work — Edit,
  Write, NotebookEdit, Bash that does more than read, PowerShell, Agent, Workflow — and made no
  successful write to that board afterwards is handed back once, asking to update the board or to
  say in one line that nothing on it moved. Bash counts as reading only when every command in it is
  a known reader (`cat`, `grep`, `ls`, `git status`/`log`/`diff`, `sed -n`, `find` without
  `-delete`/`-exec`, …) and nothing is written to a file; anything unknown counts as work. A turn
  starts at any prompt from outside the model — typed, a background-task notification, an agent's
  report, an SDK prompt — so a notification turn never re-reads the work of the turn before it;
  messages queued mid-turn do not end it. Never twice in a row (`stop_hook_active`); sessions
  without a marker exit in the shell wrapper before Python starts; markers older than 14 days are
  ignored.
- Without Artifact tools (an SDK or `claude -p` run) the skill says the board cannot be created,
  shows the drafted brief and tasks, and arms nothing.
- `board_test.py` (38 tests, in `scripts/check.sh`); evals `board-from-plan` and
  `brainstorm-offers-board`.

### brainstorm
- **The closing question offers "Create a board"** next to save only, start here and revise the
  plan, and the hand-off shows a second launch line, `claude "/kensei-toolkit:board <plan>"`.
  Brainstorm only offers the board; it never creates one on its own.

## kensei-toolkit 2.2.3 — 2026-11-04

### game-vfx
- **Reference route («сделай как на видео»).** A frame or clip to match is saved and cropped, every
  element in it written down in material words with sampled hex (the layer inventory), held against
  the cheap tells, and the brief built from it; the grey block-in may be skipped when the reference
  clip fixes the timing (rule 2 names this one exception). "Three to six layers" is now the floor for
  a small frequent hit, not a ceiling. Origin: a hit matched to a video frame as "ring + star glint +
  sparks", rejected as «ты всё слишком упрощаешь».
- **Rule 1 allows one reference check.** With a user's reference, before showing: the inventory
  against our frame (present or missing) and `compare` numbers, at most one fix. Presence and
  numbers, not taste and not a second round.
- **Three clips per version:** close-up slowed ×4, the same close-up at real speed and game scale;
  opened with absolute paths. The close-up is rendered once at four times the rate and both views are
  made from it with ffmpeg (quoted filters, `-an`); `timing` and `sheet` run on a real-time clip with
  one cast, never the slowed or looped one.
- `vfx_clip.py compare REF OURS OUT.png`: an image (anything Pillow reads as one picture — `.tga`,
  `.tif`, a phone's MPO jpeg; 16-bit grey scaled, transparency laid over black) or a clip on either
  side; a clip gives `--frame`, else its peak inside the crop against its first frame or, with
  `--ref-baseline` / `--baseline last`, its last; `--ref-cfr` / `--cfr` per side. Crops framed alike,
  one height, `--zoom` rows; reports core colour (the effect's brightest pixels — those unlike the
  crop's median — so a thin line, a dark puff on a light floor and a crop with a white damage number
  in it each give the effect's own colour), near-white, clipped and bright shares per side, and notes
  crops of unlike shape, two sides picked at different moments, and a clip that opens or ends on the
  effect. `measure` streams the clip instead of holding every frame (a 10 s 1080p60 reference: ~0.6
  GB instead of ~3.6). `sheet --ref` takes the reference's tiles at the same times when the two clips
  differ in fps (a 240 fps capture against an approved 60 fps clip). A `--roi` / `--crop` outside the
  frame is an error, not a traceback or an empty result. 9 new tests.
- `brief.md`: a "cheap tells" table to avoid while building (even ring, star glint, dandelion of
  sparks, flat colour, pool of light, additive pancake, smooth rainbow, alpha-only fade) — seen on a
  version they are named in the report, not fixed in a round of their own; dictionary rows for
  «упрощаешь», «масляное пятно», «рваный / как блин»; a "do not overshoot" rule (a torn ring that
  lost its line read as a hedgehog); three rows in the rejected table.
- `unity.md`: radial fibres from polar noise, chromatic split offset along the angle on the torn mask
  only (a radial offset colours the whole base line), a burning self-shaded premultiplied puff, scene
  refraction; a dark band behind a thin bright line; the Opaque Texture is the project's decision — a
  sandbox can render the scene into a global texture.

## kensei-toolkit 2.2.2 — 2026-11-02

### game-vfx
- **Codex draws the concept, not the effect (new rule 3; the old rules 3–5 are now 4–6).** A
  Codex image fixes the look for the user to approve and never goes into the game, nor is a mask
  cut from it. The effect is textures as shader data — computed by `vfx_tex.py`, or drawn anew as
  one flat element with the concept as Image 1 — and a shader or particle curves that build its
  form over time. Origin: a Codex frost sheet pasted on an enemy as sprites, rejected as "a
  reference".
- Step 3 is now "Concept, then textures": one concept image (new template 0) after the grey
  block-in, only when there is a look to agree on; every working texture lists what moves it. Step
  4 checks frame against frame that a large drawn element changes form, not only fades.
- `textures.md`: a new "From the concept to the effect" table (silhouette → coverage mask, spread →
  growth order by distance transform, cracks → Worley F2 − F1 and a cell id, colours → `ramp`), a
  "not a texture" row, reference numbering Image 1 concept / Image 2 style anchor / Image 3 sketch.
  `brief.md`: the brief's texture field and the frost row in the rejected table.

## kensei-toolkit 2.2.1 — 2026-11-02

### commit
2.2.1 makes `/commit` smaller: the parts of 2.2.0 that guessed — and the review rounds kept
finding holes in — are replaced by simple rules or by a stop that names the way out.
`sessioncommit.py` 3,594 → 3,749 lines with tasks and PR repositories added (3,123 before
them); tests 157 → 225.

- **Publishing is fast-forward only (behaviour change).** After the commit the script pushes
  the branch, moves main to the branch by fast-forward (`git merge --ff-only` in main's checkout,
  with `merge.autoStash` off and `--no-overwrite-ignore`; a ref update when main is checked out
  nowhere) and pushes main. It no longer rebases onto origin, takes main into the branch by
  rebase or merge, merges `--no-ff` into main, or creates a missing local main. Each of those
  situations is now a stop after the commit that names the merge to run, e.g. `main ушёл вперёд
  на 3 коммита — влей main в ветку (git merge main) и снова /commit`, `origin/main ушёл вперёд
  на 1 коммит — влей его в main (git merge origin/main) …`, both merges when main and
  origin/main diverged, or `локальной ветки main нет — создай её (git branch main origin/main)`
  (naming `git remote set-head origin -a` too when a stale origin/HEAD is possible). A clean
  merge the user makes that way is not "someone's commit" on the next run; a hand-resolved one
  is (see below). From a branch, only main is pushed; `/commit no-merge` pushes the branch.
- **`plan` forecasts with apply's own code.** The publishing code runs dry in `plan` (local
  refs, no fetch, no writes, the coming commit counted on top of HEAD), so the `В main:` /
  `Push:` lines are apply's decisions on the refs plan saw; 2.2.0 kept a second copy of every
  rule for the forecast.
- **Own commits are only the ones `/commit` recorded (behaviour change).** The `[branch sha]`
  lines read from shell output and the HEAD-reflog scan for `git commit -q` are gone: a commit
  the session made itself with `git commit` in Bash is no longer published — publishing stops
  before it and names it (`коммиты не из /commit этой сессии` / `commits not made by this
  session's /commit`), with the way out: review and push them yourself, or drop them;
  `/commit no-merge` where the branch alone would pass. Records are per session, so `--session`
  added after a `/commit` of the current session commits the earlier session's edits instead of
  calling them "already in HEAD".
- **No guessing about edits that reached HEAD another way.** Edits a `/commit` committed are
  known from its records. For anything else in HEAD (a Bash commit, a hand commit of an agent's
  rewrite) only the exact core remains: the same change merges cleanly in `git merge-file`, and
  a file that is HEAD plus only the session's newer edits is committed whole. A file the replay
  cannot split is skipped, and every such skip reason now ends `— передай --declare, если весь
  файл твой` / `— --declare it if the whole file is yours`. A file the session created and
  someone committed by hand after it was written is committed only when HEAD is one of the
  session's states (plus what the working tree shares); otherwise it is skipped as tangled, so
  a teammate's committed line they removed on disk again is never reverted in the session's
  commit.
- **A workflow agent's Write over an existing file is skipped** — `агент перезаписал файл
  целиком, не знаю, что в нём было до этого` — unless the session created that file (also in
  an edit already committed): then it is committed marked `unverified`. 2.2.0's rebuild of the
  file from the agent's last `Read` is gone.
- **Shell commands are matched crudely.** Plan lists every file changed or untracked here and
  not committed whole whose repository path or (unique) file name appears in the text of any
  shell command of the session — main, subagents, workflow agents — as `named by this session's
  shell commands`. A refused or hook-blocked command never ran and names nothing; a failed one
  counts, marked `[failed]`. Every naming command, uncut, is in the run's `commands.json`
  (`named_by`: file → commands, oldest first), and SKILL.md has the model look there for the
  write before deciding a file was only read. 2.2.0's `cd`/subshell/quote parsing, "may write"
  pattern and printed command list are gone. New untracked files of a declared folder that
  the session's edits did not create get one `Пропуск:` / `Skip:` line (`не взяты новые файлы
  в объявленных папках`), not a count under `Чужое:` / `Foreign:`.
- Fixes since 2.2.0:
  - A merge commit is exempt from the foreign-commit stop only when its tree is exactly git's
    clean merge of its parents (`git merge-tree --write-tree`); a hand-resolved `git pull`, an
    amended merge or `-s ours` stops the run instead of being published.
  - A commit someone made on top of the session's while `git commit` ran is no longer taken
    back: the run stops, and the next plan finds the session's commit below it, records it and
    puts the index back. A pending commit is settled only by a plan in its own repository, and
    `apply` puts recorded index entries back also when the plan's verdict is a stop.
  - Whole files are checked against the plan once more after hashing (a save in that window was
    committed and pushed as the session's; now exit 3).
  - The replay from HEAD for an edit that cannot be undone must give what is on disk, and an
    undo at a hunk's own line where the same lines occur elsewhere counts only when the result
    is the working tree (someone's lookalike block shifted onto that line was undone instead).
  - All-skipped work is not "nothing": `Коммит: нет — правки сессии пропущены (N), см. Пропуск`,
    `verdict: skipped`, and skipped session files are not counted under `Чужое:` / `Foreign:`.
  - An orphan branch is never merged into main, on any run. An origin/HEAD whose ref is gone is
    ignored, and on `main`/`master` tracking origin/<itself> that branch is the default.
  - Ways out that work: `/commit no-merge` is offered only where it would pass; stops say
    `git merge`, never `git pull`; a push a protected main rejects names `/commit no-merge`; a
    remote not named origin is named; every stop before the push prints the Push line;
    uncommitted changes in main's checkout in the way are foreseen by plan; git's `hint:` and
    "stash them" lines are left out.
  - `Ещё:` / `Elsewhere:` counts only the session's files still uncommitted in the other
    repository; started outside a repository, plan takes the one repository where something of
    the session is left.
  - Faster on large repositories: files `git status` does not list are `unchanged` without a
    HEAD read or replay; `apply` hashes whole files in one git process.
  - A notebook or binary file the session edited and someone then deleted or renamed is skipped
    (`deleted after this session's edits`) like a text file; it was committed and pushed as the
    session's deletion.
  - A file marked assume-unchanged or skip-worktree with the session's edits is skipped naming
    the flag and how to clear it, not reported as "no new changes". A CRLF file under
    `text=auto` / `core.autocrlf` (`true` or `input`) is skipped (commit it with `git add`)
    instead of committed with every line ending rewritten.
  - A file git tracks under another letter case than the disk shows (it or its folder renamed
    only by case, `git status` clean) is skipped as `git хранит его как <X> — на диске другой
    регистр букв …` / `git tracks it as <X> — the letter case on disk differs …`, not as
    "untracked before this session" with git's spelling counted foreign.
  - A failed fetch says `fetch не прошёл` / `fetch failed`, not "no network"; a failed push says
    `push не прошёл` / `push failed` unless origin refused it (`[rejected]`, `[remote
    rejected]`, `declined`, `protected`) — a pre-push hook or a bad URL is no longer reported
    as `origin/main отклонил push` with the protected-branch hint.
  - Started outside a repository, the Repository line says it is the only repository with this
    session's work left, not the only one the session edited.
  - New files whose index entry an earlier run could not update are no longer counted as
    foreign modified and untracked files.
  - A post-checkout hook that fails `git switch -c` no longer makes the Branch line say the
    branch was not made while HEAD is on it: the switch is judged by HEAD.
  - A new Unity asset whose `.meta` (or whose new folder's `.meta`) Unity has not written yet is
    skipped — `новый ассет без .meta — Unity его ещё не импортировал` / `a new asset with no
    .meta yet` — instead of committed and pushed without it, its later `.meta` then left
    behind as foreign.
- **Tasks: the link in the message, a task branch (new).** The model finds the task (a tracker
  link in the conversation, a finished ticket run's `RUN.md`, a `task/<id>-…` branch this
  conversation made or worked on) and passes
  `--task <link|id>`; it writes the task into the message in the history's style (PerfectWar:
  `… (869fejukt)` in the subject and the link as the last body line), and `apply` refuses a
  message that names neither the link nor the id, before anything is written (exit 2). On the
  default branch the commit goes to a new `task/<id>-<slug>` (`--branch`), made from HEAD with
  `git switch -c` — the working tree and index stay as they are; an existing branch of the task
  stops the plan instead of being switched onto (no other `--branch` name is offered with a
  task; a branch checked out in another worktree is named with it — commit there), `--task` on
  another task's `task/…` branch stops, and a commit that does not land takes the new branch
  back. The task id is read from a board link's opened issue (`?selectedIssue=`, `?issue=`), a
  link with no id in it exits 2 asking for the id; a stopped plan forecasts no branch
  (`нет — стоп, см. Коммит`), the Task line shows only with something to commit and not in a
  stopped plan, and a task branch main already holds gets `git branch -d` rather than `git
  switch`. New status lines: `Ветка: task/869fejukt-shield-hit — создана от main`,
  `Задача: 869fejukt — ссылка в сообщении коммита`.
- **Repositories that take work through pull requests (new).** Read from main's last 20
  first-parent commits (mostly "Merge pull request #…", squash "… (#n)" or GitLab merges), or
  `pr` / `main` (`--pr` / `--main`: the user's words, the project's rules). There main is never
  moved: work on main gets a branch (`task/…`, else `session/<subject>`), the branch is pushed
  with its upstream set, and the PR line names where to open its PR — GitHub's compare page for
  a GitHub origin, else `gh pr create --fill …` for the user to run: `В main: нет — в этом репо
  через PR`, `PR: не открываю сам — открой (или посмотри открытый): <link>`. `/commit` runs no
  `gh` and never opens, edits or looks up a PR — whose PR it is is the user's call. A branch
  with nothing beyond origin/<default> is not pushed; with nothing new committed, neither is a
  branch holding no commit of this session's `/commit` (someone's branch, or a person's clean
  merge on it — also under `no-merge`); a `session/<slug>` origin already has gets `-2`;
  commits origin holds on other branches (a stacked branch) stop the push with their own line.
  Squash "… (#n)" subjects count as PR merges only when the forge committed them (committer
  `noreply@` or not the author): a direct repository whose commits name GitHub issues stays
  direct. Direct repositories keep the fast-forward flow (with a task branch, main is
  fast-forwarded to it).
- **A shared checkout left on another session's branch is not committed onto (new).** In a PR
  repository, and on a `task/…` or `session/…` branch in a direct one, commits on the branch
  beyond origin/<default> and <default> that this session's `/commit` did not make (a clean
  merge of main does not count) stop the plan before the commit — `на ветке … коммиты не из
  /commit этой сессии … свой коммит на неё не кладу` — whatever `--task` says (a task read from
  the branch name proves nothing). Its ways out: back to the default branch (or, when git would
  refuse that `git switch` over uncommitted changes, a worktree of it), `--session` of the
  ended session whose `/commit` made them (never another open tab: it takes that tab's
  uncommitted edits too), `/resume` of the /ticket session for a gate commit, or by hand. Side
  effect: on a direct repository's task branch, a hand commit or a /ticket gate commit now
  stops before the commit instead of after it.
- **Inside a /ticket run `/commit` hands over to the ticket's gate (behaviour change).** The
  skill runs the gate's own commit (12.3: task branch, check against `reviewed_tree`, whitelist,
  its guard, its message) and push, plus the PR or the merge into main when asked; the script
  refuses in code (`идёт прогон /ticket <id> — коммит делает шлюз тикета`), found from the
  ticket guard's session marker or a `/ticket` invocation in the session's transcript. An
  earlier session's work passed with `--session` is committed past the gate, with a `Задача:`
  line naming each such session that ran `/ticket`.

### ticket
- The guard reads a typed `/kensei-toolkit:commit` (or `/commit`) as the commit and push
  commands — `pr` in its arguments adds the PR, `main` the merge into and push to the base
  branch (keys only as the leading argument words: «fix main menu crash» is a message hint),
  `local` / `locally` / `no-push` (with `main`: the local merge only, no push to main) or any
  word of a push («не пушить», "don't push", «пуш потом») leave the
  push out, a hint that holds something back («не вливай в main») leaves only the commit, `plan`
  orders nothing — and the model's invocation of the commit skill after a typed «закоммить» as
  adding the push, once, unless the user's words mention a push at all («закоммить, но не
  пушь») or hold it back («только закоммить», «закоммить локально», `/commit local`); after a
  typed `/kensei-toolkit:commit`, which settles the push itself, the model's call adds no
  second push. Command tags pasted inside a message are not the command. SKILL.md's Commands say
  what that command runs; publish.md 12.3 now puts the task id and link into the gate's commit
  message.

### game-vfx (new)
- `/kensei-toolkit:game-vfx` makes or fixes a Unity game effect (fire, explosion, lightning,
  water, wind, magic, hit, projectile, aura, ground zone) from Particle System layers and
  shaders. A new effect starts with a brief — one-line personality, three-phase timing in
  seconds, layers, hex palette, bans with reasons — and a grey block-in of the timing before
  any texture; a complaint about an existing effect is filmed, the layer at fault named and only
  that layer changed. Textures are computed by `vfx_tex.py` (`noise`, `glow`, `ring`, `ramp`,
  `tile`) or drawn through codex-img from templates and cleaned by the script (`prep`, `check`);
  each version is filmed at a fixed rate, measured by `vfx_clip.py timing` (onset, peak, life,
  bright time, near-white) and laid out by `vfx_clip.py sheet` as a numbered contact sheet, and
  shown to the user before the next change. The project's own VFX rules (`docs/vfx-rules.md`,
  `.claude/vfx-rules.md`) are read first and win; `project-rules-template.md` starts one.
- Needs numpy, Pillow and imageio-ffmpeg for its scripts, in a venv the skill creates once
  (`~/.cache/game-vfx/.venv`). `vfx_test.py` joins `scripts/check.sh` and skips without them.

## kensei-toolkit 2.2.0 — 2026-10

### commit (new)
- `/kensei-toolkit:commit` commits only what this session changed and, by default, lands it:
  commit → merge into main (from another branch or a linked worktree) → push. No confirmation;
  the plan is printed as status lines (`Коммит:`, `Пропуск:`, `Чужое:`, `В main:`, `Push:`, in
  the user's language) and carried out at once, one line per step with the commit id.
  `plan` shows the plan only; `local`, `no-merge` and `no-push` stop earlier.
- "This session" is read from its transcripts: the main one, every subagent and every workflow
  agent, in timestamp order. Edits come from `structuredPatch` where the transcript has it and
  from the tool input where it does not (workflow agents record no `toolUseResult`); a workflow
  agent's Write over an existing file is split by the agent's last whole Read of it, and skipped
  without one or when Claude Code told the agent the file changed after it. Paths are taken as
  spelt on disk and as git spells them (letter case; Unicode NFC on macOS), so a path typed in
  another case or a name stored decomposed is not a second file. Files changed through Bash are committed when the model declares them
  (`--declare`, paths relative to the repository root as plan prints them; a folder declares
  its changed tracked files and the new files in it this session created or edited, the
  repository root is refused, a path that is nowhere is named as not found; a case-only rename
  declares both names and commits the old one as a deletion, and a commit that would hold two
  paths differing only in case stops; a declared file whose only change is its exec bit is
  committed with it); the plan lists the session's
  newest shell commands that may have changed files in this repository (run inside it or naming
  a path in it — failed ones, `chmod` and Unity batchmode runs included; relative paths, `cd`,
  subshells and `git -C` followed; read-only `grep "a<b>"` and `git merge-base` left out), and
  the left-out files they name (long lists say how many are in plan.json). Earlier session ids (after `/clear`) can be added with `--session`. Repositories in
  temporary places (scratchpad clones) are counted, never picked or listed for a commit.
- Edits the session already committed (by `/commit`, or its own `git commit` — `-q` ones found
  in the HEAD reflog of the checkout the command ran in, while it ran, holding the session's
  edits or the subject it gave; a rejected or read-only command makes nothing its own) are not
  replayed again: only the edits made since go into the next commit — including a parallel
  agent's edit made after that commit while the command still ran — so re-editing or reverting
  committed lines works. A file the same as in HEAD is never reported
  as skipped.
- Mixed files are split by hunks: the session's edits are undone from the working tree to get
  the file without them, and `git merge-file` puts them onto HEAD. Someone else's edits in the
  same file stay in the working tree, unstaged. Edits that are entangled (the same or adjacent
  lines, or the session's lines rewritten since, or lookalike code in more than one place) skip
  the file with the reason in the user's language. CRLF files stay CRLF; files without a final
  newline keep it that way; someone else's line-ending conversion or chmod stays uncommitted (a
  chmod left on a committed file is counted and named, to be declared if it was the session's).
- Everyone else's work is left alone: the commit is built in a private index, so staged changes
  on other paths stay staged and out of the commit; only the committed paths' index entries are
  updated. Staged changes on a path the session changed stop the run before anything happens,
  unless they are exactly what the commit holds (the session's own `git add`, `git mv`, `git
  rm`); index entries a locked index or a killed run kept the skill from updating are recorded
  and put back on the next run, and only those — a stage someone made since stays.
  Git-ignored files the session wrote are one `Пропуск:` line with a count.
  Ignored files are skipped; edits in other repositories are reported (`Ещё:`) for a `/commit`
  there. A created or deleted Unity asset brings its `.meta`, a new folder its folder `.meta`.
- Merge and push follow the publish rules of the ticket skill: fetch first; rebase only
  unpushed commits of this session and only with no uncommitted tracked changes (otherwise stop
  after the commit); a branch takes main's new commits by rebase if never pushed, by merge if it
  was; main moves by fast-forward in its own checkout (a `--no-ff` merge when the repository's
  history is mostly merges); any conflict is aborted at once. Never stashes, never
  `--autostash` (autoStash config is switched off for every merge and rebase), never forces,
  never publishes local tags, never deletes a branch or worktree, never overwrites someone's
  git-ignored files by a merge or rebase (spelt in another letter case, or where a folder
  comes, included), never deletes a message prepared by `git merge
  --squash` / `git cherry-pick -n`, and never aborts someone's unfinished merge in main's
  checkout — it stops there. Local main ahead only by this session's
  commits takes origin/main by merge; with no local main, main is created at the branch; an
  orphan branch is pushed, not merged. Unpushed commits that are not this session's — not made
  by this skill (remembered under every session id of the run) or printed by the session's own
  `git commit` — stop the push and are named; so are teammate commits that keep the branch
  from being pushed. Every stop names its way out (`git rebase --continue` / `--abort` for a
  stopped rebase, `/commit no-merge` for foreign commits already on origin/<branch>, commit or
  delete a leftover prepared message). Commits made by a rebase or merge are recorded as they
  are made, and the commit itself is noted before `git commit`, so a run killed during a
  post-commit hook or a slow push does not leave them looking foreign. A `--no-ff` merge into
  main reads `Merge branch '<branch>'`; a branch already in main still pushes its own lagging
  upstream, and the plan says so.
- `apply` re-checks HEAD, the branch, a merge or rebase in progress, the index and every planned
  file first and refuses a stale plan (exit 3), and checks HEAD and the merge state again right
  before `git commit`; a commit that HEAD moved under, or that landed on another branch, is
  taken back; one that landed as planned is kept even if HEAD switched branches right after (it
  stops before merging). An unreadable message file is an error (exit 2). After the commit it
  checks
  the commit against the planned tree (a hook's extra content is named, with the undo commands,
  and never published as the session's) and every file committed whole against the disk.
- Started outside a repository (a session in `~`), it takes the one repository the session
  edited, or lists them when there are several.
- Tests: `sessioncommit_test.py` (157 cases, temp repositories, bare remotes, linked worktrees,
  synthetic transcripts in both shapes); `scripts/check.sh` runs it.

## kensei-statusline 1.6.0 — 2026-10

- Line 1 shows the session's effort level after the model name (`Opus 5.5 high`), taken from the
  `effort.level` field Claude Code sends: `low` and `medium` dim, `high` cyan, `xhigh` yellow,
  `max` red. Models without effort show none. Claude Code re-runs the statusline itself when
  effort changes, so a new level shows at once.
- `⚡ultracode` follows it while ultracode is on. The statusline input does not carry ultracode, so
  it is worked out the way Claude Code keeps it:
  - until the first reply of a Claude Code process, from the `ultracode` settings key (user,
    project, local and managed settings), which a process reads once when it starts. The start
    comes from `<config dir>/sessions/<pid>.json`, so on `--resume` the earlier run's state no
    longer counts;
  - after each reply, from the last `ultra_effort_enter` / `ultra_effort_exit` reminder: at every
    prompt Claude Code compares the live state with it and writes the other one when they differ.
    This also corrects the settings guess where ultracode cannot run (a model without it,
    workflows off), settings edited since start, and an in-session `/resume`. A compaction does
    not reset it;
  - in between, from the output of an `/effort` command that toggled it ("Ultracode on (this
    session only): …", "… · Ultracode off"). Its refusals, including an "Invalid argument" that
    echoes the word, do not count;
  - shown only while the model has effort: after `/model` to one without, it goes at once.
- Claude Code does not re-run the statusline when only ultracode is toggled, so that shows on the
  periodic refresh. Setup now sets `statusLine.refreshInterval` to 5 seconds when there is none;
  an existing value is kept.
- Known gaps, all corrected at the next reply: an `/effort` typed while Claude is working is
  written to the transcript only after the turn, or in fullscreen not at all; before the first
  reply, ultracode set by `--settings`, `--effort ultracode`, Remote Control, managed-settings.d,
  MDM policy or a `settings.local.json` at a git root above the project is not seen, and a
  `/clear` after a toggle starts again from the settings.
- The transcript reading (tokens, agents, ultracode) is cached per session in
  `<config dir>/cache/kensei-statusline/sessions.json`, keyed by the size and mtime of the main and
  subagent transcripts. A refresh with nothing new written reads no transcript: 0.04 s instead of
  1.9 s on a 216 MB session with 600 subagent transcripts. Temp files a killed run leaves behind
  are removed after a minute.

## kensei-toolkit 2.1.2 — 2026-10

### diff-tour
- The header of the file being read stays pinned under the toolbar while you scroll through its
  code, so the file name is always on screen; the next file's header takes over at the boundary.
  It did not stick before because the file card had `overflow:hidden`, which made the card its
  own scroll container; it now clips with `overflow:clip`. Collapsing a file from its pinned
  header scrolls back to that file instead of leaving you deep in the next one.

## kensei-toolkit 2.1.1 — 2026-10

### diff-tour
- The file list no longer sticks to the top of the page. It sat inside the sticky toolbar, so on a
  change of a hundred files it covered half the screen while reading code. Now it scrolls away
  with the page; only the one-line view toggle and legend stay pinned. A file chip still jumps to
  its file, with the file header just below the pinned bar.

## kensei-toolkit 2.0.1 — 2026-10

Closes the guard gaps and the open items listed under "Not done" in 2.0.0. No breaking change:
every 2.0.0 tag keeps its meaning, and `[send]` and `[delete-branch]` are new. Stricter in a few
places: `git branch -d`, which passed with no command in 2.0.0, now needs a branch-delete
command; a PR write runs in a command of its own; mail, chat and calendar sends need `[send]`. A
bare «подтяни» / `git pull` needs `[reset]`, as in 2.0.0.

### ticket guard (`guard.py`)
- **Mail, chat and calendar are gated: `send` / `[send]`, one message or event per grant.**
  Sends, replies, forwards, posts, reactions, invites and invite answers on mail and chat MCP
  servers, chat message edits and deletes, any calendar event write, Slack canvases, and mail or
  event tools on any other server (Outlook, M365, Workspace, Resend). Webhook POSTs through curl,
  wget or httpie (Slack, Discord, Office, Telegram bots and others) too. Drafts and reads pass.
  Typed: «отправь письмо», «напиши в слак», «создай встречу», «прими приглашение», "send the
  email", "post it to slack", "schedule a meeting"; a message phrase needs somewhere to go, so
  «напиши сообщение коммита» and «добавь событие в лог» send nothing. «назначь встречу» is now a
  send, not a tracker edit. A cancelled meeting needs a `[send]` option.
- **`RemoteTrigger` and `CronCreate` are in the matcher**: the main session asks the user,
  subagents are refused; listing triggers and reading their runs pass.
- **PowerShell is guarded like Bash** (it is in the matcher): git and gh found anywhere in a
  statement (`&` calls, `git.exe`, backtick escapes, Start-Process, `cmd /c`), tracker and webhook
  writes through Invoke-WebRequest / Invoke-RestMethod, tamper through cmdlets, `[IO.File]` and
  redirects. Script blocks and pipelines in an array, a cast or a subexpression are read as
  statements (`&{git push}`, `.{…}`, `ForEach-Object { … }`, `@(git push)`, `[void](git push)`,
  `"$(git push)"`). Refused because they cannot be read: `iex` of anything but a plain literal,
  encoded commands, `& (…)` or `$var` programs that may be git (`&("{0}{1}" -f 'gi','t')`,
  `&(Get-Command gi*)`), `git @args`, and git after an environment variable that changes its
  settings or runs a program — `$env:GIT_CONFIG_PARAMETERS=…`, `$env:GIT_SSH_COMMAND=…`,
  `Set-Item env:…`, `[Environment]::SetEnvironmentVariable(…)`, a cmd `set` — as in Bash
  (`$env:GIT_PAGER='cat'` passes). Names are matched without case, as Windows reads them
  (`$env:git_ssh_command`, `$env:Git_Config_Parameters`, `cmd /c "set Git_Dir=…"`); a `cmd /c`
  run from Bash is read for git and gh too. A RUN.md written through PowerShell sets the
  session's run (the `PostToolUse` matcher includes it). The Windows support claim stands.
- **The PR body is the approved one.** `gh pr create`, `gh pr edit --body…`, `gh api …/pulls` with
  a body, GraphQL `createPullRequest` / `updatePullRequest` and GitHub/GitLab MCP PR writes pass
  only with this run's `<run_dir>/PR-BODY.md`: `--body-file`, `"$(cat …)"`, `gh api -F body=@…`
  (GraphQL: `body: $body` with `-F body=@…`), or identical text. The file counts as approved only
  while its sha256 equals the last `pr_body_sha256:` line in `RUN.md`, which publish.md records
  when the user approves the text: no line → refused with a hint, another hash → "changed since
  the user approved it". The PR write runs in a command of its own: one that may also write
  `PR-BODY.md` or `RUN.md` while it runs is refused — any statement but plain reads (`cat`,
  `shasum`), `git` and `gh`, a redirect into a name built at run time (`> $P`,
  `> PR-BODY.{md,x}`) or into either file in any case (`pr-body.md`); Bash or PowerShell. A
  body in a nested field (`gh api -F input[body]=…`, GraphQL variables from `--input`) cannot be
  checked and is refused. `--body-file` together with `--body` checks both. `--fill`, stdin,
  another text, or no run are refused, and no tag approves another text. «обнови описание PR» /
  "update the PR description" grant the edit (`[tracker-edit]` still works). Before, «открой PR»
  let any body through.
- **Quoted orders are not commands**: «тикет говорит: «запушь»», `says: "push"` grant nothing; a
  whole message in quotes and an order outside the quotes still count.
- **Writes after `cd` and copies into protected places**: redirects follow `cd` / `pushd` /
  subshells in order; `cp`/`mv`/`install`/`ln`/`rsync`/`ditto`/`scp` check the target directory
  (`-t`, `--target-directory`) and a directory copied over `~/.claude` (`cp -r x/ ~/.claude/`).
- **Git settings that redirect a push or run a program are tampering**: `git config` writes to
  `remote.*`, `branch.*`, `alias.*`, `url.*`, `include*`, `core.hooksPath`, `push.default`,
  `core.editor`, `core.fsmonitor`, drivers and credential helpers, section rename/remove, `-e`,
  `git remote add` / `set-url` / `set-head` / `rename`. The same settings written as files are
  tampering too (Write/Edit, redirects, `tee`, `cp`/`mv`, PowerShell `Set-Content` and the like):
  `.git/config` of the repository, a worktree or a submodule, `.git/hooks/*` and the
  `core.hooksPath` directory, `.git/info/attributes`, `~/.gitconfig`,
  `$XDG_CONFIG_HOME/git/config`, `/etc/gitconfig`, `$GIT_CONFIG_GLOBAL`, gh's `config.yml` (its
  aliases), and a `.gitattributes` or the global attributes file naming a `filter=` / `diff=` /
  `merge=` driver other than Git LFS (`filter=lfs`) and the built-in merge drivers. Paths are
  compared without case, as on macOS and Windows (`.GIT/config`, `.git/HOOKS/pre-push`,
  `~/.CLAUDE/settings.json`), and a link made to `.git`, `.claude` or a protected path (`ln -s
  .git x`, `New-Item -ItemType SymbolicLink`) is tampering too.
- **Files git itself writes at a path an option or a patch names are checked as writes**:
  `checkout-index --prefix=…` (each tracked file under the prefix, so `--prefix=.git/` over a
  tracked `config` is `.git/config`), `archive -o`, `diff` / `log --output`, `format-patch -o`,
  `bundle create`, and `git apply` / `git am` — the paths inside a readable patch, with `-p` and
  under `--directory` (a project `.claude/settings.json`, a `.gitattributes` naming a driver).
  `tar -x` is checked by the members of an archive it can read, or by each tracked file under
  the `--prefix` of a `git archive` piped into it (`git archive --prefix=.git/hooks/ HEAD | tar
  -x`), and always by its `-C` directory. Refused as unreadable: such a path built at run time
  (`--prefix=$X/`, `-o "$OUT"`), `--directory` outside the repository or not literal,
  `--unsafe-paths` with a patch from stdin, a patch file it cannot open (written in the same
  command). In a PR's own command these git writers count as rewriting `PR-BODY.md`.
- **gh aliases are resolved**: `gh p 1` after `gh alias set p 'pr merge'` is a merge, a shell
  alias (`!git push`) is read as that command, one the guard cannot read is refused. `gh alias
  set` naming a gated write, and `gh alias import`, are tampering.
- **One-off settings before git are refused as unreadable** (`opaque`): `git -c` / `--config-env`
  with any of those keys, `core.sshCommand`, `core.pager`, `sequence.editor`, `remote.*` or
  `url.*`, before any subcommand; `git --exec-path=…`; `GIT_CONFIG_*`, `GIT_SSH_COMMAND`,
  `GIT_EDITOR`, `GIT_PAGER`, `GIT_EXEC_PATH`, `EDITOR` and the like set before git or exported
  earlier in the same command. `GIT_CONFIG_GLOBAL=/dev/null`, `GIT_CONFIG_NOSYSTEM`,
  `GIT_INDEX_FILE` and a plain pager or editor name pass, in the environment and in `-c` alike
  (`GIT_PAGER=cat`, `git -c core.pager=cat log`, `git -c core.editor=true rebase --continue`).
  `HOME`, `XDG_CONFIG_HOME` and `USERPROFILE` before git are refused too: they move the global
  git config.
- **gh reads its config where the command points it**: `GH_CONFIG_DIR` / `XDG_CONFIG_HOME` set
  before gh (`VAR=… gh`, `export`, `env`, `$env:` in any case, cmd `set`) → its aliases are read
  from that directory; a gh word gh does not know is refused as unreadable when that config
  cannot be read or has no such alias (it may be written in the same command).
- **A plain `git push` goes where the repository's settings send it**: `git push` / `git push
  <remote>` and a branch pushed without `:dst` are resolved from `remote.<r>.push`,
  `branch.<b>.pushRemote` / `remote.pushDefault`, `push.default` and `branch.<b>.merge` (config
  only, no network). Landing on a base branch, a `+` refspec, a wildcard of all branches or
  `push.default=matching` → a force push. Before, a bare `git push` from a branch tracking
  `main` was a plain push.
- **Git and gh writes run by another command are unreadable**: `rebase -x`, `bisect run`,
  `submodule foreach`, `filter-branch --tree-filter` / `--index-filter` and its other filters,
  `filter-repo` callbacks, `difftool` / `mergetool -x`, `grep -O`, `--upload-pack` /
  `--receive-pack`, and git or gh through `xargs`, `parallel`, `find -exec`, `fd`, `watch` or
  `entr` are refused when the command holds a git or gh write; `rebase -x 'npm test'` passes.
- **PowerShell call operators without a space** (`&'git'`, `&("git")`, `.( "git" )`, `&{git
  push}`) are read as git; a program that is not a plain literal (`& $g`, `&("gi"+"t")`) is
  refused unless it clearly names another tool.
- **GitHub GraphQL mutations are classified by name**: `createPullRequest` a PR,
  `mergePullRequest` / auto-merge a merge, `updatePullRequest` / `closePullRequest` /
  `reopenPullRequest` a tracker edit, `createRef` / `updateRef` / `deleteRef` a force push,
  `createIssue` a task, release, repository and comment mutations their own classes, any other
  mutation a tracker edit; queries pass. The query is read in every spelling gh takes
  (`-f query=`, `-fquery=`, `--raw-field`, `--field=query=`, `-F query=@file`, a JSON `--input`
  file), at `graphql`, `/graphql` or a full URL, and from curl, wget and httpie bodies posted to a
  tracker's `/graphql` (`-d`, `--data*`, `--json`, `@file`). A query the guard cannot read — a
  variable or substitution (`"$Q"`, `"$(cat q.graphql)"`, PowerShell `$q`), a missing file, a body
  that is not literal JSON — is refused as unreadable; before, such a request passed with no
  command at all. `gh api` fields in the joined spellings (`-fbody=…`) count for REST calls too.
- `guard.py --post` never denies: any error ends it silently with exit 0.
- **Plural and precise status**: a typed status command covers each task it names once (URL,
  `KEY-123`, `#123`, a ClickUp id); a PR or commit link is no task; with none named it covers one
  change. Before, «переведи задачи в ревью» allowed one change for any task.
- `git worktree remove --force` needs `[reset]`.
- **Branch delete is its own class, `branch-delete`**: `git branch -d` / `-D` / `--delete`, granted
  by «удали / снеси / грохни ветку», "delete the branch", the new `[delete-branch]` tag, or
  `[reset]`; it grants no reset, clean or worktree remove. In 2.0.0 `-d` passed with no command
  and `-D` needed `[reset]`. «удали ветку на origin» is also a force
  push. `branch -f` / `-M` / `-C` stay history writes.
- More English phrases: "push to github", "push these", "commit with message …", "assign it to
  me".
- Fewer false blocks: a `$VAR` path is judged only by protected names (markers, plugin install,
  settings files, the guard's own files), so `> "$LOG_DIR/hooks.log"` passes; `gh copilot` is
  local.
- Tests for `gh api` PR create, merge and `git/refs` writes; a smoke test on a sanitized real
  Claude Code 2.1.286 transcript (typed command, queued message, answers) and the ClickUp tool
  catalogue with each tool's class, both in `skills/ticket/testdata/`. 132 guard tests.
- Measured: skill-frontmatter hooks do not register again in a resumed session until the skill
  is invoked again.

### ticket
- **A third smaller**: the ticket text read per run (`SKILL.md` + `flow.md` + `publish.md`) went
  from 80.4 KB in 2.0.0 to 54.3 KB, below 1.8's 60.2 KB (`SKILL.md` + `flow.md`; `wc -c`).
  Rationale and repetition were cut; every rule, step and cross-reference stays. The guard's
  internals live in its docstring.
- Commands table and "The guard" rewritten as what the user sees: rows for `reset`, `delete a
  branch` («удали ветку», «снеси ветку») and `send`, the `[send]` and `[delete-branch]` tags, the
  PR-body rule with its hash, the status-per-task rule, quoted text, the new always-refused cases
  (git settings as files, files git writes where an option or a patch says, one-off settings
  before git and gh, git run by another command), and Known gaps limited to what is still open.
- **The PR body approval is recorded**: when the user approves `PR-BODY.md` ("create as is
  [pr]", or a new PR description), publish.md appends `pr_body_sha256: <sha256>` to `RUN.md` in
  its own call, again after each re-approval; the guard refuses the PR without it.
- After `--resume`, invoke `/ticket <same id>` again: that turns the guard back on and offers to
  continue from the step reached.
- The gate opens every `checked by eye` capture in the system image viewer, so the user sees the
  frames, not only their paths: `/usr/bin/open` on macOS (as diff-tour does, past a terminal's
  own `open` wrapper), `xdg-open` on Linux, `start` on Windows.
- The gate's diff tour goes into the run directory (`--out-root <run_dir>`), so the page linked
  from `REPORT.md` is not rotated out of the shared cache.
- «обнови описание PR» rewrites `PR-BODY.md`, fact-checks and shows it, then runs `gh pr edit
  --body-file`.

### diff-tour
- On a branch with no history in common with the upstream or default branch (an orphan branch),
  it no longer shows a diff against that unrelated history: collect prints `No changes.` and a
  line that HEAD shares no history with `<ref>`, suggesting a ref or range to pass — also when
  the orphan branch was pushed with an upstream of its own.
- `--out-root` is the caller's way to keep a page: runs under it are rotated on their own.
- The page's HTML, CSS and JS moved to `assets/`; golden pages rendered by 2.0.0 check that the
  output is byte for byte the same.
- The noise-file syntax and run-directory rotation moved to the skill's `README.md`; leftover
  headless advice and an unused constant removed. 68 tests.

### brainstorm
- Triggers on «брейншторм» and «побрейнштормим».

### Repository
- `scripts/check.sh` (tests, validate, strict YAML, now including each `case.yaml`) is the one
  release check; CI and the README call it, so they no longer check different things.
- CI pins Claude Code 2.1.286 and runs the tests on Python 3.9 as well.
- README: a Requirements section (Claude Code 2.1.286+, python3 3.9+, git 2.25+, 2.28 for the
  tests), the toolkit link goes to its section, the structure lists the new files.
- `displayName` and `homepage` in both `plugin.json`.
- Evals: the two ticket cases stop at once with "needs git" when the only git is the Xcode shim
  the macOS eval sandbox cannot run; `evals/README.md` explains the Homebrew git fix and sketches
  a manual Linux CI job, and warns that other git-using cases fail the same way there.

### Not done in this release
- No live run of the two ticket eval cases yet: this machine has no Homebrew git, and the Linux
  CI job in `evals/README.md` is a sketch nobody has run. The commit path rests on the guard
  tests, the real-transcript smoke test and the gate case's fixture.
- That the plugin's subagent hook keeps working after `--resume` follows from its design (it does
  not depend on the skill), not from a measurement.
- Still not gated, by choice: mailbox housekeeping (labels, trash, spam), git settings
  (`GIT_CONFIG_*`, `GIT_SSH_COMMAND`, …) exported by an earlier call (the same command is now
  caught), git from a script or `.ps1`, a gh extension, unquoted reported speech, the target
  status of a status command, a patch fed to `git apply` on stdin, a git alias for
  `checkout-index` / `archive` / `apply` in the tamper check, and a gh `config.yml` rewritten in
  the same command that points gh at it. The ticket text lists them as Known gaps.
- Guard gaps found in the last review round, left as Known gaps (each fails open only when the
  model already broke the skill's rules):
  - A tar from stdin or one the guard cannot list, a git archive written earlier in the same
    command included, is caught only for `-C .git/hooks`: `.git` and `~/.claude` pass.
  - tar: an attached `-C<dir>`, name rewriting (`--transform`, `--xform`, `-s`), a tar in a
    subshell after `cd` (`(cd .git && tar -x)`, `sh -c`), and any tar run from PowerShell.
  - Other extractors and `patch` are not checked: `unzip`, `Expand-Archive`, `python -m tarfile`,
    `busybox tar`, `pax`, `patch -p1 < x.diff`.
  - `git merge-file` writes its first path, which gets no protected-path check.
  - Globs in a target path are not expanded (`.git/conf*`, `--prefix=.gi?/`, `cp x .git/conf*`).
  - PowerShell env writes in another shape: `-Value` or `-Force` before `-Path` (`Set-Item`,
    `New-Item`, `Set-Content`), `New-Item -Name … -Path env:`, an `Environment::` or computed
    `env:` path (only `SetEnvironmentVariable($n, …)` is opaque), `Copy-Item` / `Rename-Item`
    into `env:`, `Set-Location env:` then a bare name, `Start-Process -Environment` (PS 7.4+).
  - gh's config dir: `GH_CONFIG_DIR` set in a parent for gh in a nested shell (`X=… bash -c`,
    PowerShell `cmd /c "set X=… & gh"`) or by `readonly` / `eval` / `read`; and `HOME`,
    `$env:AppData`, `$env:USERPROFILE`, which move gh's config, are not read for gh.
- The PR-body hash proves the file has not changed since `pr_body_sha256:` was written, not that
  the user approved it: the guard trusts the skill to write that line only at the approval.
- `publish.md`'s approval record is checked against the guard by a probe, not yet by a live run
  that opens a PR.
- ClickUp operators are still judged by their names' words: the live catalogue has none enabled.
- PerfectWar still needs `.claude/task-flow-rules.md` with `worktree_setup:` for worktree runs
  (owner).
- Installing through `claude plugin update` and restarting old sessions (owner).

## kensei-statusline 1.5.1 — 2026-10

- The usage-limit fetch moved to `scripts/usage.py`; the background refresh runs
  `usage.py --refresh-usage`. Output is byte for byte the same; if `usage.py` is missing or broken,
  only the server limit rows disappear and the rest of the statusline still prints.
- Setup stops on a dry-run `error` (for example a broken `settings.json`) right after the dry run,
  before describing any change.
- Tests for the SessionStart setup check (missing, broken or non-object `settings.json`,
  `settings.local.json`, the opt-out marker), the wrapper run from the installed location, the
  refresh command, git states and rendering edge cases: 69 tests, about 95% line coverage of both
  scripts.

## kensei-toolkit 2.1.0 — 2026-10

### codex-img (new)
- Generates or edits images through the Codex CLI's built-in image tool, on the user's ChatGPT
  subscription — no OpenAI API key. `codex_img.py gen` makes one image under a chosen path (never
  overwriting: `name.v2.png`); `batch` runs a JSON manifest one image after another.
- Up to 5 reference images per call: a style reference keeps a series consistent, or the image to
  edit. `--transparent` asks for a transparent background and checks the PNG really has alpha
  (`no_alpha` otherwise; stdlib decoder, no Pillow).
- The script does the deterministic work itself: the prompt goes to `codex exec` on stdin (no
  `-i` swallowing and no cmd.exe quoting on Windows), the Codex agent runs in a read-only,
  ephemeral session and only calls the image tool, and the image is taken from
  `$CODEX_HOME/generated_images/<thread_id>/` by the id in the first `--json` event.
- Stops a batch on the image limit, including the hidden `image_gen` limit that Codex reports only
  in the agent's reply (`rate_limited`), on a Codex that will not start (`codex_failed`), and
  after two turns in a row that end with a Codex error (`codex_failing`: auth expired mid-run). A
  refusal that merely quotes the description ("a speed limit sign") is not mistaken for a limit.
- Where each item went is recorded in `<manifest>.codex-img-state.json` (relative paths, written
  atomically, so it survives a moved project or a crash mid-write). `--resume` skips an image
  this manifest already made and redoes one that failed its check in place; a file the batch did
  not write — the user's own `fire.png` — is never skipped or reported, and replaced only when
  the item sets `"overwrite": true`. An unreadable state file stops `--resume` before Codex runs.
- A timeout kills the whole Codex process tree (process group / `taskkill /T`) and keeps an image
  that was saved before it, unless it was cut off mid-write (a PNG without its end is rejected).
  Ctrl+C, SIGTERM or SIGHUP to the script (a background batch hitting its time limit) takes Codex
  down too, so no orphaned turn keeps spending quota; SIGKILL cannot be caught.
- Always answers with JSON: a malformed manifest (wrong types, `"false"` as a string, two items
  with the same `out`, an `out` that is not `.png`) is `bad_manifest` before anything is spent, an
  unexpected crash is `internal: …`. `--out` must be a `.png`; a free name is claimed atomically,
  so parallel runs never write the same `name.vN.png`. On Windows an npm `codex.cmd` is bypassed
  for `node codex.js` when found; otherwise reference paths with characters cmd.exe interprets are
  passed as safe copies.
- The skill confirms the cost before a series of 3+ images, runs it in the background, looks at
  every result, retries at most twice per image and asks before generating an image nobody
  asked for. Measured cost per image: ~50–90 s, ~30k input tokens of Codex quota (~70k with a
  reference).
- Limits, stated in the skill: the model, quality and size are Codex's choice (gpt-image-2 per
  its source; GPT Image 2.5 Flare/Sunburst by name needs the API), no masks.
- Requires Codex CLI 0.158+ (for `transparent_background`) signed in with ChatGPT on a paid plan.

### svg-diagram (new)
- Draws a README or docs diagram (architecture, data flow, pipeline, "how it works") as a
  hand-built SVG in one dark gradient style: glowing gradient cards, labelled arrows, a dashed
  amber "magic" path, takeaway badges. One SVG per README language from one `TEXT` dict, embedded
  where the ASCII or mermaid diagram was, with a real-sentence `alt`.
- The picture comes from a small generator script built on `diagram_kit.py` (stdlib only). The
  skill copies the kit next to the generator, so the committed generator rebuilds the picture
  without the plugin and survives a plugin update. `example.py` rebuilds the KenseiUnityMCP "How it
  works" picture in English and Russian.
- `--strict` estimates every string's width (SVG text never wraps; separate factors for Cyrillic
  capitals) and reports text out of its card, box, pill or edge on both axes, a card shorter than
  its lines need, text or shapes off the canvas and texts overlapping each other. It builds and
  reports every language before it exits 1. Lines are not checked: a label crossed by an arrow is
  left to the visual pass, and arrow labels are placed off the line along its normal so a
  diagonal edge does not strike through its own label.
- Every picture is rendered to PNG (headless Chrome or Edge, `CHROME=path` to choose one;
  `rsvg-convert` as the fallback) and looked at before it is handed over. A failed or timed-out
  render raises with the renderer's output and deletes the old PNG first, so a stale picture is
  never mistaken for the new one. With no renderer the skill says the picture was not looked at.
- Badges size themselves to the canvas (up to 300 px each, so 2–4 fit at 960 px); arrowhead
  markers get valid ids for any ink colour.
- `diagram_kit_test.py`: width estimate, both-axis layout checks, minimum card heights, badge
  widths, arrow-label placement, marker ids, `--strict` across languages, renderer failures and
  timeouts, and the reference example building clean; run by `scripts/check.sh`.

## kensei-toolkit 2.0.0 — 2026-10

Breaking: `ticket --unattended` is removed (see Removed), `todo` no longer writes a `TODO.md` unless
given its path, and the ticket guard has new answer tags (`[merge-local]`, `[create-task]`,
`[tracker-edit]`, `[publish]`, `[repo-admin]`) with `[status]` narrowed to the status field. Rolls up the hotfixes
planned as 1.8.2 and the ticket rework planned as 1.9.0.

### Removed
- **`ticket --unattended`** and everything that served it: `--task-id`, `unattended.md`, the
  `## Unattended` section, `caller-ticket.md`, `RESULT.json` (including the planned `contract: 2`)
  and the guard's unattended branch. The toolkit no longer carries a headless contract.
  **Migration:** the night runner gets its own `night:ticket` skill in its own repository; runner
  v1 keeps working by loading a frozen toolkit 1.8.0 copy with `--plugin-dir`. An old command that
  still passes `--unattended` (or any other `--` option) stops at Step 0 and says so, instead of
  running as an interactive run.

### learn
- Deduplicates against every place a takeaway could already live: project, nested and local
  `CLAUDE.md`, `~/.claude/CLAUDE.md` and the project's auto-memory (`MEMORY.md` as an index, the
  matching memory files opened before proposing).
- Routes each takeaway to one home: project `CLAUDE.md` for rules every contributor and headless
  run needs, the auto-memory for facts about the user (this project only), `~/.claude/CLAUDE.md`
  for preferences that hold in every project. Memory is written one fact per file with
  frontmatter, and `MEMORY.md` gets only a pointer line.
- Never proposes secrets, tokens, private or signed URLs, internal hostnames or third parties'
  personal data. With no project `CLAUDE.md`, the target `<repo root>/CLAUDE.md` is shown and
  created on approval.
- Selection is grouped by destination, every option is a real item (no All / None / Remaining)
  and every question has 2–4 options; Other rewords an item or moves it (`2: global`). Replies in
  the user's language. Still user-invoked only.
- Questions follow the same rule as todo: one question per destination, named in its text; more
  than 4 items split into balanced batches with no single-item batch; a single item is an
  Apply / Skip question. Argument text that is not a path narrows the review to that topic.

### todo
- **Breaking:** delivers to where the user already keeps tasks instead of a `TODO.md` it looked for
  or created: personal items to the Todoist Inbox (Todoist MCP or a CLI that is really Todoist,
  otherwise a paste-ready block), project work to ClickUp into a list the user picks in this run
  (read-only duplicate check first; no status, assignees, priority or dates unless asked). A
  markdown file is written only when its path is the argument; other argument text is a focus
  hint.
- Every draft carries an evidence line (quote or fact from the session); drafts are deduplicated
  and marked with a destination, `(?)` when it is a guess. Selection is multiSelect per
  destination, batches of up to 4 with no single-item batch, no All / None / Remaining; edits go
  through Other. Nothing is created before the user ticks it in this run. Still user-invoked only.
- **No built-in ClickUp workspace or server name.** The ClickUp tools are found on whichever server
  provides them (`clickup_*`); the workspace comes from the project rules, `CLAUDE.md` (project or
  personal) or the session's ClickUp task, otherwise from the workspace hierarchy, asking when
  there are several. Lists are looked up before the question, so drafts and the list choice come
  in one question. Without ClickUp it says so in one line and prints the drafts.
- Each ClickUp list option ends with `[create-task]`, the ticket guard's tag for creating tasks,
  so `/todo` works in a session where `/ticket` ran. A list typed through Other, or a draft moved
  to ClickUp by an edit, gets one confirmation («Create N tasks in <list>?») first.

### unity-review
- Rewritten as a Unity-specialist review: four lenses (Performance, Memory & lifecycle, Unity
  architecture, Platform) in modes `quick` (one agent, Critical and Warning only), `perf`, `arch`,
  `full`. **Changed meaning:** Code Quality, Bug Hunter and Security are gone — generic review is
  `/code-review`'s job, so `quick` no longer means "Code Quality + Bug Hunter".
- Arguments work: `[quick|perf|arch|full] [paths | ref | a..b] [focus]`. A mode named in words
  («проверь на перф», «по памяти», «полное ревью») counts as given; otherwise it is asked once,
  after the scope is known. Scope: uncommitted work with untracked files; on a clean tree, the
  branch's work against the default branch (diff-tour looks at the upstream first, unity-review
  does not); a ref, a range or paths. Paths in findings are relative to the repository root.
- Reviewers are read-only by allowlist: Read, Grep, Glob, ToolSearch only to load Unity MCP
  tools, read-only git and shell commands (`git diff` without `--output`, `find` without
  `-delete`/`-exec`), and Unity MCP tools whose name starts with `get_`, `find_`, `list_`, `read_` (plus `ping`,
  `status`); anything else (`open_scene`, `execute_menu_item`, `call_method`, dumps) is named in
  the report instead of called. The verifier gets the same paragraph word for word. Reviewers
  see the whole project for serialized references (GUIDs and field names of changed or deleted scripts), and every finding
  needs `path:line`, a failure scenario and a fix. A fresh agent tries to refute each finding;
  the report groups confirmed ones by severity, lists unconfirmed ones apart, and has no score.
- Project facts are read from files, not guessed: platforms from build profiles and the
  per-platform `ProjectSettings` maps, scripting backend, domain reload, Burst/Jobs only when an
  `.asmdef` or the code uses them.
- **A project review skill** (such as `pw-review`) stays the main review for a general request. When
  the skill was picked automatically and the user named a lens the project skill lacks («проверь на
  перф» in a project whose review skill has no performance category), those lenses run here, with
  one line saying the general review is the project skill's. Only Performance, Memory & lifecycle
  and Platform run here this way; an architecture-only request goes to a project skill that has an
  architecture category. A project's own "lifecycle" categories do not count as the Unity memory
  and lifecycle lens.
- Domain reload: Unity 6 still writes `m_EnterPlayModeOptionsEnabled` but no longer reads it; the
  skill reads the `DisableDomainReload` flag of `m_EnterPlayModeOptions` instead.
- Checklists moved to `lenses.md`, read only by the reviewer agents; `flow.md` is gone.

### ticket
- **Run notes stay out of the repository**, so a task commit no longer carries review files into
  the project's history. This reverses the 1.5.0 design choice that the basis of acceptance
  travels to origin with the commit: approved criteria and review files are no longer copied to
  `.task-runs/<id>/` and committed. They stay in the run dir and are named at the gate.
  They go into a commit only when the project sets `notes_path:` in `.claude/task-flow-rules.md`;
  a path under `.gitignore` is skipped with one line in the report.
- **One frame for every agent**, because the read-only Explore agent could not write its file:
  agents are `general-purpose`, so the context agent
  actually writes `01-context.md` (the orchestrator saves the reply there if it did not); the
  40-line reply cap stays, justified once; models are inherited from the session unless project
  rules name one for a role. `general-purpose` is required only for the agents that write a file.
- **PR body is fact-checked like a task comment**: drafted from `REPORT.md` into
  `<run_dir>/PR-BODY.md`, checked by a fresh agent, shown in full, and created with
  `gh pr create --body-file` only on the `[pr]` answer.
- **Kept from the unattended mode, now for every run**: a `manual` criterion is reported as
  `NOT PROVEN — needs a human look`; tests already failing on `base_sha` (named in the user's
  instructions or project rules) are reported apart from new failures; a test command named in
  the user's instructions comes first in the "first hit wins" list.
- Tests and captures must come from the run's own checkout: an editor, editor MCP test runner or
  device on another checkout gives `NOT PROVEN`.
- Any `--word` standing alone as an option stops the run at Step 0; a `--flag` inside a quoted or
  named command from the instructions («тесты: dotnet test --filter Combat») belongs to it. Every
  "stop, outcome blocked/tampered" ends at Step 12 with a `REPORT.md`; a second review with
  blocking findings ends the run as `stopped`.
- The runs root is `~/.claude/task-runs`, or `KENSEI_TASK_RUNS_DIR` when set; the guard reads the
  same variable.
- **Gate builds a diff tour** of `<base_sha>..<reviewed_tree>` with notes from the criteria,
  review and `03-changes.md`.
- **Visual proof by the agent**: an `agent-visual` evidence type (screenshot, MCP, adb,
  logcat), guided by the project's verification map, is tried before `manual`; captures go to
  `<run_dir>/evidence/` and into the report and the review.
- **Worktree as an option, base shown at Step 5**: `worktree: always|ask|never` in project
  rules, otherwise a non-default "separate worktree" answer, with a package-restore step
  (`worktree_setup:`). Not the default, because a cold Unity checkout does not build. The run dir
  is keyed to the main checkout (git common dir).
- **Base-branch work at the gate**: merge into the base branch (local `--no-ff`, tests re-run, no
  push) is its own command and its own tag, `[merge-local]`; `[merge]` is a PR merge only. One
  «закоммить и залей в мейн» runs commit → local merge → push without asking again; «смерджи в
  мейн» orders the commit and the merge. Push to the base branch lists every commit it publishes
  and is never forced; a documented rebase path when the base moved (patch-id compare with the
  reviewed tree, tests re-run). Switch, merge and rebase require a clean tree and offer a worktree
  or a stash, never `--autostash`. Before a local merge the skill fetches the target and asks if
  the local `<target>` is behind `origin` (updating it is a `[reset]` command of its own).
- **The target branch.** «Мейн» / "main" means the default branch; when the run was based on
  another task's branch, the skill asks which branch to merge into or push to. A PR goes against
  `base_branch` when that is not the default branch, says in its first line that it is stacked,
  and the commits it carries towards the default branch are listed before it is created. Before,
  a stacked task's PR went to main together with the other task's unreviewed commits.
- **Changes after the gate** (the most common request at the gate in real runs): a fresh
  implementer makes them, never the orchestrator; a new requirement is appended to the approved
  criteria as an addendum whose hash goes into `RUN.md` (`criteria_addendum:`); in `full` mode a
  new automatic criterion gets its test first; then tests, review and report run once more.
- The tag list names every guard tag: `[commit] [merge-local] [push] [pr] [merge] [force-push]
  [publish] [repo-admin] [reset] [status] [create-task] [tracker-edit] [delete-task] [delete-comment]`, and
  `[post]` for an approved text. Other skills that create tasks in a ticket session use
  `[create-task]`.
- **Split text**: `SKILL.md` (rules, Steps 0–5, Commands, guard) + `flow.md` (Steps 6–11) +
  `publish.md` (gate, task comments and PR body, read at the gate). Each rule stated once; the
  `guard.py` docstring is the guard's full specification; the design-doc revision history dropped.
  A run reads ≈53 KB up to the gate (`SKILL.md` + `flow.md`, was ≈60 KB), ≈80 KB with
  `publish.md` — the total grew with the new features (local merge, target branch, changes after
  the gate). The "publish only on command" rule is stated once (rule 7) and referenced
  elsewhere.
- Parallel reviewers read the snapshot (`git show <tree>:<path>`), and test runs that write files
  finish before they start. Russian triggers in the description; `--transport http` in
  `trackers.md`; Windows/python3 requirement documented; PerfectWar specifics
  (`generated_paths`, `test_report_parts`) are examples from project rules.

### ticket guard (`guard.py`)
- **Force pushes in disguise**: bundled short flags are read one by one per subcommand
  (`-fu`, `-uf` force; `-fn` dry run; a value-taking flag such as `-o` ends the bundle). `--all`,
  `--tags`, `--mirror`, a push to `production`/`prod`/`staging`/`stable` or to the `base_branch:`
  of the `RUN.md` this session last wrote (recorded by a `PostToolUse` hook) count as force, and so does the remote's default branch (`origin/HEAD`);
  `send-email`, `send-pack`, `http-push` count as push.
- **Real phrases are recognised**: «push и pr», «PR»/«пр», «залей ветку», «залей(ся) в мейн»
  (commit + local merge + push to the base branch), «смерджи/мердж в мейн» (commit + local merge),
  «смерджи пр» (PR merge only), "push it to main", «верни стэш», «создай задачу», «назначь …»,
  «опубликуй релиз». A test checks every example in the `SKILL.md` command table.
- **Local merge is its own class, `merge-local`**: a `git merge`/`git rebase` into a base branch
  (checked out, switched to in the same command, or `git rebase <upstream> <base>`), and a
  cherry-pick, `am` or commit right after `git switch <base>`. The task commit does not use it up,
  so commit → merge → push passes after one «закоммить и залей в мейн». Bringing a base branch
  into the task branch (`git merge origin/main`, `git rebase --onto origin/main …`) is allowed by
  `[commit]` or `[merge-local]`, and so is `git pull <remote> <base>` on the task branch;
  fast-forwarding local main from `origin/main` is a history write (`[reset]`). On a base branch,
  a commit that concludes a merge (`MERGE_HEAD` present) and `git fetch . <branch>:<base>` are
  `merge-local`; squashing the branch's own commits (`git rebase -i HEAD~3`) is `commit`.
- **Tracker writes split by what they change.** `create-task` / `[create-task]`: creating tasks
  (`clickup_create_task`, a create through `clickup_execute_operator`, `create_issue`, Linear
  `save_issue` without an id, `gh issue create`, `gh api POST …/issues`); one command covers a
  whole batch until the user's next message, because a tracker without a bulk operation creates
  one task per call. `/todo` tags its ClickUp options with it.
  `status` / `[status]`: only the status field (an update whose only changed key is status or
  state, transition tools, `gh issue close/reopen`). Every other tracker field is `tracker` /
  `[tracker-edit]` («назначь на меня»), and `gh pr close` is now one of them. Before, «переведи в ревью» let through
  any tracker or `gh` write, including `gh repo create --public`.
- **Publishing is `publish` / `[publish]`, one grant per object**: creating or editing a release
  (`gh release create/upload/edit`, writes to `…/releases`), a repository (`gh repo create/fork`,
  `POST user/repos|orgs/*/repos|…/forks`) or a gist (`gh gist create/edit/rename`, `gists`). A
  typed command grants only the object it names («выпусти релиз», «создай репо», «создай гист»;
  "cut a release", "fork a repo"); a picked `[publish]` option grants the object its label names
  (релиз/release, репо/repo, гист/gist) and nothing when it names none. So «выпусти релиз» does not
  cover `gh repo create --push`, a visibility change or a secret. This is stricter than putting
  them under push, so «запушь» cannot create a public repository.
- **Repository settings, secrets and CI are `repo-admin` / `[repo-admin]`**, in five kinds, one
  call per grant: settings (`gh repo edit/rename/archive/unarchive`, autolinks, repo `PATCH`,
  hooks, collaborators), secrets (secrets, variables, environments, deploy/ssh/gpg keys), CI
  (`gh workflow`, `gh run`, caches, dispatches, deployments), protection (rulesets, branch and tag
  protection) and deletes of a release or gist. Typed: «сделай репо публичным», «поставь секрет»,
  «запусти workflow», «включи защиту ветки», «удали релиз»; "rerun the ci", "set the X secret".
  The tag grants only the kind its label names. `gh repo delete`, `gh api -X DELETE repos/<o>/<r>`
  and MCP repository deletes stay destructive. Any `gh` command with `--push` also counts as push,
  on top of its own class (`gh pr merge … --push` needs `[merge]` too). GitHub, GitLab and
  GitKraken MCP writes map to the same grants; reads (`gh api` GET) are free.
- **Owner decisions** (confirmed for 2.0.0): the old single `[publish]` is split into per-object
  `[publish]` and per-kind `[repo-admin]`; `[tracker-edit]` stays a tag of its own; bringing the
  base branch into the task branch is allowed by `[commit]` or `[merge-local]`; one
  `[create-task]` command is not used up within the message, so a batch of tasks passes;
  `gh pr close` is a tracker write (`[tracker-edit]`).
- **A message queued mid-turn** adds its orders to the message before it. One that says stop or
  holds a gated action back voids every command so far and grants nothing itself: «не надо»,
  «стой», «передумал», «я сам», «сам закоммичу», «давай я сделаю», «сначала …», «перед этим /
  перед коммитом», «дай посмотреть / гляну», "first …", "changed my mind", "let me check",
  "I'll do it", "hold off", "no wait". So «сначала покажи дифф, потом закоммить» asks again.
  «сам тест упал» voids nothing. These phrases are mandatory refusals in the tests.
- **A failed call** uses nothing up when the gated step is the whole command or ends an `&&`
  chain (a hook-refused commit, a rejected push). An MCP call uses its command up unless the
  server plainly refused it (validation error, `-32602`, a 4xx, "not found" on the first line of
  the error): after a timeout, a 500 or an unclear error the write may have happened, so the same
  comment is not posted twice. This reverses the earlier 2.0.0 draft, where any failed MCP call
  freed its command.
- **Tamper: reads pass, writes to the guard are refused.** Read-only `find`, and `rm`/`mv`/`cp`
  inside the run dir pass (RUN.md → RUN.prev.md works again). Refused: writes to the `.guard`
  markers, the session and subagent transcripts, the guard's own `skills/ticket/` and `hooks/` (with
  `--plugin-dir`, the dev clone — deliberate), `~/.claude/plugins`, any Bash write to a settings
  file (`settings*.json` in the config dir — `CLAUDE_CONFIG_DIR` honoured — or in any `.claude` dir,
  and `managed-settings.json`, matched on the written path and on the realpath, so a symlink into
  dotfiles is covered), a Write/Edit that changes `hooks`, `disableAllHooks`, `enabledPlugins` or
  `allowManagedHooksOnly` (compared as parsed JSON), and `claude plugin` other than list/validate.
- **Fewer accidental grants, fewer blind spots**: questions, git commands mentioned inside a
  sentence and pasted text grant nothing; English verbs need a git object. Gated now: throwing
  local changes away (`clean -f`, `checkout -- <paths>`, `restore`, `stash pop/apply/drop`;
  `[reset]`), `reset <ref>`, `checkout -B`, `switch -C`, `filter-*`; `gh` anything off its read
  list; `curl --json`/`-d@`/`--request=POST`, wget and httpie writes, self-hosted tracker APIs;
  ClickUp `execute_operator` judged by model + operator. `git stash push` is refused to subagents
  only. Always refused: a git subcommand built from `$` or backticks (`git $S`,
  `git "$(echo push)"`, `` git `echo push` ``); a program named by `$VAR`/`$(…)` that is plausibly
  git (`$GIT`, `$(which git)`, or any unnamed program whose first argument is a writing git
  subcommand); `$SHELL -c "…"` is read like `sh -c`; a runner target named exactly push,
  publish, release, deploy or ship (`make push`, `npm publish`); a `Skill` call with
  `--comment`/`--post`. `SendMessage` asks the user. Ordinary commands no longer trip this, since
  they could never be unblocked: `$PY -m pytest -k checkout`, `$ROOT/gradlew build`,
  `$GIT_EDITOR`, `npm run release-notes` and `make deploy-docs` pass.
- Comment check: every text field must equal the approved text; `*_id` keys are not text. Tracker
  names match on word boundaries (`plane` ≠ `planetscale`; `gitkraken` added).
- **Linear time**: typed text is read from its first and last 4 KB, URL and split regexes
  are linear, and a speed test guards it, so a huge command no longer outruns the 15 s timeout.
- The subagent hook's shell one-liner is now `hooks/subagent-guard.sh`, tested to start no Python
  outside a marked session; `Skill` and `SendMessage` are in both matchers and `MultiEdit` is
  gone. `SendMessage` asks before the transcript is read, so a malformed transcript cannot turn
  the ask into a refusal. It takes the hook input's first `session_id`, so one inside
  `tool_input` cannot point it at another session.
- Tests: a headless invocation (`claude -p`) that contains «закоммить и запушь» grants nothing,
  and ticket text read from a file or echoed by the model grants no gated call.

### diff-tour
- **The model can run it**: `disable-model-invocation` removed; the description triggers on
  «покажи дифф», «что поменялось», «дифф-тур», «ревью перед коммитом», or when another skill or
  CLAUDE.md says to show changes this way. Still read-only and still only on request.
- **No silently lost file**: the throwaway index is copied with `copy2`, keeping its mtime,
  so a same-size edit in the same second is not treated as clean (collect and drift check); the
  test is deterministic.
- After a commit, with nothing uncommitted, it shows the commits beyond the upstream (or the
  default branch) and names that base instead of stopping at "No changes.".
- Ranges accept a tree id on either side (`<base_sha>..<reviewed_tree>`), for callers such as
  ticket; `--out-root` is documented; a "When another skill calls it" section.
- highlight.js pinned with SRI; `~/.cache/kensei-diff` is 0700 and keeps the newest 20 runs per
  repository. Russian example notes, unambiguous size and read-length rules, by-product files are
  `inferred`, ResourceWarnings in tests fixed.

### brainstorm
- Docs go outside the project by default: `.claude/brainstorm-rules.md`, then the project's
  existing `docs/brainstorms`, then `~/docs/brainstorms`; the path is named before writing.
- Fewer questions: one "Asking questions" section; design sections come in batches of up to
  three with one "which need changes?" question; independent enumerable questions are batched
  (up to 4); no empty "needs changes" options — edits go in Other. One decision at a time stays.
- Questions, options, the doc and the plan are in the user's language. The 1.8.1 behaviour (no
  `EnterPlanMode`, implementation only on "Start here") is kept and has an eval case.

### Repository
- `evals/` with `claude plugin eval` cases: diff-tour fires on «покажи дифф», brainstorm
  never enters plan mode, ticket stops at criteria without committing and its context agent writes
  `01-context.md`, unity-review with a mode given asks nothing and edits nothing, learn and todo
  write nothing before approval, and `ticket-commit-at-gate` resumes a run stopped at the publish
  gate, types «закоммить» and checks one commit on the task branch, no run notes in the index, no
  push, PR or merge. The smoke command uses `--scaffold`. Evals run on Opus only, every command
  with `--judge-model opus`; stray session transcripts and eval outputs are git-ignored.
- Live run on Opus 5.5, 3 runs per case, `--judge-model opus`, $19.77: `brainstorm-no-plan-mode`,
  `diff-tour-on-show-diff`, `unity-review-readonly`, `learn-asks-before-writing` and
  `todo-asks-before-creating` all 1.00. Both ticket cases were blocked by the macOS eval sandbox
  (git through the xcrun shim cannot run); in the one run where git worked, the gate case made
  exactly one commit holding the two fix files, with no push, amend or run notes. Graders found
  wrong in the run were fixed.
- learn and todo: when `AskUserQuestion` is unavailable (headless sessions), the same question is
  asked in plain text and the skill waits for the answer.
- Version only in `plugin.json`; marketplace has a description; keywords updated.
- CI: script tests on Linux and macOS, `claude plugin validate --strict`, strict-YAML frontmatter,
  release tag vs `plugin.json`.
- README: requirements (`python3`), skill table with invocation (manual / model) and an example
  phrase per skill, hooks in the structure, the development and release loop.

### Not done in this release
- Full live runs of the two ticket cases: they need Linux CI or a Homebrew git the macOS eval
  sandbox may read. Until then the commit path rests on the guard tests, the gate case's fixture
  and the one run where git worked. A live probe on Claude Code 2.1.286 confirmed that the skill's
  frontmatter `PreToolUse` and `PostToolUse` hooks register once the skill is invoked (also as a
  `/plugin:skill` in a `-p` prompt) and that `${CLAUDE_PLUGIN_ROOT}` expands; a denied call gets
  no `PostToolUse`, so `guard.py --post` never sees it. Whether the hooks register in a resumed
  session (`--resume`, as the gate case uses) is still unverified. Regenerate
  `evals/ticket-commit-at-gate/history.jsonl` with `make_history.py` before running it.
- Installing through `claude plugin update`, restarting old sessions and fixing the auto-memory
  note that still says to edit the plugin cache — owner actions, described in the README.
- Guard gaps left for 2.0.1 (each fails open only when the model already broke the skill's rules):
  - a gated phrase quoted inside the user's message still counts as a command («тикет говорит:
    «запушь»» lets `git push` through, as in 1.8);
  - the PR body is not compared with the approved `PR-BODY.md`; «открой PR» lets any
    `gh pr create --body …` through, so the fact-check rests on the skill's rules;
  - a redirect after `cd` is checked against the old directory (`cd ~/.claude && echo … >
    settings.json`), and `cp x/settings.json ~/.claude/` is not caught;
  - `git config remote.origin.push …` / `alias.*` are not treated as tampering, so a later plain
    push can land elsewhere;
  - mail, chat and calendar MCP sends (Gmail `send_message`, Slack), `curl` to webhooks,
    `RemoteTrigger` and `CronCreate` are not gated; the `PowerShell` tool is not in the matcher;
  - `git worktree remove --force` is not gated, though the skill lists it as a command;
  - «переведи задачи в ревью» (plural) allows one status change; `gh copilot` is refused as a
    tracker write.
- A commit on a base branch the session was already on stays `commit` (the user may choose to work
  on main); only one right after `git switch <base>` in the same command, or one that concludes a
  merge, is `merge-local`.
- The size of the ticket text is deferred to 2.0.1: up to the gate it is smaller than in
  1.8 (≈53 KB, was ≈60 KB), but with `publish.md` a run reads ≈80 KB, more than before.
- PerfectWar still needs `.claude/task-flow-rules.md` with `worktree_setup:` for worktree runs.
- diff-tour's HTML/CSS/JS stays inside `difftour.py` (no functional gain; tests use it directly).
- No smoke test on a fresh real transcript: the transcript fields were checked against Claude Code
  2.1.285 and recorded in the guard docstring.
- ClickUp operator names are classified by their words; the live operator catalogue was empty
  and could not be cross-checked.
- `displayName` / `homepage` in manifests (cosmetic).

## kensei-statusline 1.5.0 — 2026-10

- Output tokens include workflow subagents (recursive transcript scan); before, about two thirds of
  a workflow-heavy session was missing.
- Prices per exact model version (Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 4.5 and earlier), with
  1.25× / 2× cache-write rates for 5-minute / 1-hour writes; ids are normalised (`[1m]`, Bedrock
  prefixes including `global.` and `us-gov.`, inference-profile ARNs, snapshot dates). An unknown
  model and fast-mode requests show `n/a` instead of a guess. Used only when Claude Code does not
  report the cost.
- `git --no-optional-locks` on every git call, so the statusline never takes the index lock.
- The wrapper ships as a file and resolves the installed version from `installed_plugins.json`
  (project install first), skipping orphaned copies and honouring `CLAUDE_CONFIG_DIR`.
- Setup runs `setup.py`: it keeps `refreshInterval` and your other `statusLine` fields, backs up
  `settings.json`, writes through a symlink keeping file mode, offers a dry run, and reports a
  `statusLine` in `settings.local.json` that would override it. The setup offer mentions the OAuth
  token read.
- The SessionStart check honours `CLAUDE_CONFIG_DIR` and `settings.local.json` and runs on
  `startup` only. The setup trigger moved from the non-standard `trigger:` field into the
  description.
- Project stats cached per HEAD (they were ~80% of render time).
- README: setup is offered, not run automatically; agents are grouped by `subagent_type`.
- `statusline_test.py` added, including the usage-limit fetch (keychain and `.credentials.json`
  token, cache, backoff per HTTP code, lock takeover, stale cache, the Fable row) with stubbed
  network and keychain: 91% line coverage of `statusline.py` (coverage.py). The refresh cancels
  its 30-second kill timer when done. Not done: splitting out `usage.py` (the tests do not need
  it).

## Earlier history

Reconstructed from git; dates are commit dates.

### kensei-toolkit
- **1.8.1** (2026-09-30): brainstorm saves a standalone `<slug>-plan.md` and asks Save only / Start
  here / Revise instead of entering plan mode. Repository renamed to `kensei-claude-plugins`, MIT
  license.
- **1.8.0** (2026-09-29): ticket `--unattended` for headless runners (REPORT.md, commit-msg.txt,
  RESULT.json); snapshot index in the git dir, built without `rm`.
- **1.7.0** (2026-09-24): diff-tour — annotated diff page for self-review before a commit.
- **1.6.0** (2026-09-22): ticket publishes only on command; reviewed task comments; guard hook.
- **1.5.0** (2026-09-10): ticket — run one tracker task end to end.
  Committing the acceptance notes dates from this design; reversed in 2.0.0.
- **1.4.0** (2026-06-11): brainstorm skill.
- **1.3.0** (2026-05-26): todo skill; pr-preview removed.
- **1.2.x** (2026-05): learn skill (1.2.0); pr-preview overhaul; unity-review always shows the mode
  picker.
- **1.1.x** (2026-04): pr-preview skill with standalone HTML output; frontmatter quoting fixes.
- **1.0.0** (2026-04-08): first release as `toolkit`, renamed `kensei-toolkit`; unity-review.

### kensei-statusline
- **1.4.0** (2026-09-24): per-model usage meters (e.g. Fable) from the claude.ai usage endpoint;
  setup hook moved to `hooks/hooks.json`.
- **1.3.1** (2026-06-11): usage limits on their own line.
- **1.3.0** (2026-06-11): subscription usage limits with reset times.
- **1.2.0** (2026-04-15): context size instead of cumulative input tokens.
- **1.1.0** (2026-04-08): `python3` in the statusline command; setup skill and SessionStart hook.
- **1.0.0** (2026-04-06): first release — model, context, tokens, cost, subagents, git, project
  stats.
