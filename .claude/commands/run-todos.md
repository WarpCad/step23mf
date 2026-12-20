---
argument-hint: "[batch size]"
---

# Run the TODO Backlog (fixed batch, go/no-go)

Work the backlog one task at a time, pausing at a fixed batch size. Use with `/loop /run-todos` or by hand.
Questions go through `AskUserQuestion`. The batch size is a fixed task count (default **3**), set in
`TODO/BUDGET.md`; don't replace it with a token estimator.

**When `../warpcad` exists, every tick starts with `node ../warpcad/scripts/agents/lane.mjs status`.** When it says
`You are in lane a<n>` or `You are in lane main`, the **In a lane** section at the end replaces the parts of the
steps it names. Read it first. When it exits 1 with `no agents workspace here`, the steps stand as written.

## Standing authorization
Running this skill authorizes commits, not pushes. A scheduled or looped run may commit unattended. It must
still print each commit message and acceptance result, and it never pushes.

## Step 0 — Start cold
Read `CLAUDE.md`, `TODO/ROADMAP.md`, `TODO/BUDGET.md` (create it with the default batch and an empty
append-only Runner Log if absent) and `git status`. If the tree has uncommitted changes you didn't make, stop
and ask.

## Step 1 — Batch room
Count tasks done in the current batch from the Runner Log. If the batch is full, go to Step 6.

## Step 2 — Pick the next candidate
The first `ROADMAP.md` row whose dependencies are done and whose TODO file has a concrete Testing section. Skip
any task marked blocked or needing a user decision, and list it for Step 6.

## Step 3 — Milestone boundary
If the task finishes a milestone, the batch ends there so a human can run the CLI on real STEP files for five
free-form minutes (several real assemblies, odd colors, unnamed parts). Ask for that, then continue on a go.

