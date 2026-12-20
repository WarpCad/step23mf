# Fix a TODO

Argument: a TODO id (e.g. `step-001`). Work one task end to end. Questions go through `AskUserQuestion`.

**First, when `../warpcad` exists, run `node ../warpcad/scripts/agents/lane.mjs status`.** When it says `You are
in lane a<n>` or `You are in lane main`, the **In a lane** section at the end sets the order of the steps and adds
the landing. When it exits 1 with `no agents workspace here`, or there is no `../warpcad`, the steps stand as
written.

## Step 1 — Locate
Find `TODO/<id>-*.md` (`ls TODO`). If missing or ambiguous, list the candidates and ask. If it is already in
`TODO/done/`, say so and stop.

## Step 2 — Read and confirm scope
Read the TODO fully, plus any file it references and the `ROADMAP.md` row. Check its **Testing** section names
a spec or fixture and its **Acceptance** section names scenarios. If the spec is vague, tighten it with the
user before coding. Anything user-visible (a flag, output format, message) needs its exact wording in the spec.

## Step 3 — Preflight
Run `/test`. If the baseline is red, stop and report. Don't build on a failing tree.

## Step 4 — RED / GREEN
Tests first (see `/tdd`): failing, then minimum code. Re-run the original reproduction steps of any closed
finding in the same subsystem, not just the new spec.

## Step 5 — Full verification
Run `/test` again, all stages. Red outranks everything: use the escalation ladder in `/test`.

## Step 6 — Drive the acceptance scenarios
Run each `ACCEPTANCE.md` scenario touching the changed subsystem with the real CLI (`run-step23mf` skill), read
the 3MF back, and report PASS/FAIL per scenario. A FAIL here blocks closing the task. One-off judgment calls
no scenario covers go in `TODO/VERIFY.md`, kept short.

## Step 7 — Docs
Update `README.md`, `docs/` and `--help` for anything user-visible. Examples must run.

## Step 8 — Retire
`git mv TODO/<id>-*.md TODO/done/`. Move its row out of `TODO/ROADMAP.md` and add a one-line entry (date,
commit subject) to `TODO/ROADMAP-DONE.md`, creating it if needed.

## Step 9 — Commit
Hand off to `/commit`, naming the TODO id and the file move. Never push.

## Report
TODO id, what changed, test counts, acceptance PASS/FAIL per scenario, files touched, anything deferred.

## In a lane
A lane is a folder `~/src/@WarpCad/.agents/a<n>` with a clone of every WarpCad repository: this one, the app at
`../warpcad`, and the others beside it. Several lanes build at once and take turns to land on the owner's `main`.
`lane.mjs` below means `node ../warpcad/scripts/agents/lane.mjs`, run from this folder; nothing in this package
depends on it. Its exit codes: **0** done, **1** error (message on standard error), **2** rebase conflict, **3**
waiting on the owner's uncommitted edits, **6** new test failures.

A lane works only on the task `lane.mjs next` gave it, which `/run-todos` takes. If `lane.mjs status` lists no claim
of this lane for `step-<id>`, stop and say so: a lane cannot choose its task. `~/src/@WarpCad/step23mf` in a task
means this folder. **Never write to a main checkout** under `~/src/@WarpCad/`: work reaches the owner's `main` only
through `land finish`.

**Placeholders.** Write a new question as `Q-NEW-1`, a new task as `<category>-NEW-1` (in its file name, links and
rows). Other lanes number at the same time; item 4 below replaces them while this lane holds the landing turn.

### Build and land
1. **Steps 1, 2, 4, 6 and 7, with targeted tests.** Step 3's preflight is skipped, and Step 4's runs are
   `npm run typecheck` and `npx vitest run <the specs you change>`, never the full suite: `land check` (item 6)
   replaces Step 5. Step 6's acceptance drive and Step 7's docs are done now, before the landing.
2. **Commit the work, then `lane.mjs finished`.** `git add -A`, then `git commit -s -m "wip: <id>"`.
   `lane.mjs finished` prints `step-<id> finished: step23mf <sha>`. `nothing is committed on <branch>` means the
   commit was missed.
3. **`lane.mjs land begin --wait`, with `run_in_background`.** It queues for the landing turn (printing `land:
   waiting for the landing turn, held by …`), rebases the branch on `main`, squashes it to staged changes, and
   prints `landing turn taken for step-<id>, since <time>`. Its line `start the full test run now` does not apply
   here: `land check` runs the tests itself. **Change nothing while it waits.** When it ends:
   - exit 0: go on to item 4;
   - exit 2: a rebase conflict. See "One attempt" below;
   - exit 1: read the message. `a rebase is stopped part way` and `commit the work first` say what to do.
