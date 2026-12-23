---
name: mf
description: "Execute the full merge flow on the current set of implemented changes. Use when the user says /mf, 'merge flow', 'do the merge flow', or indicates they're done with changes and ready to merge."
---

# Merge Flow

Execute the **Merge Flow** as defined in the project's CLAUDE.md. This is the complete sequence: work-log, worktree, commit, push, PR, squash-merge, cleanup, and work-log update.

## Instructions

When invoked, execute ALL steps of the Merge Flow from CLAUDE.md in sequence **without pausing for confirmation**:

1. Create work-log: `work-logs/YYYY/MM-month/YYYY-MM-DD-<topic>/overview.md` with worktree path and branch name in the header
2. Create worktree (if not already in one): `git worktree add ../abuilder-<branch> -b <branch>`, then surface `Run \`/rename <branch>\` to align the session chip with the new worktree.` on its own line
3. Copy modified files from main to worktree, then commit in the worktree
4. Push branch (from the worktree): `git push -u origin <branch>`
4.5. **Branch on top of latest `main`** — see Step 4.5 below
4.6. **Fleet-wide silo-coverage check** — see Step 4.6 below
4.65. **SQL EXPLAIN gate** — see Step 4.65 below
4.7. **Out-of-VCS dependency check** — see Step 4.7 below
4.8. **Run the test suite — hard gate, blocks PR creation on failure** — see Step 4.8 below
4.9. **Update or create the Jira ticket — hook-enforced** — see Step 4.9 below (In Review transition happens after step 7)
5. Create PR:
   ```bash
   awscc create-pull-request \
     --title "<concise title>" \
     --description "## Summary\n<description>\n\n## Work Log\n/code/vault/work-logs/..." \
     --targets repositoryName=abuilder,sourceReference=<branch>,destinationReference=main
   ```
5.5. ~~Gotcha checker~~ — **retired 2026-10-19** (see Step 5.5 below); go straight from step 5 to step 6
6. **Run both reviews in full, at the same time**: A = `/code-review high --max-findings all <branch>`, B = the bot's 3-hunt review: its posted review where the bot covers the PR (abuilder, since `mode: all`), else `/review-pr <PR> --dry-run`. Fix nothing until both return — see Step 6 below
6.5. **Review comparison** — table in the worklog, one row in study 2 (`review-comparison-study-2.md`); assessment at 40 rows — see Step 6 below
7. Squash-merge with a meaningful commit message (auto-generate, do NOT ask to confirm):
   ```bash
   awscc merge-pull-request-by-squash \
     --pull-request-id <PR_ID> \
     --repository-name abuilder \
     --source-commit-id <COMMIT_SHA> \
     --commit-message "$(cat <<'EOF'
   <Title: concise summary of what changed>

   <1-3 sentences: why this change was made and what it affects>

   Jira: ASB-<n>
   EOF
   )"
   ```
7.5. **First-exercise check** — see Step 7.5 below
8. Cleanup — see critical rules below
9. Update work-log with PR ID, final commit SHA, set status to Completed

Skip any step that is already done (e.g. already in a worktree with committed changes → go to push).

## Step 4.5: Branch On Top Of Latest `main` — Run Before PR Creation

Catches cross-window-overlap conflicts at the cheap resolution venue:

```bash
git fetch origin main
git merge-base --is-ancestor origin/main HEAD || \
  (git rebase origin/main && git push --force-with-lease)
```

Up to date → ~1s no-op. Behind → the rebase + `--force-with-lease` resolves at branch level instead of failing at squash-merge time. CodeCommit's squash-merge refuses merge commits on the source branch, so a reactive `git merge origin/main` does not help; rebase is the only correct fix. Origin: `/code/vault/work-logs/2026/04-april/2026-04-26-merge-flow-preflight-check/overview.md`.

## Step 4.6: Fleet-Wide Silo-Coverage Check — Run Before PR Creation

