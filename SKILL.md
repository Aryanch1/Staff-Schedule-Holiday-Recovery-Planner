---
name: Staff Schedule Holiday Recovery Planner
description: "Rebuilds staff schedules after the holidays: coverage, rest recovery, and January demand in one fair rota. Trigger with /staff-schedule-holiday-recovery-planner, or in plain words such as use Staff Schedule Holiday Recovery Planner for this. Help trigger: /staff-schedule-holiday-recovery-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Staff Schedule Holiday Recovery Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Money and Operations Reset

Rebuilds staff schedules after the holidays: coverage, rest recovery, and January demand in one fair rota.

## How to trigger this skill

**Command style**

- `/staff-schedule-holiday-recovery-planner`
- `/staff-schedule-holiday-recovery-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Staff Schedule Holiday Recovery Planner for this"
- "Rebuilds staff schedules after the holidays: coverage, rest recovery, and January demand in one fair rota."
- "Run /staff-schedule-holiday-recovery-planner on my details"

**Help style** - hear what this skill does without running it:

- `/staff-schedule-holiday-recovery-planner help`
- "What does /staff-schedule-holiday-recovery-planner do?"
- "What does this skill do?"
- "Explain the Staff Schedule Holiday Recovery Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. staff list and availability
2. January demand pattern
3. overtime worked in December

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Give December overtime staff first pick of rest days.
2. Match coverage to January demand by day.
3. Check no one exceeds agreed weekly hours.
4. Publish rota two weeks ahead with swap rules.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
STAFF SCHEDULE HOLIDAY RECOVERY PLANNER RESULT
Rest recovery: <...>
Coverage plan: <...>
Hours check: <...>
Swap rules: <...>
```

## Honesty rules

- Never schedule recovery on paper then override it in practice; protect the rest days.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Staff: 8, December overtime heavy for 3, January demand lower weekdays.

Output:

```
STAFF SCHEDULE HOLIDAY RECOVERY PLANNER RESULT
Rest recovery: Three overtime staff get first rest day picks.
Coverage plan: Weekday coverage trimmed, weekends full.
Hours check: All staff within agreed hours.
Swap rules: Rota published two weeks ahead, swaps need manager ok.
```