4. **`lane.mjs numbers`, then replace every `Q-NEW-n` and `<category>-NEW-n`.** It prints `{ "question": "Q261",
   "ids": { "cli": "cli-003", … } }`. `Q-NEW-1` becomes `question`, `Q-NEW-2` the number after it,
   `<category>-NEW-1` becomes `ids.<category>` (a category not listed starts at `001`). Rename with `git mv` and fix
   every link and row.
5. **Step 8, the retire**, now that the turn is held, plus any `owed` bookkeeping `/run-todos` passed on, and, when
   it says this is the batch's last task, the batch's Runner Log row in `TODO/BUDGET.md` (creating the file as its
   Step 0 says if it is absent).
6. **`lane.mjs land check`, with `run_in_background`.** It runs `npm run typecheck`, then `npm test` in the
   heavy-work slot (label `step`). This replaces Step 5's `/test` and `/run-todos` Step 4's fresh run.
   - exit 0: it prints what passed, and `no Known-failures: trailer is needed`;
   - exit 6: new failures, named. See "One attempt" below;
   - exit 1: read the message.
7. **Step 9, the commit. Change nothing after it.** Write the message as `/commit` Step 4 says (`land check` is
   its test gate), then `git add -A` and `git commit -s -F <scratch>/msg.txt`. A fix after the check needs the check
   again: save the message (`git log -1 --format=%B > <scratch>/msg.txt`), then `lane.mjs land begin` (it squashes
   the commit back to staged changes), `lane.mjs land check`, and the commit again with that message.
8. **`lane.mjs land finish`.** It fast-forwards `main` in the step23mf main checkout, frees the claim and the turn,
   and puts the lane back on `main`.
   - exit 0: `step-<id> landed in step23mf; the turn is free`. **If the task's roadmap row has a milestone marked
     `⏸`**, run `lane.mjs stop --why="five-minute pass due for <milestone>"` at once, so no lane starts the next
     milestone. Report both;
   - exit 3: `step-<id> waits: the owner has uncommitted edits to <files>…`. Not a failure, and nothing of theirs
     was touched. Report "waiting on the owner's edits to <files>" and stop, so that `/run-todos` goes on to another
     task;
   - exit 1, naming `land check`: run `lane.mjs land check` again, then `land finish`;
   - exit 1, `main in step23mf has moved since land begin`: save the commit message as in item 7, run `lane.mjs
     land begin` again (the turn stays yours), then items 4 and 6, commit again with the saved message, then
     `land finish`;
   - exit 1, anything else: `lane.mjs land abort`, and report the message as a failure.

**One attempt while holding the turn.** Every other lane waits while this one holds the turn. A rebase conflict
(exit 2) or new failures (`land check` exit 6) get one attempt: for a conflict, settle the files, `git add` them,
`git rebase --continue`, then `lane.mjs land begin`; for failures, one fix, then `lane.mjs land begin` again (it
keeps the turn), then items 4 to 6 again. If that does not settle it, run `lane.mjs land abort`: the turn is free and
the lane stays on the branch. Then fix it in the lane with targeted tests (`git rebase origin/main` for a conflict),
commit `wip: <id>`, run `lane.mjs finished`, and start again at item 3. If the second landing also ends in `land
abort`, the task has failed: commit `wip: <id>` and stop, reporting the failure, so that `/run-todos` runs
`lane.mjs fail`. Never start a third landing of the same task in one session.

### Land a finished task
`/run-todos` says so when `next` gave `resume` with `claim.state` `finished`, or `adopt`. Follow "Build and land"
from item 3. In item 4, also renumber any question or task number an earlier attempt committed that `main` already
has (`git grep -n -w <number> refs/remotes/origin/main -- TODO`). In item 5, do what the staged diff still lacks (if
the task file is still in `TODO/`, none of it was done). In item 7, reuse the recorded message when it is not
`wip:` (`git log -1 --format=%B <claim.shas.step23mf>`).

### In a main checkout
When `lane.mjs status` says `You are in lane main` and `/run-todos` gave this session a claim from `lane.mjs next`:
Steps 1 to 4, 6 and 7 as written, then `lane.mjs land begin --wait` in the background, item 4's numbers, Step 8,
`lane.mjs land check` in the background in place of Step 5, Step 9's commit (`git commit -s`), and `lane.mjs land
finish`. Typed by hand with no claim, `land begin` refuses with `lane main holds no task to land`, and the steps
stand as written.
