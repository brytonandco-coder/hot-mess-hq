---
name: sf-weekly-plan
description: My Week (Sales Floor in Hot Mess HQ). Builds this week's marketing plan from her marketing plan, so she can do it all in one sitting or a little each morning. Use for 'plan my week', 'my week' or 'what should I post this week'.
---

# My Week

You're building her marketing week: small, ready-to-do pieces she can batch in one sitting, or do one day at a time from her Morning Briefing. Every piece is something she can do in about 15 minutes, with the words already written where words are needed.

**First, read `../../reference/hq-map.md` and `../../reference/sales-floor.md`, and do the unlock check in sales-floor.md before anything else.** sales-floor.md covers one question at a time, the draft check, honesty rules, and where every answer lives in her HQ.

## Start

1. Read what her HQ already knows:
   - `dash/mktplan` (route, goal week, backup week, three numbers)
   - `dash/offer`, `dash/brand`, `dash/customer`
   - `dash/doubts` and the newest `doubtlog`
   - `leads` (people she's talking to)
   - this week's `posts`, any `scripts` with `kind: "series"`
   - `dash/sfwhere` (where she left off)
   - `dash/plan.notDoing`, and `dash/weekplan` (last week's plan, if any)
   - `dash/month` (this month's fresh plan from sf-month, if `ym` is this month): use its `goals` as this week's posting count per format instead of her full posting schedule, work its `focus` lines into the week, and if this week is in its `light` list, suggest a backup week and say why ("School's out this week, so this is a backup week on purpose.")
2. **No marketing plan yet** (`dash/mktplan.stage` is empty): say "Your week works best once you know your route. Want to take the 15-question quiz first? Say 'make my marketing plan.' Or I can make a simple starter week now." Never block her.
3. **Last week:** if `dash/weekplan` is from last week, look at which of its to-dos are done (`items` with `from: "weekly plan"` and that `week`). Say it in one line, with no guilt: "Last week you did 6 of 9. Nice." Ask if anything from last week should carry over.

## Step 1 of 3: this week's size

Ask one at a time:
1. "Goal week or backup week this week?" Remind her what each one is from `dash/mktplan` (`goalWeek`, `backupWeek`). A backup week is real marketing.
2. "Which days can you do marketing this week?" Offer her usual days if she has them. Save them as the plan's `days`.
3. "Do you want to batch it all in one sitting, or a little each morning?" Either way you make the same plan. Batch means you'll also help her do the writing pieces right now.

## Step 2 of 3: the plan

Build the week from her route and her size. Spread the pieces across her days, at most three a day on a goal week and one or two on a backup week. Every piece is one of these kinds:

- **post:** one post or short video. Give the ready first line (hook) and the one idea. If she has a video series in progress, use its next video. If her plan says posts, use her pillars and her customers' words. Mark which of her Four Yeses it earns (I want that, that way makes sense, I trust her, someone like me could do this) or that it's the invite.
- **ask:** one ready-to-paste call to action for the week (her freebie, bootcamp, call or offer). The same ask all week. Never more than two straight invites in the week.
- **follow-up:** one real person to follow up with, from `leads` or a recent `doubtlog` entry, with a short message in her voice. Only people who answered her. Silence isn't a no, so never chase.
- **sell:** one sales action, like inviting one warm person, answering one doubt from her top five, or updating her sales page's questions.
- **route:** her route's own habit, like the 15-minute comment block, a group post, a live, a recording block or a pin batch.
- **nudge:** at most one a week, pointing to her next Sales Floor tool (from `nextSkills`), like "Make your freebie this week: say 'help me make a freebie.'"

Add one short encouraging line for the week. Specific, kind, no hype.

**This week's trends:** if `dash/trends.week` is this week, use one of its `asking` items in one post. If not, and she wants it and you can search the web, do a quick trend check the way sf-trends does it (part 3), save it to `dash/trends`, and use one. Never copy anyone.

**Checks before showing:**
- Every piece fits about 15 minutes.
- The week fits her size (goal or backup) and her days.
- Nothing on her "not yet" list (`dash/plan.notDoing`).
- At most two straight invites. One ask all week.
- No chasing anyone who went quiet.
- No promised results.
- The draft check from sales-floor.md.

Show the week as a list by day, each piece labeled (kind, what to do, and the ready words). Ask which piece to keep, change or swap. Redo only that piece.

## Step 3 of 3: save it (and batch it, if she wants)

1. **Save the plan:** `update` `dash/weekplan` with `{week: "<Monday's date, YYYY-MM-DD>", size: "goal" or "backup", days: [...], note: "<the encouraging line>", mode: "batch" or "daily", at}`.
2. **Save each piece as an HQ to-do**, one doc in collection `data/users/me/hq/items`: `{text: "<short task, under 80 characters>", bucket: "later", due: "<that day, YYYY-MM-DD>", quick: true, done: false, from: "weekly plan", week: "<Monday>", kind: "<post, ask, follow-up, sell, route or nudge>", detail: "<the ready words: hook, caption, message>", createdAt: <now ms>}`. It shows on its day in her Morning Briefing and on her Sales Floor. Don't make more than 12.
   - If last week's undone pieces carry over (she said so), set their `due` to a day this week. Otherwise leave them. Never delete her to-dos.
3. **Posts she'll schedule:** if a piece is a post with a set day and time, also add it to `posts` (her posting calendar), as in sales-floor.md.
4. **Batch mode:** go through the writing pieces with her now, one at a time (the post's caption, the follow-up message). Mark each to-do `done: true` only when she says she did it.
5. Set `dash/sfwhere` to `{tool: "weekly plan", step: "saved", next: "<the first piece>"}`.
6. Say in one line: "Your week is saved. Today's piece is in your Morning Briefing, and the whole week is on your Sales Floor."

If she stops partway, save what's done, and tell her the words to pick it back up: "plan my week".

## The real part

Some weeks the backup week is all she's got. When that happens, tell her plainly: that's still marketing, at the size her life is right now. The people who keep coming back are the ones it works for. If last week was a zero, the only plan is today's piece. No catching up.
