---
name: defer
description: Review, graduate, or close LEGACY deferral files in /code/vault/deferred/ when the user asks for the deferral queue by name or picks an action on a file (graduate to ticket / close / drop). Never creates a file. "Defer this" / "this is follow-up work" means a Jira deferral ticket per CLAUDE.md Deferrals Workflow (three-exit gate), not this skill.
---

# Defer skill

> **Superseded for new work (2026-09-06, noted here 2026-11-05).** A deferral is a Jira deferral ticket (ASB, assignee Akpanoluo, Start date = return date, description opening `**Deferral ticket** from ASB-<source> …`). Do not write a new file into `/code/vault/deferred/`. The file procedure below applies only to the legacy files already there; each one graduates through the three-exit gate when touched and is then deleted.

This skill reviews the legacy deferral files. It never creates one and never extends one.

**Location:** `/Users/akpanoluo/code/vault/deferred/` (flat). Legacy files are named `YYYY-MM-DD-<topic>.md`.

## Frontmatter of a legacy file

```yaml
---
title: <human-readable topic>
surfaced: YYYY-MM-DD                # when the deferral was written
surfaced-by: "[[...]]"              # optional: worklog/PR/meeting that spawned it
return-date: YYYY-MM-DD             # when the item was due for review
priority: medium                    # low | medium | high
status: open                        # open | in-progress | done | dropped
reviews: []
---
```

## Review operation

Run it when he asks for the deferral queue by name, or picks an action on one file. No hook raises
these files: the session-start hook is unregistered, and `scripts/deferral-returns-check.sh` lists
the due files only when it is run by hand.

Each file that is touched leaves through the three-exit gate in CLAUDE.md "Deferrals Workflow",
and then the file is deleted. If he picks no action for a file, leave that file as it is.

### close
The work is done, or it can be done now. Do it, record it in the work-log of the current task,
and delete the file.

### drop
The work is not worth doing. Say why in the work-log, and delete the file.

### graduate to ticket
Create the deferral ticket as exit 3 of the gate specifies (project, assignee, theme label, parent
epic, Start date = return date, the description opening, the cost of not doing the work). Summarize
the file body in the description. Link the ticket from the source work-log header, then delete the
file. If the work already has a ticket in In Review, name that ticket and delete the file.

## Aggregate next-day-check files

A legacy file named `YYYY-MM-DD-next-day-checks.md` holds several one-query checks. Run each
check's query. A pass needs only a line in the work-log. Fix a failure inline when that is possible;
otherwise it becomes a deferral ticket, one ticket per unrelated failure. Then delete the file.

For Snowflake `QUERY_HISTORY` filters in these checks, use a rolling lookback
(`start_time >= DATEADD(hour, -24, CURRENT_TIMESTAMP())`), never `start_time >= CURRENT_DATE`:
the MCP session timezone can differ from the one you assume.

## Dates

Use today's real date (`date +%Y-%m-%d`). Do not guess dates.