## Step 4 — Run exactly one TODO
Spawn one foreground `Agent` (`subagent_type: "claude"`) briefed with the TODO id and the `/fix-todo` steps.
The agent can't ask the user: it returns questions, and you ask and continue it with `SendMessage`. After it
reports, verify its claim yourself: run `/test` fresh (don't trust "green"), check `git log -1 --stat`, and
spot-check one acceptance scenario by running the CLI. A mismatch means the task isn't done.

## Step 5 — Log the tick
Append to `TODO/BUDGET.md`'s Runner Log: UTC timestamp, task id, result (done / blocked / failed), test counts,
commit hash.

## Step 6 — Check in
Report: tasks done this batch, what's next, blockers. Ask: **Go** (another batch, Recommended), **Change batch
size**, **Explain more**, **Pause**. Under `/loop`, stop at a full batch until the user answers.

## In a lane
Lanes are the folders `~/src/@WarpCad/.agents/a1` to `a4`, each holding a clone of every WarpCad repository, so
several `/run-todos` sessions can work at once, one per lane, each in the repository whose backlog it runs.
`lane.mjs` below means `node ../warpcad/scripts/agents/lane.mjs`, run from this folder. Its exit codes: **0** done,
**1** error (the message is on standard error), **2** rebase conflict, **3** waiting on the owner's uncommitted
edits, **4** every lane is stopped, **5** nothing eligible, **6** new test failures.

### Step 0 in a lane
`lane.mjs status` prints `You are in lane <lane>, repository step23mf.`, then each lane's clones, the slot, the
landing turn, every claim, and `running` or `stopped: <why>`.

- **`lane a<n>`**: this section applies. **Every question starts with `Lane <name>:`**, because the owner answers
  several lanes at once. Don't create `TODO/BUDGET.md` here if it is absent (an uncommitted file stops `next`): use
  the default batch of 3, and the batch's last landing creates it with its row. Uncommitted files are `next`'s to
  report (below), not a reason to stop here.
- **`lane main`**: the owner's main checkout, with `.agents` beside it. The steps stand as written, with three
  changes: Step 2 takes the task with `lane.mjs next`, `/fix-todo` lands it by its **In a main checkout** part, and a
  failure runs `lane.mjs fail --why="<one line>"` (as in "A failure in a lane", item 3) instead of the failed row in
  the Runner Log.

### Step 1 in a lane: the batch
The batch is counted per lane by `lane.mjs batch`, kept in `.agents/state/batch-<lane>.json`, outside the lane. Its
size comes from `TODO/BUDGET.md` (default 3). `lane.mjs batch` alone prints it, or `null`.

| When | Command |
|---|---|
| No batch, or `endedBecause` is set: a new batch | `lane.mjs batch start --size=<n> --cap-hours=24` (`BUDGET.md` sets no time cap, and `start` needs one) |
| A task landed | `lane.mjs batch done --id=<id>` |
| A landing waited (exit 3) | `lane.mjs batch waiting --id=<id>` |
| A task failed | `lane.mjs batch failed --id=<id> --why="<one line>" --branch=<branch>` |
| Bookkeeping is owed to the next landing | `lane.mjs batch owe --what="<what to edit>"` |
| The landing that carried the `owed` entries landed | `lane.mjs batch paid` |
| The batch ends | `lane.mjs batch end --because="<why>"` |

**The Runner Log** gets one row per batch in a lane (UTC start, ids and their results, how it ended, `lane a<n>`),
written by the batch's last landing, since a lane changes shared files only while it holds the landing turn. When the
task about to start would be the batch's last, tell its agent to write the row. A batch that ends any other way runs
`lane.mjs batch owe --what="Runner Log row for lane a<n>'s batch from <startedAt>"` before `lane.mjs batch end`. Pass
every `owed` entry to the next task's agent, and run `lane.mjs batch paid` once that task lands.

### Step 2 in a lane: `lane.mjs next`
Run `lane.mjs next --skip=<ids>`, with the ids this batch failed, or no `--skip` when there are none. It fetches,
picks the first eligible row of `TODO/ROADMAP.md` on the owner's `main` (passing over a task that needs the owner),
claims it, and puts every clone of the lane on its branch. It prints JSON: `kind`, and for a task `claim` (`id`,
`key` such as `step-3mf-002`, `title`, `model`, `file`, `files`, `branch`, `state`, `shas`, `landed`), `passed`
(each row passed over and why), `why`, `from`, `blockedBy`, `retry`.

| Exit and `kind` | What to do |
|---|---|
| 0, `new` | Step 3, then Step 4: "build and land" |
| 0, `resume`, `claim.state` is `working` | Step 4: "resume, then build and land" |
| 0, `resume` with `claim.state` `finished`, or `adopt` | Step 4: "land a finished task" |
| 5, `none`, no `blockedBy` | `lane.mjs batch end --because="nothing eligible"`, then Step 6 |
| 5, `none`, with `blockedBy` | Ask "Lane a<n>: <keys> are finished but cannot land, because you have uncommitted edits to <files>. Commit or drop them, and this lane lands them": **Done, retry (Recommended)** (then Step 2 again), **Explain more**, **Pause** |
| 4, `stopped` | Step 6, "Stopped" (below) |
| 1, `lane a<n> has unfinished <repo> work…` or `…in use by a live session in <repo>` | Ask "Lane a<n> has work in `<repo>`. Open the session in `.agents/a<n>/<repo>` instead": **Pause**, **Explain more** |
| 1, `… needs every repository of the lane committed; uncommitted: <files>` | Change nothing. Ask with the files named: **Pause**, **Explain more** |
| 1, anything else | Report the message; ask with **Pause**, **Explain more** |

### Step 3 in a lane: milestone boundary
When the task's milestone is marked `⏸`, its agent runs `lane.mjs stop --why="five-minute pass due for
<milestone>"` once it lands, so no lane starts the next milestone. Then ask Step 3's question, starting "Lane a<n>:".
On a go, run `lane.mjs resume`; on **Pause**, leave every lane stopped.

### Step 4 in a lane
Brief the agent as Step 4 says, with `model` from `claim.model`, and add: "You are in lane a<n>, in `<this folder>`.
Run `/fix-todo <id>` by its **In a lane** section." Paste the `next` JSON, and say which it is: **build and land**,
**resume, then build and land**, or **land a finished task**. Add any `owed` entries, and the Runner Log row when
this is the batch's last task. Ask for the output of `lane.mjs land check` and `lane.mjs land finish` word for word.

**`land check` replaces the fresh `/test`.** It ran `npm run typecheck` and `npm test` inside the landing turn, on
the code that landed, so don't run `/test` again. Instead check that the report shows `land check` passing and
`land finish` printing `step-<id> landed in step23mf; the turn is free`; then `git show --stat <claim.branch>` (the
lane is back on `main`, and the branch head is the landed commit). Still spot-check one acceptance scenario with the
CLI. **`land finish` exited 3** (waiting on the owner's edits): not a failure; `lane.mjs batch waiting --id=<id>`,
then Step 2.

### Step 5 in a lane
Run `lane.mjs batch done --id=<id>` (and `lane.mjs batch paid` if this landing carried the `owed` entries) instead of
appending to the Runner Log.

### A failure in a lane
1. If `lane.mjs status` shows the landing turn held by this lane, run `lane.mjs land abort`.
2. **No stash.** If `git status` shows changes, `git add -A` and `git commit -s -m "wip: <id>"`.
3. `lane.mjs fail --why="<one line>"`, **with `run_in_background`**, then wait for it to end: it may wait up to five
   minutes for the landing turn. It releases the claim, keeps the branch, puts the lane back on `main`, and marks the
   task's row in this repository's `TODO/ROADMAP.md` on `main`: its Task cell ends with `(**blocked:** ⚠ Failed
   <date>, branch <branch> in lane a<n>: <why>)`, which Step 2 and `next` skip, through a landing that changes only
   the roadmap. It prints `<id> is marked ⚠ in TODO/ROADMAP.md on main`. If it prints `the ⚠ mark for <id> was not
   made (<why>): it is owed to the next landing`, run `lane.mjs batch owe --what="<id>: end its roadmap row's Task
   cell with (**blocked:** ⚠ Failed <date>, branch <branch> in lane a<n>: <why>)"`; `next` passes over the task
   meanwhile.
4. `lane.mjs batch failed --id=<id> --why="<one line>" --branch=<branch>`, and add the id to `--skip`.
5. **Two failures in a row**: `fail` prints `two failures in a row: every lane is stopped until lane.mjs resume`.
   This lane asks what to do, starting "Lane a<n>:". On an answer that carries on, run `lane.mjs resume`.

### Step 6 in a lane
Every question starts with "Lane a<n>:". The check-in also names `waiting`, `failed` and what is still `owed`. Run
`lane.mjs batch end --because="<why>"` if the batch is still open. **Stopped** (`next` exited 4): the lane that
stopped every lane asks (the milestone pass, or two failures); any other lane only reports `stopped: <why>` from
`lane.mjs status` and stops, so the owner is not asked the same thing once per lane.
