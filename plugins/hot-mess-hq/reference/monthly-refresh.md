# Your month: the rules for a fresh month

Read by sf-month (and sf-weekly-plan for the goals). The Sales Floor page uses the same posting rule, so keep the two in step: `dashboard/salesfloor.js`, functions `goalFor` and `goalsOf`.

The idea, in Bryton's words: "a fresh month every month." On the 1st, her plan updates itself from what actually happened last month. Every goal is HER goal from HER plan. Never Bryton's numbers, dates, offers, tools or audience.

## What gets compared

| Her plan says | Where it lives | What actually happened | Where it comes from |
|---|---|---|---|
| Posts per week, by format | `dash/postprefs.rhythm.slots` (count the slots for each `what`: video, carousel, post, stories, live, episode, block) | Posts she did, per week, by format | Done post to-dos in `items` plus her posting tool (see sf-month step 2) |
| Her three numbers | `dash/mktplan.numbers` (names) | Weekly entries | collection `mktchecks` `{date, numbers {}}` for last month, summed or averaged the way the number reads |
| Sales | Her targets, if she set any (`dash/offer.howMany` or a monthly number in her plan). Ask once if she has none, and save her answer as a target in `dash/month` | Sales made | At a glance, `dash/biz.sales` (one home; never keep a copy) |
| Ads, only if she runs them | `sf/ads` | Spend, results, cost per result | `dash/biz.ads` |

If she has no posting schedule yet, use her marketing plan's `goalWeek` to work out a plan, and say so.

## Posting goals: stretch or realistic

For each format she has a plan for:

- Did at least the plan: the goal stays the plan. That's a hit.
- Did less, **stretch** (the default): halfway between what she did and the plan, rounded up. Plan 3 a week, did 1, goal 2.
- Did less, **realistic**: what she has actually been doing, at least 1. Plan 3, did 1, goal 1.
- She picks with one button on her Sales Floor. Never shame either choice. Realistic is a real plan.

## Other rules (pick at most three changes a month)

| If this missed | This month changes to |
|---|---|
| Few people taking her free thing or signing up for her event | More personal invites and more posts pointing at it |
| People sign up but don't show | Better reminders, and a look at the day and time |
| People show or chat, but nobody buys | Work on the offer and the ask, not more people |
| Sales behind her target 2 months in a row | Change topics or titles before adding more work |
| Ads cost more per result than last month and sales didn't pay for them | Hold ad spend where it is and fix the ad or page first. Never suggest spending more of her own money. Pausing is her call |
| A number she tracks went up | Say so plainly and keep what's working |
| Everything hit | "Your plan runs as written." Nothing changes |

Write each change as `{area, why, change}`: area in two or three words, why with her real numbers ("About 1 a week against a plan of 3."), and the change as one thing she does.

Then pick **one or two focus lines** for the month: the change that matters most for sales, and anything that's working that she should keep.

## Light weeks: family first

Before you finish, look at the new month for weeks when life takes over: school breaks, holidays, the start of summer, back to school, a family trip. Use what you know: her HQ family calendar and Family Manager, her Google Calendar if it's connected, and what she's told you. Never assume she has kids or follows one country's school calendar. Ask if you can't tell: "Any weeks this month when home life takes over?"

Mark those weeks in `light` as `{week: "the week of December 21", why: "school is out"}`. My Week plans a backup week there on its own, with work batched into the week before. Rest counts as part of the plan.

## Month 1

Her first month is a learning month. It sets her real numbers. Don't call anything a miss in month 1: show what she did, set stretch goals from it, and say "Now we know your real starting point."

## Where it's saved

- `dash/month` (replace it each month): `{ym (this month, YYYY-MM), from (last month), plan {format: per week}, did {format: per week}, counted (where the counts came from, in plain words), checked: false, mode: "stretch", goals {format: per week}, numbers [{name, target, actual}], changes [{area, why, change}], focus [one or two lines], light [{week, why}], at (now in ms)}`. Keep `mode` from the last month if she picked realistic before.
- collection `months`, doc id = last month (YYYY-MM): the same fields for the month that just ended, so she can look back.
- Nothing else. Sales stay in `dash/biz`, her plan stays in `dash/mktplan`.
