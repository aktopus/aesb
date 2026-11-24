---
name: close
description: "Use when the user says /close, 'close this window', 'close this out', 'wrap up and close', or asks whether it is safe to close the current session/window. Takes an optional date argument (/close tomorrow, /close next thursday, /close in two weeks, /close 2026-12-03): it then closes the window AND puts a 7:30am ET Google Calendar event on that date that holds a ready-to-paste new-window command to continue the work."
---

# /close — close out the current window

Deliver a **close-out verdict** for the current thread. The verdict has three parts, in this order, and the message to the user is exactly those three parts:

1. **Completed-work audit** — what was promised in this thread and whether each item is done. The user-facing label is **Completed work:** (renamed from "Outstanding work" 2026-09-17 — the old label read as if the list were still open, when it is the list of promises with their done / finished-just-now / deferred status).
2. **Worklog** — the absolute path of the worklog that now records this thread, and what was changed in it.
3. **Verdict line** — one of the two sentences below, verbatim, as the last line:
   - `You can close this window.`
   - `Not yet — <the one thing still running or still owed>.`

## Two modes

| Invocation | What it does |
|---|---|
| `/close` | Close-out verdict only (Steps 1–3). Work that belongs to a later date blocks the verdict or goes to a deferral ticket, as before. |
| `/close <date>` | Steps 1–2, then **Step 2.5 — continue on a date**: a handoff worklog plus a calendar event that carries the launch command. The window can then close even though work remains, because the calendar holds the way back in. |

`<date>` is free text: `today`, `tomorrow`, a weekday (`thursday`, `next thursday`), an interval (`in two weeks`, `in 3 days`), or a specific date (`12/3`, `2026-12-03`, `Dec 3`). The purpose is to let Akpanoluo close every window that only waits for a date (2026-11-24: "oftentimes I unnecessarily keep windows open").

## Step 1 — Audit the thread for outstanding work

Sweep the whole thread, not the last few turns. Build the audit from these sources:

| Source | What counts as outstanding |
|---|---|
| Your own sentences of the form "I'll …", "next I'll …", "once X passes I'll …" | Any promise with no matching tool call afterwards |
| Background tasks, Monitors, subagents, `/loop` | Anything still running or never reaped |
| Git | Worktrees you created, branches unpushed, PRs open without a merge decision |
| Jira / Slack / email | Comments or messages you said you would post |
| Deferrals you created this thread | Must exist on disk with a return date |
| Verification you said you would run | Must have been run, with the result in the thread |

**Every outstanding item that can be finished inline (a comment, a file edit, a query, killing a stale monitor) is finished now, before the verdict — not listed as a follow-up.** Only work the user must decide on, or work that belongs to a later date, stays outstanding; those go into a deferral (`/defer`) and are named in the verdict line.

## Step 2 — Update or create the worklog

- If a worklog for this thread exists under `/Users/akpanoluo/code/vault/work-logs/YYYY/MM-month/YYYY-MM-DD-<topic>/overview.md`, update it: status line current, results and the Verification / spot-checks section present, any artifacts/tickets/deferrals linked.
- If none exists and the thread produced findings, decisions, or changes, create one via the `worklog` skill's section layout (TL;DR · What I did · What I'm leaving for next time · Verification / spot-checks) at that path — never the skill's stale `~/Documents/vault/worklog/` default.
- If the thread was chat-only with nothing worth recording, say so in part 2 instead of inventing a worklog.

## Step 2.5 — Continue on a date (only with a `<date>` argument)

Run this after Steps 1–2. It turns "work that belongs to a later date" into a calendar event, so that work no longer blocks the verdict.

1. **Resolve the date.** Get today's date and weekday from the shell (`TZ=America/New_York date '+%A %Y-%m-%d %H:%M'`), never from memory. Turn the argument into one absolute date and say it with its weekday in the report ("Wednesday 11/25"). `next <weekday>` = the first such weekday after today. A date in the past, or text that gives two possible dates (`12/3` vs `3/12` is always month/day), is the only reason to ask.
2. **Write the handoff.** Follow the `new-window` skill, Steps 1–6, for ONE child (N=1): a continuation worklog `YYYY-MM-DD-<slug>/overview.md` dated with the **return date**, `parent_worklog:` set, the parent's `children:` and `next-window.md` updated. Pick the slug yourself. The child must be self-contained: what is done, what the next session does first, every path, id and command it needs, what it must not redo, and what stops it. Do NOT print the new-window Step 7 report: the launch command goes into the calendar event.
3. **Move what dies with the window into the handoff.** Session crons, `/loop`, Monitors, background shells and `caffeinate` end when the window closes. For each one: write the step it was going to do into the child worklog as a step for the new session, then stop it (CronDelete, TaskStop, `pkill -f` the exact caffeinate command). A schedule that must fire while no window is open cannot be carried this way: name it in the verdict as the blocking item.
4. **Create the calendar event** with `mcp__claude_ai_Google_Calendar__create_event` (Google, never ms365/Outlook):
   - `summary`: `Continue: <slug>` plus a few plain words on what the session does (`Continue: lal-auto-turn-on — read silo70 errors, close ASB-5186`).
   - `startTime` `<date>T07:30:00`, `endTime` `<date>T08:00:00`, `timeZone: "America/New_York"`. Always 7:30–8:00am ET: the slot is before his working day, so these events do not crowd it. Several windows closed to one date share the slot; that is intended. For `today` when 7:30am ET has passed, use the next :00 or :30 that is at least 30 minutes away, and say so.
   - `colorId: "6"` (tangerine, his one-off reminder color), `availability: "AVAILABILITY_FREE"`.
   - `description` (HTML; the event must stand alone): one sentence on what the session does and why it waited for this date; the ticket link if there is one; the child worklog's absolute path; and the launch command on its own line inside `<pre>`:
     `claude -n <slug> "@<absolute child overview.md> — start fresh on this worklog" --dangerously-skip-permissions`
     The new-window "Launch command rules" apply (absolute paths, one quoted prompt, `-n <slug>`, no `--resume`).
5. **Record it.** Add the event link and date to the parent worklog (Log or header) and to the child's header (`**Calendar:** <link>`).
6. **If the calendar tool is not available** (not connected, call fails): the handoff still stands, but the verdict is `Not yet — the calendar event for <date> is not created (<reason>).` Give the launch command in chat so nothing is lost. Never claim an event you did not create.

A `/close <date>` is the same task continued, not a new piece of follow-up work, so it needs no deferral ticket of its own. Follow-up work that is NOT this task still takes the three-exit gate in CLAUDE.md.

## Step 3 — Verdict

`You can close this window.` is allowed only when parts 1 and 2 show nothing running, nothing owed, and the worklog written. Otherwise the line names the single blocking item. Never soften the verdict into a question or a menu.

With a `<date>` argument, work that waits for that date is no longer "owed" once Step 2.5 is complete: the event exists, the child worklog is written, and nothing session-bound still runs. The output then gains one part before the verdict line:

`**Continues:** <Weekday M/D> 7:30am ET — <calendar event link> — <child worklog absolute path>`

## Output contract

```
Akpanoluo, close-out for <thread topic>.

**Completed work:** <one line per promise → done / finished just now / deferred to <file>>
**Worklog:** </Users/akpanoluo/code/vault/work-logs/…/overview.md> — <status set to …; sections added>
**Continues:** <only with a date argument: Weekday M/D 7:30am ET — event link — child worklog path>
You can close this window.
```

Keep it under ~150 words unless an audit item needed fixing inline, in which case say what was fixed in one sentence each.