Fires when the diff touches any silo-keyed routing config in `airflow-dags/daily_test/` (today `daily_test_warehouse_sizes.csv`; tomorrow any file with the same silo-keyed rows). Run the protocol in `/code/vault/context/fleet-warehouse-coverage-check.md`. PASS → continue. FAIL → **block**, surface the missing warehouses, decide provision-vs-drop-the-rows, re-run. Guards the 2026-04-27 regression where 6 unprovisioned warehouses took down 5 of 18 routed silos overnight.

## Key Rules

- **Never** leave the default "Squashed commit of the following:" merge message
- Commit message title: concise summary of what changed
- Commit message body: 1-3 sentences explaining why and what it affects
- Do not pause between steps to ask for confirmation
- If there's an existing worktree with uncommitted changes, use it rather than creating a new one
- Ask if the user wants a paired work-log only if one doesn't already exist for this work

## Step 4.65: SQL EXPLAIN Gate — Run Before PR Creation (ASB-4763)

Fires when the diff touches `airflow-dags/`, `iceberg_athena/`, `sp/` or `schema/`. Renders every Snowflake statement the changed DAGs submit, for every silo that runs them, in both regions, and compiles each with `EXPLAIN` on the matching account. Catches the SQL that compiles for most silos and fails for one silo or one region (a column missing on an EU mirror, one silo's older table layout, a bad render). From the worktree root:

```bash
/usr/bin/python3 -W ignore -m scripts.explain_gate.gate
```

- Exit 0 and `FAIL=0` → continue. **Exit 1 → block**: fix the SQL or the live schema (an out-of-VCS DDL is step 4.7's job), re-run.
- **Exit 2 → the gate could not check** (`ERROR` lines: a connection failed, a session timed out, a 390114). Not a finding about the SQL, and not a pass: fix the connection, re-run, do not merge on exit 2.
- `UNCOVERED <file>` lines: the file changes SQL no source renders. Not a block. Say in the PR's Testing section what checked that SQL (a dev-database run, a rendered EXPLAIN by hand), or add a `Source` for the DAG in `scripts/explain_gate/sources.py` in the same PR.
- `SKIP` lines are statement kinds EXPLAIN cannot take (CALL, COPY, BEGIN). `NOTE` lines are compile errors the DAG heals itself before the statement runs: a source table the DAG treats as optional, a table it CREATEs IF NOT EXISTS, a column it ADDs (a PR that adds a mirror column compiles against the live table, which is not widened yet). Read each NOTE once; a NOTE that names a column the PR did not add is a real finding.
- Needs the laptop's keypair profiles in `~/.snowflake/connections.toml` (`default` = US, `eu` = EU). Compiles as that user's role, so an Airflow-side privilege gap is not seen. Takes about 80 s for `--all` (491 statements, six connections side by side).
- `--render-only` prints the SQL with no connection; `--all` runs every source; `--source <name> --region <r>` narrows; `--report <path>` writes JSON lines.

Origin: ASB-4763 (2026-10-28), the `unchecked-change` cause class: 12 of 20 tickets were compile errors seen first in production (ASB-3811 class).

## Step 4.7: Out-of-VCS Dependency Check — Run Before PR Creation

Code review only sees the diff, and the diff only sees version control. When a change retires, replaces, re-points, or renames an object whose **dependents are not in the repo**, the review structurally cannot catch the breakage. This step closes that hole.

### When it fires

The branch diff does any of:
- Suspends, drops, or stops scheduling a **Snowflake Task** (or adds Airflow code that "replaces" one)
- Replaces/renames an **SP, table, or view** that Snowflake Tasks, Balaji's crons (his Mac / aspantemp2), or Artemio's QuickSight SQL might call
- Renames/removes **secrets, IAM-referenced resources, S3 paths** consumed by name outside the repo

### Procedure

1. **Snowflake Task graphs:** `SHOW TASKS IN ACCOUNT` on the matching account(s) — read the silo's region from `config.py` first; dual-region silos (e.g. silo66) need BOTH accounts. Inspect `predecessors`/`task_relations` for children chained `AFTER` the retired task. A suspended parent silently stops its children; a dropped parent orphans them (`CHILD_BECAME_ROOT`) and they cannot be re-chained.
2. **Unknown callers of SPs/tables:** cross-walk `ACCOUNT_USAGE.QUERY_HISTORY` (90d) for the object name; `user_name='FMUSER' AND client_application_id LIKE 'JDBC%'` indicates Balaji-cron consumers.
3. **Dashboard consumers:** grep `/code/artemio-vault/Resources/` for the object name (QuickSight SQL).
4. **Disposition:** every dependent found must be (a) migrated in the same change, (b) re-scheduled/re-created, or (c) explicitly accepted as retired — surfaced to the user, never silently dropped.

PASS → continue to step 5. Findings → surface to the user with the dependent list and proposed disposition before creating the PR.

Origin: ASB-3038 (2026-06-11) — the daily_proc Airflow migration suspended `SILOxx_DAILY` Tasks without enumerating children; all 31 `SILOxx_SIZER_BUILD` tasks (`AFTER SILOxx_DAILY`) silently stopped, and sizer counts decayed for ~2 weeks toward client-visible zeros. Gotcha #11 in `/code/vault/context/airflow-dag-gotchas.md` covers the Task-specific trigger; this step is the general rule.

## Step 4.8: Test Suite — Run Before PR Creation

**This is the primary test gate for abuilder.** There is no automatic CI. Both CodeBuild
projects are manual and webhook-less (`airflow_docker` → `airflow/buildspec.yml`,
`airflow_deploy` → `airflow/buildspecdeploy.yml`), and DAG/test code reaches production via
the **git-sync sidecar**, which polls the repo and never touches either pipeline. If merge
flow doesn't run the tests, nothing does before the code is live.

### Procedure

From the worktree root:

```bash
python3 -m pytest tests/ -q
```

**On this laptop, run it as `~/.venvs/abuilder-py312/bin/python -m pytest tests/ -q`** (2026-12-22).
That environment is Python 3.12 with `apache-airflow==2.11.2`, the same pair production runs, so an
import that fails in production fails here too. On main `3a11fd12` it gave 8,341 passed, 178 skipped
and 1 failed; the 1 is `tests/test_api_data_sync.py::test_the_builder_vocabulary_reads_the_mirror_only_for_synced_silos`,
which passes when its file runs alone (test-order dependence, not yet fixed). Package list:
`~/.venvs/abuilder-py312/requirements.lock.txt`. The older fallback follows.

Fallback: `/usr/bin/python3 -m pytest tests/ -q` (2026-10-06). Bare `python3`
now resolves to Homebrew 3.14, which has no pytest, so the command above dies with
`No module named pytest` before collecting a test. That is a missing interpreter, not a red
suite and not a pass; `/usr/bin/python3` (3.9.6) is the one with the dev deps.

- **PASS** → continue to step 5.
- **FAIL** → **block**. Do not open the PR. Surface the failing output to the user, fix it,
  re-run until green. This is a hard gate.
- **Deps missing** (`ModuleNotFoundError` at collection) → `pip install -r
  airflow/requirements-dev.txt`, then re-run. That file is deliberately self-sufficient:
  those two commands take a clean interpreter to a green suite, verified in an empty venv.

### Rules

- **Always run the WHOLE suite**, never just the files in the diff. The 2026-08-12
  regression was a `sys.modules` stub leaking *across* test modules: every file passed in
  isolation, and the failure only appeared when all modules were imported into one process
  in collection order. Per-file runs are structurally blind to it.
- **Skip only if the diff cannot affect Python behavior** — e.g. a pure `.md` or `.sql`
  change with no `.py`, `conftest.py`, or requirements edit. When unsure, run it; the suite
  takes ~5s.
- **Do not silence a failure by narrowing scope** (`-k`, `--ignore`, `-x`). If a test is
  genuinely wrong, fix or delete it in the same change and say so in the PR.

### What this step does NOT cover

Three interpreters are in play and **none of the test runs use production's**:

| Interpreter | Where | Runs |
|-------------|-------|------|
| ~3.9 (laptop) | this step | pytest |
| 3.11 | CodeBuild `standard:7.0` | pytest |
| **3.12** | `apache/airflow:2.11.2` | **what production actually executes** (3.8.19 / 2.8.4 until ASB-3486, 2026-10-13) |

So code that passes on 3.9 and 3.11 can still break on 3.12 (modules removed in 3.12, such as
`distutils` and `imp`), passing this gate and CodeBuild, then failing at DagBag import in prod — where the DAG **silently disappears from
the scheduler** rather than erroring loudly. `airflow/buildspec.yml` covers this with a
`compileall` step against the real base image, but that only runs on a manual AirflowDeploy.

If a diff adds syntax you're unsure about, check it directly:

```bash
docker run --rm -v "$PWD":/src --entrypoint python apache/airflow:2.11.2 \
  -m compileall -q /src/airflow-dags
```

`airflow/buildspec.yml` runs the same pytest command in its `pre_build` phase as a backstop,
so a red suite can't ship inside a built image. Keep the two in sync — if the invocation
changes here, change it there. That buildspec has a `SKIP_TESTS=1` escape hatch for incident
response covering its dev-dep install and its pytest run — the two steps that can fail for
reasons unrelated to the hotfix in hand. Its **DAG syntax check is deliberately not
bypassable**: it is the only automated place DAG code meets the production interpreter,
and its one external dependency (pulling the base image) is shared with `docker build`, so
skipping it could never unblock a hotfix that would otherwise succeed.

**This step has no hatch and is always mandatory.** The asymmetry is deliberate: skipping in
the buildspec only lets an already-merged, already-gated commit reach the image during an
incident, whereas skipping here would let unreviewed code through.

Reference: `/code/vault/dev-setup/testing.md` ·
`/code/vault/work-logs/2026/08-august/2026-08-12-pytest-stub-leak-collection-failure/overview.md`

## Step 4.9: Jira Ticket — Update or Create, Then In Review After Merge

Every merge flow leaves a ticket behind: it **updates** the ASB ticket for the work, or **creates** one.
Nothing merges without one. Rule set by Akpanoluo 2026-09-17, after four idle-time warehouse changes
(PRs 4438, 4455, 4467, 4471) merged with no ticket and had to be back-filled under ASB-3906.

### Before the PR (so the key can go in the PR description and commit message)

1. **Find the existing ticket.** Look in the conversation, the worklog frontmatter/body, and the branch
   name (`ASB-3878-shared-bi-warehouse`). If none, search: `project = ASB AND text ~ "<distinctive term>"
   AND updated >= -30d`. One ticket per change; a change that finishes an existing ticket updates it.
2. **Otherwise create one** (`createJiraIssue`, project `ASB`, type Task or Bug): body follows
   `/code/vault/context/jira-ticket-conventions.md` (`contentFormat: "markdown"`, 2–3 sentence summary plus
   1–2 sentences per change, no session internals), exactly one theme label, and
   `assignee_account_id` = Akpanoluo (`712020:00a2bf82-a0a7-4caa-b7a6-39731362bbff`), since merge-flow work
   is his and the ASB default would assign Jose. Set `parent` if the work belongs to an open epic.
3. Put the key in the PR description (`## Jira` line) and plan the squash-commit trailer below.

### At squash-merge (step 7)

The commit message ends with a trailer line, above any `Co-Authored-By`:

```
Jira: ASB-3909
```

`/Users/akpanoluo/code/scripts/merge-ticket-guard.py` (PreToolUse on Bash, registered in
`~/.claude/settings.json`) **denies** any `merge-pull-request-by-*` command without a `Jira: ASB-<n>` line.
An ASB id mentioned elsewhere in the message does not count. There is no bypass: finding or creating a ticket
takes seconds, and the hook cannot tell a hotfix from a forgotten step.

### After the merge succeeds

4. **Transition the ticket to In Review** (`getTransitionsForJiraIssue` → the `In Review` id; it was `41`
   on 2026-09-17). Leave a ticket that is already Done as Done.
   Leave a ticket in **Waiting for Customer** (status On Hold, transition `71`) there when its deploy
   still waits on a blocker, and comment the squash SHA. Status-to-column map:
   `/code/vault/context/jira-ticket-conventions.md` "Statuses, board columns and transition ids".
5. **Comment** the PR id and squash SHA in one line (`addCommentToJiraIssue`, markdown).
6. Moving to **Done** is not part of merge flow; it happens when the change is verified in production
   (the step 7.5 first-exercise check, or a later measurement).
7. Record the key in the worklog `overview.md` (step 9).

The hook checks only that a key is cited; it cannot read Jira status. Steps 4–5 are the part it can't see,
so don't skip them.

## Step 5.5: Gotcha Checker — RETIRED 2026-10-19

Retired by Akpanoluo at the first 40-row review assessment. In 43 counted merge flows
(2026-10-06 → 10-19) it fired 27 times and every fire was a false positive; it caught nothing
either review missed. Three real findings in gotcha-library classes were caught by the reviews
while the checker stayed silent. Assessment: `## Assessments` in
`/Users/akpanoluo/code/vault/context/review-comparison-ledger.md`. The runner and checks stay in
`gotcha-checks/` for reference and the gotcha library stays a reading document; nothing runs them.
Its ideas for pattern checks go to Jose Cabal-Ugaz as proposed `.review/checks/` (the ledger's
`## Preflight candidates`).

## Step 6: The Two Reviews — Run Both In Full, At The Same Time, Before Squash-Merge

Changed 2026-10-20 (Akpanoluo): both reviews run **in full**, and their comparison is
**study 2** (`/Users/akpanoluo/code/vault/context/review-comparison-study-2.md`). Study 1
(`review-comparison-ledger.md`) is closed at row 48; it compared the `/code-review:code-review`
plugin against a local `/preflight --full`, which starts only **one** hunt. Jose Cabal-Ugaz's
point is that the bot's full review runs **three**. Study 2 tests both sides at full strength.

**A — Claude `/code-review`, full.** From the worktree, run the built-in skill as shipped:

```
/code-review high --max-findings all <branch>
```

- Pass the **branch name** as the target. `origin/main...HEAD` is resolved in the session's
  checkout, which can be the main tree: there the diff is empty and the review finds nothing
  (2026-10-20, PR 4899).

- Run it through the Skill tool (or a sub-agent whose only job is to invoke it). The skill runs
  its own reviewers. **Never shortcut it**: a session that "reviews the diff itself" because the
  diff is small is not this arm, and the row is void (2026-10-20, PR 4901: the sub-agent skipped
  the reviewers on a one-line diff).
- It posts nothing (no `--comment`, no `--fix`). Its findings come back in the session; copy them
  into the worklog table.
- `high` + uncapped is the arm Jose's bench scored best for `/code-review` (`code-review-all`).

**B — the bot's full review, 3 hunts.** First read the repo's entry in `repos.json` ("Which form
B takes" below). **abuilder is `mode: all` (seen 2026-12-22): the bot posts its own review on
Akpanoluo's PRs a few minutes after step 5, and that posted review is B.** Wait for it and read it
(`aws codecommit get-comments-for-pull-request --profile dev --pull-request-id <PR>`). Run the dry
run below only where the bot does not cover the PR, or on a commit pushed after the one it read:

```
/review-pr <PR id> --dry-run --profile dev
```

- This is exactly the bot's review on a covered author's PR: checks, playbook pass, **three**
  hunts, grouping and cut. It posts nothing. Record the hunt count the run reports.
  (Until 2026-12-22 this section said that abuilder's bot does not review Akpanoluo's PRs. That
  was stale: PR 6107 merged on A and a dry run while the posted review, 3 ⚠, sat unread.)
- `git-remote-codecommit` may be missing from PATH: prepend `~/Library/Python/3.9/bin` for the
  command. The `claude-bot` profile does not exist on the laptop; `--profile dev` only reads.
- `/preflight --full` is no longer a merge-flow step: locally it runs one hunt, so it is the weak
  form of B. Use `/preflight` (checks only) before step 5 when you want a fast description and
  checks pass; it does not count as arm B.

### Procedure

1. **Start A and B in the same turn**, on the same commit, as soon as step 5 is done.
   **Run A in the main session, never in a fork or a sub-agent** (2026-12-22). In a fork the
   skill runs as one session without its reviewer sub-agents: on the 18 forked rows of study 2
   (from 12-10), A fell from 6.2 to 2.0 real findings per round and returned zero findings four
   times, while B did not change. Confirm that A's reviewers ran and write "A reviewers
   confirmed" in the study row; a row without it does not count.
2. **Fix nothing until both have returned.** Each must see the same commit (2026-10-06: a fix
   landed while the hunt was reading the worktree, and that comparison was lost).
3. **Apply the findings policy to the union of A and B:**
   - No real issue → squash-merge. Do not pause.
   - Minor (style, nit, small bug, missing edge case, description claim) → fix in the worktree,
     commit + push (or `awscc update-pull-request-description` for description-only), then merge.
     Do **not** re-run the reviews. Do **not** alert the user.
   - A finding that predicts a change in row count, data volume or cost is not minor until it
     is measured. Run the query first, then rate it (PR 5401, 2026-11-17: rated minor without
     a measurement, merged, reverted the same day).
   - **Significant** (the PR does not do what it claims, a new bug worse than the old, a broken
     contract: API, data schema, downstream consumer) → STOP and surface to the user.
   - A `BLOCK` from B's checks that is a false positive is noted with its reason; its fix is a PR
     to `.review/checks/`, never a silent skip.
   - **Exception: the merge needs someone else's approval** (today only arctag, to Balaji;
     abuilder and lal-pipeline merge through this flow with no outside approval). Then the "no re-run" rule above does not apply: fix,
     push, and run A and B again on the new commit, round after round, until a round returns
     **0 issues**. Only then ask for the approval. A reviewer's time costs more than a
     review round (rule set 2026-11-05, PR 5151). Record each round's counts in the worklog.
     - **0 issues** = B has 0 ⚠ and 0 ▫, and A has no correctness bug in code the change
       actually runs (the configs and paths the rollout uses). Repeats of a point already
       dismissed with a reason, style, naming, comment layout and design ("altitude") opinions
       do not count. `--max-findings all` never returns an empty list, so "0 findings" is not
       the bar.
     - **Limit: 3 rounds** (was 4 until 2026-12-22). If round 3 still has an issue, stop and
       bring it to Akpanoluo with the round table; do not start round 4. Stop sooner when every
       new finding of a round is in code that an earlier round added: more rounds then review
       the loop, not the change.
     - **Keep the scope.** A fix answers its own finding. Do not harden paths no config uses:
       on PR 5151 about half the findings in rounds 7–12 were in code earlier rounds added.
4. **Write the `## Review comparison` table into the worklog**:

   | Finding | A: `/code-review` | B: checks | B: playbook | B: hunts | Real? |
   |---|---|---|---|---|---|

   One row per distinct finding, `raised` / `no` per column, and in `Real?` the verdict with the
   fix or the reason it was a false positive. Judge against the code and the live system, not by
   which arm raised it. Add a line for anything neither arm could see.
5. **Append one row to study 2** (columns are in the file) and count the rows. At counted row 40,
   run the assessment that the file's `## Questions` section defines, in that same merge flow,
   and report it before squash-merge. Until then, no commentary on the comparison in chat.

**Which form B takes — read the repo's entry in `~/Repositories/pr-review-bot/repos.json`
before step 6** (`git -C ~/Repositories/pr-review-bot pull` first; coverage grows, e.g.
quicksight joined 2026-11-02 in `mode: all`):

- **Bot covers the author** (`mode: all`, or the author is in `authors`): the bot posts its own
  review on the PR, and that posted review is B. Read it
  (`aws codecommit get-comments-for-pull-request`, the repo's account profile). If a commit
  changed the code after the commit the bot read (`afterCommitId`), also run
  `/review-pr <repo>#<PR> --dry-run` on the final commit; the profile comes from `repos.json`.
  Never merge without reading the posted review (2026-11-03: quicksight PR 157 merged on A
  alone while the bot's ✋/⚠ sat unread).
- **Repo covered, author not** (a repo in `mode: authors` that does not list him; none on
  2026-12-22, every repo is `mode: all`): the dry run above is B.
- **Repo not in `repos.json`, or no `.review/` folder**: B does not apply; run A alone, say so,
  and do not write a study-2 row.

For non-abuilder repos on GitHub, A is the same command; B applies only if the bot covers the repo.

Citations: CodeCommit does not render github.com permalinks, so cite `path/to/file.py:42-45`.

Installed from `~/Repositories/pr-review-bot` (`~/.claude/skills/review-pr` and
`~/.claude/skills/preflight` are symlinks into the clone's `skill/` folder);
`git -C ~/Repositories/pr-review-bot pull` picks up Jose's updates.

## Cleanup — Run Every Step From The Main Repo

**Always `cd` to the main repo before cleanup.** If the shell's cwd is inside the worktree when `git worktree remove` runs, the directory is deleted under it and all subsequent commands fail with "No such file or directory".

Run cleanup as **separate commands**, not a single chained `&&` line:

```bash
cd /Users/akpanoluo/code/abuilder
git push origin --delete <branch>
git worktree remove ../abuilder-<branch>
git branch -D <branch>
git fetch origin main
git diff --name-only HEAD   # list main-tree edits; empty → skip to git pull
```

For each file the last command lists, discard it **only if** its working copy already equals the merged version:

```bash
git diff --quiet origin/main -- <file> && git show HEAD:<file> > <file>   # not `git checkout --`: a deny rule blocks it (2026-12-22)
```

Then do the same for untracked files that the merge adds (a new file made in the main tree and copied to the worktree in step 3 stays untracked here, and blocks `git pull` with "untracked working tree files would be overwritten"):

```bash
git ls-files --others --exclude-standard   # list untracked files
# for each listed file:
git cat-file -e origin/main:<file> 2>/dev/null && \
  [ "$(git hash-object <file>)" = "$(git rev-parse origin/main:<file>)" ] && rm <file>
```

An untracked file that `origin/main` does not have cannot block the pull — leave it alone. One that `origin/main` has with different content — keep it, list it for the user, and stop before the pull.

Then `git pull`.

Files edited in the main tree before the worktree existed block `git pull` with "local changes would be overwritten". A file whose working copy matches `origin/main` is safe to discard: the squash merge already contains it. A file that still differs belongs to someone else — another window, or an edit this merge did not carry. **Never discard it, and never run `git checkout -- .`** (it reverts every uncommitted file in the main tree, including other windows' live work). Leave it in place, list it for the user, and let `git pull` succeed or fail on its own. If the pull fails, surface the conflicting files and stop.

## Step 7.5: First-Exercise Check — Run After Squash-Merge, Before Cleanup

Formerly the "weekend-run check". Reframed 2026-09-13: the risk it guards is a change whose **first
run against production data** happens unwatched (Balaji, ASB-3033, 2026-05-27). The weekend is only
one way that happens, and projecting the next slot when the change has already run is noise.

Ask in order; stop at the first that applies:

1. **Already exercised?** The merged code has run against production data in a same-interval rerun
   or replay that completed and was compared to an oracle (snapshot, Snowflake twin, EXCEPT-zero).
   → Report the run ids and outcome. **Stop.** No next-run projection, no invite.
2. **Can it be exercised now?** The DAG binds a window the merge did not change (e.g. a manual
   `presales_weekly_iceberg_*` trigger gets the same weekly `data_interval_end` as the slot run and
   `reload_ade=false` reuses the mirror), or a snapshot oracle can be taken before a rerun.
   → **Rerun now and gate on it.** A replay today beats a calendar invite for next weekend.
3. **Neither.** For every affected DAG (enumerate per-silo consumers of a shared template from
   `config.py`), compute the next scheduled run that picks up the merge (git-sync ≈ 5 min) and the
   expected completion clock time (mean of the last 7–14 successful runs added to next-run start;
   `check-dag` or `QUERY_HISTORY` by `QUERY_TAG`), both in America/New_York. Weekend completion →
   report dag_id, next-run, expected completion, and offer a **Google** calendar invite at completion
   (never ms365). Weekday → surface the same three facts, no invite. Paused DAGs → note and skip.

If the user says to skip the check, skip it. Memory of record: `feedback_weekend_run_checkin_after_merge`.
