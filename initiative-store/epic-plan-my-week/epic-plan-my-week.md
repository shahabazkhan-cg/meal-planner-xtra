---
type: epic
title: "Plan my week"
sources:
  - initiative-store/exercise/01-lean-business-case.md
  - initiative-store/exercise/02-scope-and-requirements.md
  - initiative-store/exercise/03-information-model.md
  - initiative-store/exercise/04-business-rules.md
  - initiative-store/exercise/05-customer-journey.md
  - initiative-store/exercise/data/README.md
companions: []
okrs: [OKR-1, OKR-2, OKR-3]
invariants: [INV-1, INV-2, INV-3, INV-4, INV-5]
refined: true
risk: medium
---

# Plan my week

## Description

A customer opens a weekly view, schedules catalogue recipes on days of that week, leaves, and finds the same meals on the same days later. Planning stands alone: no shopping list, checkout or login.

## Outcome

Xtra customers decide what to cook this week and find those decisions again; success is measured by OKR-1 to OKR-3.

## OKRs

These are proposed validation targets for the fictional case, not current Xtra results. The exercise demonstrates OKR-1 and OKR-2 behaviour only; it does not measure them or OKR-3.

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | Participants who schedule three meals on different days within three minutes without help | None (new) | 8 of 10 | Not set | Not set | Observe a first-use task from the weekly view | S1, S3 |
| OKR-2 | Participants who reopen the plan and name what is scheduled for a given day within 30 seconds | None (new) | 9 of 10 | Not set | Not set | Separate retrieval task after closing the planner | S1, S2 |
| OKR-3 | Week-one planners who also schedule a meal for the following week | None (new) | 4 of 10 | Not set | Not set | Count repeat planners over a two-week pilot; early signal only | S4 |

## Invariants

- **INV-1 — Reference only:** The planner shall store, for each planned meal, only its own identity, its date and the recipe `@id`.
- **INV-2 — Central European date:** The planner shall read today and the current week in the Europe/Brussels time zone and shall store each planned meal date as a calendar date without time or time zone.
- **INV-3 — Saved means saved:** The planner shall show a meal as saved only after the save has succeeded.
- **INV-4 — Language:** The planner shall show screen text in English and recipe content exactly as the catalogue holds it, in Dutch.
- **INV-5 — No live links:** The planner shall not fetch or follow any recipe source link; it may show `isBasedOn` as plain text.

## Requirements

- **REQ-01 — Week view (R1):** WHEN the customer opens the planner, the planner shall show the Monday-to-Sunday ISO week that contains today, with each day and the meals planned on it.
- **REQ-02 — Step between weeks (R1):** WHEN the customer selects previous week or next week, the planner shall show the adjacent ISO week with its saved meals.
- **REQ-03 — Browse recipes (R2):** WHEN the customer starts adding a meal, the planner shall list the 11 recipes in `initiative-store/exercise/data/recipes/` by name and category, and shall list no recipe from `pending/`.
- **REQ-04 — Schedule a meal (R2):** WHEN the customer chooses a recipe and a day of the shown week and confirms, the planner shall save one planned meal with its own identity, that date and the recipe `@id`, and shall show it on that day.
- **REQ-05 — Several meals, empty days (BR3):** The planner shall allow zero, one or several planned meals on any day of the shown week.
- **REQ-06 — Date inside the week (BR1):** IF the chosen date is not in the shown week, THEN the planner shall not save the meal and shall tell the customer why.
- **REQ-07 — Recipe in the catalogue (BR2):** IF the chosen recipe `@id` is not one of the 11 catalogue recipes, THEN the planner shall not save the meal and shall tell the customer why.
- **REQ-08 — Confirm a duplicate (BR4):** WHEN the customer saves a recipe that is already planned on the chosen date, including when the customer presses Save twice for the same selection, the planner shall show a confirmation message with the buttons "Add again" and "Cancel" before saving.
- **REQ-09 — Confirm outcome (BR4):** WHEN the customer selects "Add again", the planner shall save an additional planned meal with its own identity; WHEN the customer selects "Cancel", the planner shall leave the saved plan unchanged.
- **REQ-10 — Save failure (BR5):** IF saving fails, THEN the planner shall show the message "Problem saving the Meal. Please try again", shall not show the meal as saved and shall leave the last saved plan intact.
- **REQ-11 — Persistence (R3, BR5):** WHEN the customer reloads the page, or fully quits the browser and opens it again in a normal window at the same address, and opens the same week, the planner shall show each saved meal on its saved date.
- **REQ-12 — Recipe details (R5):** WHEN the customer opens a planned meal, the planner shall read its recipe from the catalogue by `@id` at that moment and shall show name, category, yield, ingredients and preparation steps as text.
- **REQ-13 — Number of persons (R5):** WHEN the planner shows recipe details, the planner shall show a dropdown for the number of persons that changes nothing in the ingredient amounts and is not saved with the plan.
- **REQ-14 — Move a meal (R4, BR6):** WHEN the customer moves a planned meal to another date in the shown week, the planner shall change only that meal's date and shall leave the recipe and all other meals unchanged.
- **REQ-15 — Remove a meal (R4, BR6):** WHEN the customer removes a planned meal, the planner shall delete only that meal and shall leave the recipe and all other meals unchanged.

