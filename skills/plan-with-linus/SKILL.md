---
name: plan-with-linus
description: Save a plan the user makes with you (a study plan, training schedule, habit or routine, meal plan, savings or weight tracker, project, event or trip) into their Linus AI app, where they tick it off on their phone. Use when the user asks to save, keep, track or "put in Linus" a plan, goal, routine, checklist or itinerary, or to check in on, read, change or delete one.
---

# Plan with Linus

Linus AI shows saved plans in its **Plans** tab (doing: a routine, a trip, an event) and **Goals** tab (reaching: a number, a skill), with a checkbox per step, each step's details, a weekly check-in and reminders. You write the plan; Linus adds no AI of its own.

## When to save

- Only when the user asks to save or track it (or agrees when you offer). Show the plan in chat first, then call `create_plan` once.
- To follow up: `list_goals` (progress, next step), `checkin_goal` (a new number and/or a few words).

## Reading and changing a saved plan

- Plans and goals: `list_goals`, then `get_plan` (every step numbered from 0). `update_plan` changes the title, why, deadline, number target or state (`done` finishes it, `paused`, `active`), ticks or rewords single steps with `step_edits` by index, or takes the whole plan again as `sections` / `items` to add, remove or reorder steps (steps whose words stay keep their ticks and details).
- Trips and dated plans: `list_trips`, `get_trip`, `update_trip` (title, dates: moving the start keeps the length; `step_edits`; or the whole itinerary as `days`).
- Read the plan before you change it, and show the user the change. Use `delete_plan` / `delete_trip` only when the user asks to delete; to finish a plan, mark it done instead.

## How to shape it (`create_plan`)

Any clear structure works. These give the best result in the app:

- `type`: study, trip, fitness, meal, habit, savings, project, event, tracker or other.
- `sections` (or `days`, `weeks`, `phases`, `milestones`): `[{ "title": "Week 1", "items": [...] }]`.
  - A weekday per section (`"day": "Monday"`) makes a weekly schedule the app shows under Today.
  - A date per section (`"date": "2027-03-01"`) makes milestones.
- `items`: short strings (one checkbox each), or objects such as `{ "text": "Long run", "duration": "60 min", "notes": "Easy pace", "place": "Park" }`. The text becomes the checkbox; the other fields become the step's details.
- A number goal: `target_value`, `target_unit`, `start_value` (or `metrics: [{ "name": "Weight", "target": 70, "unit": "kg", "start": 82 }]`), and `deadline`.
- `pace` (one line, e.g. "3 runs a week") and up to 3 `tips`.
- A trip with a `start_date` (and optional `end_date`, `destination`) is saved as a dated trip plan, with "coming up" notifications.

Keep it to 40 checkboxes or fewer: put one checkbox per session or day and the detail in its notes. More than 12 sections are grouped automatically.

## Links and pages

- `link_ids` from `search_links` attach the user's own saved links (recipes, places) to the plan.
- Web pages (`pages`, or an item's `url`) are saved into the user's library **only** with `save_pages: true`, and only when the user asked you to save them.

## Limits to mention if refused

Free accounts hold 3 open plans and goals, Premium 20; trips do not count. If `create_plan` says the limit is reached, tell the user they can mark one done in the Linus app or upgrade.
