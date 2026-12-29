---
title: "Plan my week — Epic Technical Design"
template: arch-epic
label: "Epic Technical Design"
version: 1.1.0
category: delivery
description: "Epic tech design against live code: story contracts, schemas, migrations and state flows."
not_for: "Multi-epic system spine (`arch-spine`); enterprise platform topology (`arch-enterprise`); a single story that fits existing patterns (`bmad-agent-dev`)."
agents: [bmad-agent-architect]
sources:
  - initiative-store/epic-plan-my-week/epic-plan-my-week.md
  - initiative-store/epic-plan-my-week/tickets/story-customer-plans-a-meal-and-finds-it-again.md
  - initiative-store/exercise/02-scope-and-requirements.md
  - initiative-store/exercise/03-information-model.md
  - initiative-store/exercise/04-business-rules.md
  - initiative-store/exercise/data/README.md
companions: []
status: final
created: "2026-12-29"
updated: "2026-12-29"
mode: freeform
---

# Plan my week — Epic Technical Design

## Table of Contents

- [Context and inherited spine](#context-and-inherited-spine)
- [Codebase grounding](#codebase-grounding)
- [Story seam contracts](#story-seam-contracts)
- [Data schema and migrations](#data-schema-and-migrations)
- [Component and state flows](#component-and-state-flows)
- [Invariants and decisions](#invariants-and-decisions)
- [Stack](#stack)
- [Spine impact and deferred](#spine-impact-and-deferred)
- [Open questions](#open-questions)

## Context and inherited spine

Driving ticket: [Plan my week](../epic-plan-my-week.md). Story 1: [Customer plans a meal and finds it again](../tickets/story-customer-plans-a-meal-and-finds-it-again.md). Stories 2 to 4 are planned and have no ticket file yet.

- **Requirements:** REQ-01 to REQ-18. Seams concentrate on REQ-04 (save), REQ-06 and REQ-07 (validation), REQ-08 and REQ-09 (duplicate), REQ-10 (save failure), REQ-11 (persistence), REQ-12 (recipe read).
- **OKR bounds:** OKR-1 (3 meals in 3 minutes, Passable 8 of 10) and OKR-2 (name a day's meal in 30 seconds, Passable 9 of 10) are usability bounds, not performance bounds. Local reads and writes are far below any limit that matters. OKR-3 (4 of 10) needs only that next week is reachable.
- **Invariants:** INV-1 reference only, INV-2 Central European date, INV-3 saved means saved, INV-4 language, INV-5 no live links.
- **Parent spine:** none. This epic stands alone, so the paradigm is set here.

**Paradigm.** One on-device React Native app with no server. Three seams separate the UI from storage, the catalogue and the calendar. Operational boundary: the device. Telemetry: none; OKRs are measured by observed tasks (see the epic's OKR table).

## Codebase grounding

The repository holds no code yet. `bff/`, `backend/` and `mobile-app/` do not exist. The only runtime inputs are the 11 JSON-LD files in `initiative-store/exercise/data/recipes/`; `pending/` holds one title-only record that is not part of the catalogue.

Machine facts checked on 2026-12-29:

| Fact | Value | Effect |
| --- | --- | --- |
| Node | v20.19.4 | Excludes Expo SDK 57 and later. See [AD-1](#ad-1--on-device-app-with-no-server) and [Stack](#stack). |
| Xcode | 26.6 | iOS Simulator is available. |
| `adb` | installed | Android emulator is possible. |
| Package installs | may be blocked on work laptops (scope doc) | Keep dependencies few. |

Test pattern to establish: tests sit next to the code they cover (`AGENTS.md`).

## Story seam contracts

No HTTP API exists, so no `contract.yaml` is written. The contracts are TypeScript interfaces in `mobile-app/src/domain/`. All four stories depend on them.

```ts
type IsoDate = string;      // "YYYY-MM-DD", Brussels calendar date, no time, no zone
type WeekId  = string;      // "2026-W53" (ISO year-week)

interface PlannedMeal { id: string; date: IsoDate; recipeId: string } // recipeId = recipe "@id"

interface Week { id: WeekId; start: IsoDate; end: IsoDate; days: IsoDate[] } // Monday..Sunday, 7 days

// Calendar (pure, no I/O except today())
interface Calendar {
  today(): IsoDate;                 // device clock read in Europe/Brussels
  weekOf(date: IsoDate): Week;
  shift(week: Week, weeks: -1 | 1): Week;
}

// Recipe catalogue (read-only)
interface RecipeSummary { id: string; name: string; category: string }
interface Recipe extends RecipeSummary {
  yield: string; ingredients: string[]; steps: string[]; basedOn?: string; // basedOn is display text only
}
interface RecipeCatalogue {
  list(): RecipeSummary[];          // exactly 11
  get(id: string): Recipe | undefined;
}

// Plan store (persistence seam)
interface PlanStore {
  list(week: Week): Promise<PlannedMeal[]>;
  add(meal: PlannedMeal): Promise<void>;           // rejects on failure; changes nothing on reject
  move(id: string, date: IsoDate): Promise<void>;  // S4
  remove(id: string): Promise<void>;               // S4
}

// Planner (use cases; the only caller of PlanStore writes)
type SaveResult =
  | { ok: true; meal: PlannedMeal }
  | { ok: false; reason: "date-outside-week" | "recipe-not-in-catalogue" | "save-failed" }
  | { ok: false; reason: "duplicate"; existing: PlannedMeal };   // S3: ask the customer first
interface Planner {
  schedule(week: Week, date: IsoDate, recipeId: string, opts?: { confirmDuplicate?: boolean }): Promise<SaveResult>;
}
```

| Seam | Used by | Notes |
| --- | --- | --- |
| `Calendar` | S1, S3, S4 | Single source of week and date logic (AD-4). |
| `RecipeCatalogue` | S1 (list), S2 (get) | Bundled data, no network (AD-7, AD-8). |
| `PlanStore` | S1 to S4 | Storage details hidden (AD-3, AD-5, AD-6). |
| `Planner.schedule` | S1, S3 | Validation order: recipe in catalogue, date in week, duplicate, save. S1 omits the duplicate step until S3 adds it. |

`move` and `remove` signatures are fixed now so S4 adds no change to the interface. S4 adds a `Planner` method for each; the open question on moving onto a duplicate is for the PO.

## Data schema and migrations

One stored document. No migration exists yet; the `version` field makes a later one possible.

| Item | Value |
| --- | --- |
| Storage | AsyncStorage (key-value, per app, survives app restart) |
| Key | `mealplanner.plan` |
| Value | `{ "version": 1, "meals": [ { "id", "date", "recipeId" } ] }` |
| Write | Whole document, one `setItem` per change |
| Read | Parsed once at start; held in memory; filtered by week on `list` |
| Absent key | Treated as `{ "version": 1, "meals": [] }` |
| Unknown `version` | Treated as a read failure: the UI shows an error and does not overwrite the document |

```mermaid
erDiagram
    PLANNED_MEAL }o--|| RECIPE : "refers to by @id"
    PLANNED_MEAL {
        string id
        string date "YYYY-MM-DD"
        string recipeId
    }
    RECIPE {
        string id "urn:xtra:mealplanner:fixture:..."
        string name "catalogue, read-only"
    }
```

The meal plan (one customer, one week) is a view over the stored list, not a stored entity: the week is derived from each meal's date. Recipe is bundled catalogue data, not stored in the plan.

Rollback safety: no migration, so none is needed. A failed `setItem` leaves the old value in place.

## Component and state flows

```mermaid
flowchart TD
    UI["UI (week, picker, details)"] --> P[Planner]
    UI --> C[Calendar]
    UI --> R[RecipeCatalogue]
    P --> C
    P --> R
    P --> S[PlanStore]
    S --> A["StorageAdapter (AsyncStorage)"]
```

Save flow, including duplicate (S3) and failure:

```mermaid
sequenceDiagram
    participant UI
    participant P as Planner
    participant S as PlanStore
    participant A as StorageAdapter
    UI->>P: schedule(week, date, recipeId)
    P->>P: recipe in catalogue? date in week?
    alt invalid
        P-->>UI: ok:false (recipe-not-in-catalogue / date-outside-week)
    else same recipe already on date and not confirmed
        P-->>UI: ok:false duplicate
        UI->>UI: show "Add again" / "Cancel"
        UI->>P: schedule(..., confirmDuplicate: true)
    end
    P->>S: add(meal)
    S->>A: setItem(document + meal)
    alt write succeeds
        A-->>S: ok
        S->>S: update in-memory list
        P-->>UI: ok:true
        UI->>UI: show meal
    else write fails
        A-->>S: error
        P-->>UI: ok:false save-failed
        UI->>UI: show failure message, plan unchanged
    end
```

The UI draws the week only from `PlanStore.list` after a result. It never adds a meal to its own state before `ok: true`.

## Invariants and decisions

Each decision was checked against the `Passable` OKR bounds and INV-1 to INV-5. None conflicts; OKR bounds are usability limits that none of these decisions touches except where noted.

### AD-1 — On-device app with no server

- **Binds:** REQ-04, REQ-11, INV-1, INV-3; stories S1 to S4.
- **Prevents:** a BFF, backend or database that no requirement needs, and installs that a locked-down laptop may block.
- **Rule:** The app shall run on the device with no network call. Code shall live in `mobile-app/`. `bff/` and `backend/` shall stay empty.
- **Why:** The scope doc says to prefer a solution that needs no installs, and "production deployment" is out of scope. [ADOPTED] by the team: React Native, TypeScript, bundled assets.

### AD-2 — Restart means force-quit the app

- **Binds:** REQ-11; the first "Done when" item.
- **Prevents:** a native build being tested against browser steps ("page", "same address", "private window").
- **Rule:** For REQ-11, "restart" shall mean force-quit the app and open it again. The private-window case shall not apply. The simulator device clock shall serve as "today" (REQ-01).
- **Why:** The source scope doc says "browser or app". The epic text narrowed it to browser. This overrides the epic wording; the PO must update the ticket (see [Spine impact](#spine-impact-and-deferred)). [ADOPTED] by the team.

### AD-3 — Stored record is exactly `{ id, date, recipeId }`

- **Binds:** INV-1, REQ-04, REQ-14, REQ-15.
- **Prevents:** copies of recipe name, ingredients or the number of persons in the plan.
- **Rule:** The stored meal shall have three fields only: `id`, `date` and `recipeId`. `id` shall be a UUID generated at save. `date` shall be `YYYY-MM-DD`.
- **Why:** Move and remove then touch one record and never a recipe (BR6).

### AD-4 — One Calendar module owns all date logic

- **Binds:** INV-2, REQ-01, REQ-02, REQ-06.
- **Prevents:** device-time-zone bugs, `Date` objects in storage, and week-boundary differences between stories (2026-W53 versus 2027-W01).
- **Rule:** Only `Calendar` shall create or compare dates. It shall read today with `Intl.DateTimeFormat` in `Europe/Brussels`. Every other module shall treat `IsoDate` as an opaque string. `weekOf` shall use the ISO week rules: Monday start, week 1 contains 4 January. No date library shall be added.
- **Why:** The week-edge examples (Sun 3 Jan 2027 in W53; Mon 4 and Sun 10 Jan accepted; Mon 11 Jan rejected) become unit tests on one module. The `Intl` time-zone support in Hermes is not yet verified on a simulator (see [Open questions](#open-questions)).

### AD-5 — Saved means the write succeeded

- **Binds:** INV-3, REQ-10, BR5.
- **Prevents:** optimistic UI that shows a meal before it is stored, and a half-updated plan after failure.
- **Rule:** `PlanStore` shall update its in-memory list only after `setItem` succeeds. The UI shall show a meal only from `PlanStore.list`. On failure, `Planner` shall return `save-failed` and the UI shall show "Problem saving the Meal. Please try again".
- **Why:** One write path makes INV-3 testable with one fake adapter.

### AD-6 — Plan writes run one at a time

- **Binds:** REQ-08, REQ-09.
- **Prevents:** a double press of Save creating two meals before the first write finishes.
- **Rule:** `PlanStore` shall run `add`, `move` and `remove` in a single queue. `Planner` shall check for a duplicate (same `recipeId`, same `date`) inside that queue, after earlier writes finish.
- **Why:** The second press then sees the first meal and returns `duplicate`, which the UI turns into the confirmation. Without the queue, the second press would pass the check.

### AD-7 — Recipes are bundled by a copy script that skips `pending/`

- **Binds:** REQ-03, REQ-07, INV-5.
- **Prevents:** the Buche recipe in the list, edits to the source recipes, and runtime reads outside the app.
- **Rule:** A script shall copy `initiative-store/exercise/data/recipes/*.recipe.jsonld` into `mobile-app/src/catalogue/data/` as `.json`, with identical content. It shall not read `pending/`. A test shall assert 11 recipes, absence of `…buche-met-kerstboompjes-van-marsepein`, and content equal to the source files.
- **Why:** Metro bundles `.json` but not `.jsonld`. The drift test keeps the copy honest.

### AD-8 — Recipe display is read at open time and never fetches

- **Binds:** REQ-12, REQ-13, INV-4, INV-5.
- **Prevents:** recipe data copied into the plan, translated recipe text, and followed links.
- **Rule:** The recipe screen shall call `RecipeCatalogue.get(recipeId)` each time it opens. Recipe text shall show as the catalogue holds it. Screen text shall come from one English strings file. `isBasedOn` shall show in a non-pressable `Text`. The app shall not call `fetch` or `Linking`.
- **Why:** An unknown `recipeId` in storage returns `undefined`; the screen shows an error state and does not crash.

### AD-9 — A dev switch forces a failed save

- **Binds:** REQ-10, INV-3.
- **Prevents:** an untestable failure path.
- **Rule:** `PlanStore` shall take a `StorageAdapter` (`getItem`, `setItem`). A dev-only toggle, visible only when `__DEV__` is true, shall wrap the adapter so that `setItem` rejects. This answers the epic's open question "How can a tester force a failed save?".
- **Why:** The same adapter fake serves unit tests and the observed task.

## Stack

Versions below were read from the npm registry on 2026-12-29.

| Name | Version |
| --- | --- |
| Node (installed, dev machine) | 20.19.4 |
| Expo SDK (`expo`) | ~56.0.24 |
| react-native | 0.85.3 (accepts Node ^20.19.4) |
| react | 19.2.3 |
| jest-expo | 56.0.6 |
| TypeScript | strict mode; version set by `npx expo install` at scaffold |
| `@react-native-async-storage/async-storage` | set by `npx expo install` at scaffold |
| `@testing-library/react-native` | set by `npx expo install` at scaffold |

Why SDK 56: Expo 58.1.5 and React Native 0.89.1 are newest but need Node ≥ 22.13. SDK 57 uses React Native 0.86.3, which has not been checked against Node 20. SDK 56 is the newest SDK with a React Native version that lists Node 20.19.4 as supported.

[ASSUMPTION: the SDK 56 toolchain (`@expo/cli` 56.1.27 and Metro) runs on Node 20.19.4. Only React Native's own engine range was checked. The first story shall run a smoke scaffold to confirm.]

## Spine impact and deferred

**Spine impact:** None. No parent `arch-spine` exists.

**Epic ticket overrides** for the PO to apply in [epic-plan-my-week.md](../epic-plan-my-week.md) and story 1:

- **AD-2:** REQ-11 and the first "Done when" item say "reload the page", "quit the browser" and "same address". Replace with "force-quit the app and open it again". Remove the private-window row from the S1 verification table.
- **AD-9:** Close the open question on forcing a failed save.

**Deferred to `bmad-agent-dev`** (planned against the code at build time):

- Screen layout, navigation approach (lean: no router, local state for three views) and styling.
- Day and week display formats, and the empty-day look.
- Number-of-persons dropdown (values and "25 stuks" handling): open with the PO.
- Per-story file lists, test plans and accessibility labels.
- Duplicate message wording and the move-onto-duplicate rule: open with the PO.

## Open questions

- **Toolchain on Node 20:** Does the SDK 56 scaffold (`create-expo-app`, `expo start`, simulator build) run on Node 20.19.4 on this laptop? Owner: Developer, as the first task of S1.
- **Hermes `Intl`:** Does `Intl.DateTimeFormat` with `Europe/Brussels` return the Brussels date on the iOS Simulator when the device time zone is changed? Owner: Developer, as a check of the REQ-01 time-zone row.
- **Companion versions:** Which `async-storage`, TypeScript and testing-library versions does `npx expo install` select for SDK 56? Owner: Developer; record them in the Stack table.
