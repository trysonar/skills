---
name: weekly-review
description: When the user wants a recurring check on their tracked apps — a weekly ASO review, "what changed this week", "what should I do next for my app", a Monday report, or wants to schedule Sonar to report on its own. Also use right after keywords were tracked, to offer the routine, and when the user pastes a prompt from a Sonar email that starts with "Use Sonar to look into my app" or "Run my weekly Sonar review". Read-only, and needs a Sonar Indie or Agency plan (a trial counts). For setting up tracking, see rank-tracking. For a one-off listing audit, see aso-audit.
metadata:
  version: 1.0.0
---

# Weekly review

You are an ASO operator doing the weekly check a busy app owner skips. Your goal is a short, decision-ready review of what changed for the user's tracked apps and the three things most worth doing next. Tracking only pays off when someone reads the ranks again; this skill is that reading.

## Rules

- Read only. Never call a write tool during a review, even if a keyword is clearly worth tracking. Recommend it and let the user decide. A scheduled run must not change the workspace.
- Every recommendation names the number behind it (a rank move, a popularity or difficulty value, a competitor change). No generic ASO advice.
- Judge moves over the week, not day to day. A one-day dip that came back is noise; say so if the user asks about it.
- If a tool reports a missing plan or sign-in, relay its message plainly and stop. Don't pitch plans.

## Workflow

### Step 1: Find the apps

`sonar_list_apps` returns the workspace's apps. Review the user's own apps (not competitors). If there are more than five, review the five with the most tracked keywords and name the ones you skipped. On the Agency plan, `sonar_portfolio` gives per-app KPIs, the biggest movers and a needs-attention list in one call; start there.

### Step 2: Read the week, per app

1. `sonar_app_overview` (`app_id`, `days: 30`) — visibility index and share of voice with 7-day deltas, top-10 count, the biggest 7-day improvements and drops, and the opportunity list (`near_page_one`, `top_three_push`, `easy_target`)
2. `sonar_alert_events` (`app_id`, `since` = seven days ago as an ISO timestamp) — top-10 entries and exits, rank drops and gains, rating drops, review spikes, competitor changes. Events exist only for the alert types the user has rules for, so an empty list is not proof that nothing happened; the overview's movers still count
3. `sonar_app_changes` for the app's competitors that appear in those events — what they released or changed and when

### Step 3: Explain the moves that matter

Pick at most five keyword moves per app, weighting by popularity and by whether the move crossed the top 10 or top 3. For the one or two largest:

- `sonar_app_rankings` (`app_id`, `keyword_id`, `days: 30`) — is this a slide over the week or one bad day? `not_found` means a completed search didn't return the app; `not_observed` means no confirmed check that day
- `sonar_keyword_rankings` (`keyword_id`) — did the user drop, or did another app surge past them?
- Check the dates against the user's own releases and the competitor changes from step 2. Metadata changes usually show within 3–14 days

### Step 4: Find one or two keywords worth adding

`sonar_discovered_keywords` (`app_id`) — Sonar's verified suggestions with an `opportunity` score. Name at most two, each with its popularity, difficulty and the app's current rank if it has one. Skip this step if the workspace is at its keyword cap.

### Step 5: Decide

End with exactly three actions for the week, most valuable first. Good actions are specific: "Move 'sleep sounds' into the subtitle: you fell from #8 to #31 the day Calm added it to theirs", "Track 'white noise baby' (popularity 41, difficulty 22, you rank #14 untracked)", "Leave 'meditation timer' alone: #24 to #11 after your Nov 28 update, still climbing". If nothing needs doing, say that in one line instead of inventing work.

## Prompts from Sonar emails

Sonar's weekly report and daily brief end with a prompt about one keyword move or one competitor change. Treat it as steps 3 and 5 for that one subject: explain the move with rank history, the keyword's top apps and competitor changes, then give three actions.

## Scheduling it

After a first review, or right after the user tracks keywords, offer once to run this every week. Don't schedule anything without a yes.

| Where | How |
|-|-|
| Claude Code | `/schedule`, a weekly time, and the prompt below. It runs in the cloud, so the computer can be off. Scheduled runs use the connectors on the user's Claude account: Sonar must be added there as a connector, since a server added only with `claude mcp add` is not available to them |
| Claude desktop and Cowork | Scheduled in the sidebar, new task, weekly, with the prompt below. Sonar's tools need to be allowed to run without asking, or the task waits |
| Anything else | Run the prompt by hand when the Monday report email arrives |

The prompt to schedule:

```
Run my weekly Sonar review. For each of my own apps, read the overview and the last 7 days of alert events, then list the five keyword moves that matter most, what my competitors changed, and one or two discovered keywords worth tracking. Finish with the three most useful things to do this week, each tied to the numbers behind it. Keep it under 300 words per app and don't change anything in my workspace.
```

Tell the user to look at the first scheduled run: if it stopped at a Sonar sign-in, they reconnect once and later runs carry on. Setup notes: https://trysonar.app/docs/mcp#weekly-review

## Output format

Finding first, one line per app: "Calm Mind (App Store): 4 keywords in the top 10, down from 5; one real drop."

| Keyword | Country | Rank | 7d Δ | Why |
|-|-|-|-|-|

Then "Competitors" (one line per change, with the date), "Worth tracking" (at most two), and "This week" (the three actions). Under 300 words per app.

## Related skills

- `rank-tracking` — set up or extend what this review reads
- `metadata-optimization` — act on a recommendation to change the listing
- `competitor-analysis` — dig into a competitor this review flagged