- **REQ-16 (OKR-1) — First-use planning:** WHEN a first-time customer is asked to schedule three meals on three different days from the weekly view, the planner shall let the customer finish within three minutes without help.
- **REQ-17 (OKR-2) — Retrieval:** WHEN a customer reopens the planner after closing it, the planner shall let the customer name the meal planned on a given day within 30 seconds without help.
- **REQ-18 (OKR-3) — Next week:** WHEN a customer who planned a meal in one week opens the following week, the planner shall let the customer schedule a meal there.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | See the week, add one recipe to a day, reload and find it on that day | REQ-01, REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-07, REQ-10, REQ-11, REQ-16, REQ-17 | INV-1, INV-2, INV-3, INV-4 | OKR-1, OKR-2 |
| **S2** | Open a planned meal and read its recipe | REQ-12, REQ-13 | INV-1, INV-4, INV-5 | OKR-2 |
| **S3** | Plan several meals, with a confirmation when a recipe repeats on a day | REQ-08, REQ-09, REQ-16 | INV-1, INV-3 | OKR-1 |
| **S4** | Change plans: move or remove one meal | REQ-14, REQ-15, REQ-18 | INV-1, INV-3 | OKR-3 |

## Done when

- A tester adds *Pompoenrisotto met pecorino* (`urn:xtra:mealplanner:fixture:libelle-lekker-1991`) to Tuesday 5 January 2027 in the week of 4 January 2027, fully quits and reopens the browser, steps to that week and sees the meal on Tuesday (REQ-04, REQ-11, INV-2).
- A tester opens that planned meal and sees name, category, yield, ingredients and steps from the catalogue (REQ-12, INV-1).
- A tester adds the same recipe twice on one day and sees the confirmation with "Add again" and "Cancel" (REQ-08, REQ-09).
- A tester forces a failed save and sees "Problem saving the Meal. Please try again" and no new meal (REQ-10, INV-3).
- Week-edge examples hold: Sun 3 Jan 2027 sits in week 2026-W53 and is rejected from the week of 4 Jan; Mon 4 Jan and Sun 10 Jan are accepted; Mon 11 Jan is rejected (REQ-06).
- Planning works end to end in OKR-1 and OKR-2 first-use and retrieval tasks (OKR-1, OKR-2).

## Boundaries

- Non-goal: recipe authoring, generated plans, recommendations, allergy or nutrition advice, real login, household sharing, shopping lists, checkout, live recipe services and production deployment.
- Non-goal: scaling ingredient amounts by the number of persons, and saving that number.
- Non-goal: showing recipe images; the catalogue has none.
- Non-goal: time of day or time zone on a planned meal.
- Touch point: recipe catalogue — read-only source of recipes; owner: the exercise data in `initiative-store/exercise/data/`.

## References

- brief — initiative-store/exercise/01-lean-business-case.md, section Objective and key results
- requirements — initiative-store/exercise/02-scope-and-requirements.md, sections table, Working assumptions
- model — initiative-store/exercise/03-information-model.md
- rules — initiative-store/exercise/04-business-rules.md
- journey — initiative-store/exercise/05-customer-journey.md
- data — initiative-store/exercise/data/README.md

## Notes

- Decision: 2026-12-29 — a day may hold several planned meals; the same recipe twice on one day is allowed after confirmation (REQ-08, REQ-09).
- Decision: 2026-12-29 — all customers are on Central European time; a planned meal stores a calendar date only; this replaces the earlier idea of device time zone and UTC storage.
- Decision: 2026-12-29 — the number-of-persons dropdown is display only, stays inside the exercise scope and is part of R5.
- Decision: 2026-12-29 — the save failure message is "Problem saving the Meal. Please try again".
- Decision: 2026-12-29 — the move and remove stories (S4) are written now and built only after S1 to S3 are verified.
- Open question: What numbers does the persons dropdown offer, and what does it show for recipes whose yield is "25 stuks" or "6 stuks"? Owner: Prasad Renikunta (PO).
- Open question: What is the exact wording of the duplicate confirmation message? Owner: Prasad Renikunta (PO).
- Open question: When a meal is moved onto a day that already holds the same recipe, does REQ-08 apply? Owner: Prasad Renikunta (PO), for S4.
- Open question: How can a tester force a failed save (for example a storage failure switch)? Owner: Architect and Developer, for S1.
- Assumption: The catalogue's text-only yield ("4 personen", "25 stuks") is shown as written.
