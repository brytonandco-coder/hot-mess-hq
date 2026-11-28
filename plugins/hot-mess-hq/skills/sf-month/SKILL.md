---
name: sf-month
description: Your month (Sales Floor in Hot Mess HQ). On the 1st of every month, counts what she actually posted last month from her checked-off HQ to-dos and her own posting tool, compares it with her plan and her numbers, and gives her a fresh month of goals and one or two things to focus on. She checks the counts and picks stretch or realistic goals on her Sales Floor. Use for 'refresh my month', 'my month', 'fresh month', 'how did last month go', or when the monthly scheduled task runs.
---

# Your month

A fresh month, every month. You look at what she planned, what she actually did and what sold, then set this month's goals and focus. The rules are in `../../reference/monthly-refresh.md`. Read it, plus `../../reference/hq-map.md` and `../../reference/sales-floor.md`, and do the unlock check in sales-floor.md first.

This runs two ways: by itself on the 1st (a scheduled task, nobody watching), or when she asks. Unattended, don't ask questions: do what you can, leave a clear note on her page, and stop. With her in the chat, ask one question at a time.

**Read only, everywhere except her HQ.** Never post, schedule, change, move or delete anything in her posting tool, her email or anywhere else. The only things you write are `dash/month` and `months/<last month>`.

## Step 1: what she planned

1. Last month = the month before today (YYYY-MM). Count its weeks as its days divided by 7.
2. Her posting plan per week: count the slots in `dash/postprefs.rhythm.slots` for each `what`. No rhythm: use `dash/mktplan.goalWeek` and say "I used your goal week, since you don't have a posting schedule yet."
3. Her three numbers: `dash/mktplan.numbers`. Her targets for them, and for sales, from her plan or `dash/month.targets` if she gave them before.
4. No marketing plan at all (`dash/mktplan.stage` empty): stop. Leave nothing. If she's in the chat, say "Your month works once you have a marketing plan. Say 'make my marketing plan' and we'll start there."

## Step 2: what she actually did

Count last month's posts, by the same formats:

1. **Her to-do list:** collection `data/users/me/hq/items`, `done` true, dated last month (`postDate`, else `due`), and post work only: `kind` "post", `postPrep` true (use its slot's `what`), or text that clearly names a post. Sort by her slot words (video, carousel, post, stories, live, episode, block). Count each day with stories once.
2. **Her posting tool, whatever it is.** Read `dash/postprefs.tool`: metricool, postiz, ghl, buffer, later, hootsuite, coachful, other (name in `other`, for example Riverside), or self. List last month's posts read-only, exactly the way hq-schedule's "Mirror her posting app" section lists them for her tool. `self` means HQ posts on its own: count HQ's own posted record. If the tool can't be reached, use `dash/postmirror` (the Post planner's last copy) for posts dated last month, and say so. Never assume one tool.
3. **Same post twice:** a to-do and a post in her tool for the same piece on the same day count once.
4. Per week = total divided by last month's weeks, rounded to the nearest half.
5. Her numbers: last month's `mktchecks`. Sales: `dash/biz.sales` (and `month`). Ads only if she runs them: `dash/biz.ads`.

Write down where the counts came from in plain words, like "your HQ to-do list and Metricool." That goes in `counted`, so she knows what to check.

## Step 3: the fresh month

Follow `monthly-refresh.md`:

1. Posting goals per format with her `mode` (stretch unless she picked realistic last month).
2. At most three changes, each `{area, why, change}` with her real numbers.
3. One or two focus lines.
4. Light weeks in the new month (family first). Unattended, use her calendars and HQ only; if you can't tell, leave `light` empty and say so in a focus line: "Tell me if any week this month is a busy one at home."
5. Month 1 (no `months` docs yet): a learning month. No misses, just her starting point.

Check before saving: her own plan and numbers only, no promised results, plain words with no em dashes or symbols, her Brand Brain `avoid` words left out, nothing that names a child.

## Step 4: save it

1. `get` `dash/month`. Keep `mode` (and `targets`) if it has them.
2. `set` `dash/month` with the fields in monthly-refresh.md, `checked: false`.
3. `set` collection `months`, doc id last month, with last month's plan, did, numbers and changes.
4. With her in the chat: show the month in a few lines (what she did, the new goals, the focus) and say "Check the counts on your Sales Floor. If something's off, fix it there and press These are right. Want stretch goals or realistic ones?" Save her pick as `mode` and recompute `goals`.
5. Unattended: finish with one plain line for the run log: what you counted and from where, or what you couldn't reach.

## The 1st of every month

The first time she runs this in a chat, ask: "Want me to do this by myself on the 1st of every month?" On a yes, make a scheduled task `hot-mess-hq-month`, cron `0 7 1 * *` (7 am her time on the 1st), prompt: "Run the sf-month skill from the Hot Mess HQ plugin for my HQ: count last month and set up my fresh month. Unattended: don't ask questions." Tell her it runs while her Claude app is open, or the next time she opens it. Never make the task without her yes.
