# Daily Forkcast — Requirements

This document states what the Daily Forkcast application (formerly "Meal Planner") must do. It is derived from the current Vue application in `src/` and from `README.md`. Where the two disagree, the code is authoritative. Section 13 lists those disagreements.

The current app uses Firebase Authentication and Firestore. They are implementation details, not requirements. Any persistence and identity mechanism that meets the behavior below is acceptable.

Only the **desktop** layout is in scope. The current app's mobile layout (app bar plus a temporary drawer) is not required.

---

## 1. Purpose and scope

The application makes daily and weekly meal planning more convenient. It lets a household:

- Keep a library of recipes, both homemade dishes and prepared (ready-to-eat) items.
- Plan or log the meals eaten on each date (Breakfast, Lunch, Dinner, Snack), built from those recipes.
- Track daily nutrition against configurable targets, with color-coded status indicators.

### 1.1 Users and data ownership

- **USR-1** Only signed-in users can use the application.
- **USR-2** All data is **household-wide**. Recipes, sources, meal plans, and settings are shared by every signed-in user. No business record carries a user identifier, and there are no per-user settings or plans.
- **USR-3** Every signed-in user has the same access: full read and write to all data. There are no roles.

### 1.2 Out of scope

- AI features. This covers the "Calculate Nutrition" button in the current recipe editor and the experimental recipe generator in `src/core/recipe-generator.ts`, which no screen uses. Users always type nutrition values.
- The mobile and narrow-screen layout.
- Any bootstrap recipe data (`homemade.json`, `prepared.json`, `recipes.txt`, and the recipes in the emulator seed). The only required default data is listed in Section 3.
- Migrating data from the current Firestore database.

---

## 2. Data model

The structures below are logical. In the current app, ingredients and steps are stored as ordered lists inside a recipe, and meals and meal items are stored as lists inside a meal plan. A target system may store them as child records. It must keep the same fields, the same parent/child composition, and the same ordering.

Notation: **Req** means mandatory. "Decimal" means fractional values are allowed. "Integer" means the current UI only accepts whole numbers.

### 2.1 Settings (single household-wide record)

There is exactly one settings record. If it does not exist when it is first needed, the system creates it with the default values shown.

| Field              | Type          | Req | Default | Validation (UI)                              |
| ------------------ | ------------- | --- | ------- | -------------------------------------------- |
| `minDailyCalories` | Integer       | Yes | 1950    | > 0; must be less than `maxDailyCalories`    |
| `maxDailyCalories` | Integer       | Yes | 2150    | > 0; must be greater than `minDailyCalories` |
| `minDailyProtein`  | Integer (g)   | Yes | 140     | > 0; less than max                           |
| `maxDailyProtein`  | Integer (g)   | Yes | 160     | > 0; greater than min                        |
| `minDailyCarbs`    | Integer (g)   | Yes | 210     | > 0; less than max                           |
| `maxDailyCarbs`    | Integer (g)   | Yes | 235     | > 0; greater than min                        |
| `minDailyFat`      | Integer (g)   | Yes | 60      | > 0; less than max                           |
| `maxDailyFat`      | Integer (g)   | Yes | 75      | > 0; greater than min                        |
| `minDailySodium`   | Integer (mg)  | Yes | 1500    | > 0; less than max                           |
| `maxDailySodium`   | Integer (mg)  | Yes | 2300    | > 0; greater than min                        |
| `maxDailySugar`    | Integer (g)   | Yes | 38      | > 0 (sugar has a maximum only, no minimum)   |
| `tolerance`        | Integer (%)   | Yes | 10      | 0 to 100 inclusive                           |
| `weekStartDay`     | WeekDay (2.7) | Yes | Sunday  | One of the seven days                        |

### 2.2 Source

A source identifies where a prepared recipe comes from (a meal service, a grocery store, a restaurant).

| Field         | Type | Req | Rules                                                                                           |
| ------------- | ---- | --- | ----------------------------------------------------------------------------------------------- |
| `id`          | Key  | Yes | System-generated, except for the seeded Generic Restaurant (Section 3.1).                       |
| `name`        | Text | Yes | Stored trimmed. Unique across all sources, compared case-insensitively after trimming.          |
| `description` | Text | No  | Multi-line. Stored trimmed. Blank means no value.                                               |
| `url`         | Text | No  | Stored trimmed. If present, it must be an absolute `http` or `https` URL. Blank means no value. |

### 2.3 Recipe

Every food that can be eaten at a meal is modeled as a recipe, from a single item such as "Milk" to a full dish. Nutrition values are **per serving**.

| Field             | Type                   | Req           | Rules                                                                                                  |
| ----------------- | ---------------------- | ------------- | ------------------------------------------------------------------------------------------------------ |
| `id`              | Key                    | Yes           | System-generated.                                                                                      |
| `name`            | Text                   | Yes           | Stored trimmed. Must be unique within its name scope (see below).                                      |
| `description`     | Text                   | No            | Multi-line. Stored trimmed. Blank is stored as null.                                                   |
| `kind`            | RecipeKind (2.7)       | Yes           | `homemade` or `prepared`. Set when the recipe is created and not changeable afterwards.                |
| `sourceId`        | Reference → Source     | Prepared only | Required for a prepared recipe. Not used for a homemade recipe.                                        |
| `category`        | RecipeCategory (2.7)   | Yes           |                                                                                                        |
| `cuisine`         | Cuisine (2.7)          | Yes           |                                                                                                        |
| `difficulty`      | RecipeDifficulty (2.7) | Homemade only | Required for homemade. The current app stores `Easy` for prepared recipes, but never shows or uses it. |
| `servings`        | Integer                | Yes           | > 0                                                                                                    |
| `prepTimeMinutes` | Integer                | Homemade only | ≥ 0. The current app stores 0 for prepared recipes.                                                    |
| `cookTimeMinutes` | Integer                | Homemade only | ≥ 0. The current app stores 0 for prepared recipes.                                                    |
| `calories`        | Decimal                | Yes           | ≥ 0                                                                                                    |
| `sodium`          | Decimal (mg)           | Yes           | ≥ 0                                                                                                    |
| `sugar`           | Decimal (g)            | Yes           | ≥ 0                                                                                                    |
| `carbs`           | Decimal (g)            | Yes           | ≥ 0 (total carbohydrates)                                                                              |
| `fat`             | Decimal (g)            | Yes           | ≥ 0                                                                                                    |
| `protein`         | Decimal (g)            | Yes           | ≥ 0                                                                                                    |
| `ingredients`     | Ordered list (2.4)     | No            | Homemade only. Empty for prepared.                                                                     |
| `steps`           | Ordered list (2.5)     | No            | Homemade only. Empty for prepared.                                                                     |

**Recipe name uniqueness** is case-insensitive and ignores surrounding whitespace. The current recipe is excluded when it is being edited. The scope depends on kind:

- A **homemade** recipe name must be unique among all homemade recipes.
- A **prepared** recipe name must be unique among prepared recipes **from the same source**. The same name may exist under different sources, and may also exist as a homemade recipe.

A recipe with no stored kind is treated as `homemade`. That only matters for legacy data.

### 2.4 Recipe Ingredient (child of Recipe, ordered)

| Field           | Type                            | Req | Rules                                      |
| --------------- | ------------------------------- | --- | ------------------------------------------ |
| `id`            | Key                             | Yes | Unique within the recipe.                  |
| (order)         | Position in list                | Yes | User-controlled via drag and drop (6.3.4). |
| `units`         | Decimal                         | Yes | > 0 (the quantity)                         |
| `unitOfMeasure` | Reference → UnitOfMeasure (2.7) | Yes |                                            |
| `name`          | Text                            | Yes | Stored trimmed.                            |

### 2.5 Recipe Step (child of Recipe, ordered)

| Field         | Type             | Req | Rules                                      |
| ------------- | ---------------- | --- | ------------------------------------------ |
| `id`          | Key              | Yes | Unique within the recipe.                  |
| (order)       | Position in list | Yes | User-controlled via drag and drop (6.3.4). |
| `instruction` | Text             | Yes | Single line. Stored trimmed.               |

### 2.6 Meal Plan → Meal → Meal Item

A **meal plan** holds everything eaten (or planned) on one calendar date.

**Meal Plan**

| Field   | Type           | Req | Rules                                                                                                               |
| ------- | -------------- | --- | ------------------------------------------------------------------------------------------------------------------- |
| `id`    | Key            | Yes | System-generated.                                                                                                   |
| `date`  | Date (no time) | Yes | At most one meal plan per date.                                                                                     |
| `meals` | List of Meal   | Yes | Displayed in MealType order: Breakfast, Lunch, Dinner, Snack (SORT-1). A plan with no items must not exist (6.2.6). |

**Meal** (child of Meal Plan)

| Field   | Type             | Req | Rules                                                                      |
| ------- | ---------------- | --- | -------------------------------------------------------------------------- |
| `id`    | Key              | Yes | Unique.                                                                    |
| `type`  | MealType (2.7)   | Yes | At most one meal of each type per meal plan.                               |
| `items` | List of MealItem | Yes | In the order they were added. A meal with no items must not exist (6.2.6). |

**Meal Item** (child of Meal). Each meal item is a **snapshot** taken from a recipe when the item is saved. Later edits to the recipe, or deleting it, do not change existing meal items.

| Field       | Type               | Req | Rules                                                                                                    |
| ----------- | ------------------ | --- | -------------------------------------------------------------------------------------------------------- |
| `id`        | Key                | Yes | Unique. Preserved when the item is edited or moved to another date or meal type.                         |
| `recipeId`  | Reference → Recipe | Yes | Not enforced. The recipe may later be deleted, and the meal item remains.                                |
| `name`      | Text               | Yes | A copy of the recipe's name at save time, without the source name.                                       |
| `servings`  | Decimal            | Yes | > 0. Defaults to 1.                                                                                      |
| `nutrition` | Nutrition (2.6.1)  | Yes | The **total** for this item, not per serving. Starts as recipe × servings and may be overridden (6.2.4). |

#### 2.6.1 Nutrition (value structure)

These are six numbers, each Decimal and ≥ 0: `calories`, `sodium` (mg), `sugar` (g), `carbs` (g), `fat` (g), `protein` (g). A recipe carries them per serving. A meal item carries them as the item's total.

### 2.7 Lookup lists (fixed reference data / static entities)

These lists are fixed by the application. Users cannot edit them. The order shown is the order used in pick lists.

**RecipeKind**

| Code       | Label    |
| ---------- | -------- |
| `homemade` | Homemade |
| `prepared` | Prepared |

**RecipeCategory** (17, in this order): Appetizer, Beverage, Breakfast, Bread, Grain, Pasta, Beef, Pork, Lamb, Poultry, Seafood, Vegetarian, Side Dish, Soup, Salad, Sauce, Dessert.

**Cuisine** (11, in this order): American, Chinese, French, Greek, Indian, Italian, Japanese, Mediterranean, Mexican, Middle Eastern, Thai.

**RecipeDifficulty** (in this order): Easy, Normal, Advanced.

**MealType** (in this order). The code value is the stored value, the editor label appears in the meal item editor, and the dashboard label appears on the dashboard:

| Code        | Editor label | Dashboard label | Dashboard query value |
| ----------- | ------------ | --------------- | --------------------- |
| `Breakfast` | Breakfast    | Breakfast       | `breakfast`           |
| `Lunch`     | Lunch        | Lunch           | `lunch`               |
| `Dinner`    | Dinner       | Dinner          | `dinner`              |
| `Snack`     | Snack        | Snacks          | `snack`               |

**WeekDay**

| Value | Label     |
| ----- | --------- |
| 0     | Sunday    |
| 1     | Monday    |
| 2     | Tuesday   |
| 3     | Wednesday |
| 4     | Thursday  |
| 5     | Friday    |
| 6     | Saturday  |

**UnitOfMeasure** (19, in this order). `Code` is the stable key. It is also the abbreviation shown in recipe ingredient lists.

| Code      | Name        | Type     | System    |
| --------- | ----------- | -------- | --------- |
| `ml`      | Milliliter  | volume   | metric    |
| `l`       | Liter       | volume   | metric    |
| `tsp`     | Teaspoon    | volume   | customary |
| `tbsp`    | Tablespoon  | volume   | customary |
| `floz`    | Fluid Ounce | volume   | customary |
| `cup`     | Cup         | volume   | customary |
| `pint`    | Pint        | volume   | customary |
| `quart`   | Quart       | volume   | customary |
| `gallon`  | Gallon      | volume   | customary |
| `mg`      | Milligram   | weight   | metric    |
| `g`       | Gram        | weight   | metric    |
| `kg`      | Kilogram    | weight   | metric    |
| `oz`      | Ounce       | weight   | customary |
| `lb`      | Pound       | weight   | customary |
| `piece`   | Piece       | quantity | none      |
| `item`    | Item        | quantity | none      |
| `each`    | Each        | quantity | none      |
| `pinch`   | Pinch       | quantity | none      |
| `serving` | Serving     | quantity | none      |

**UnitOfMeasure Type**: `weight`, `volume`, `quantity`. **UnitOfMeasure System**: `metric`, `customary`, `none`.

**Calorie Range** (Recipes screen filter only). The bounds are inclusive and apply to per-serving calories:

| Id  | Label    | Min  | Max       |
| --- | -------- | ---- | --------- |
| 1   | 0-500    | 0    | 500       |
| 2   | 501-750  | 501  | 750       |
| 3   | 751-1000 | 751  | 1000      |
| 4   | 1001+    | 1001 | unbounded |

**Nutritional Status** (computed, never stored; see Section 5): `in-zone`, `low-warn`, `low-danger`, `high-warn`, `high-danger`.

---

## 3. Default data

### 3.1 Seeded source

The system must always contain this source:

| id           | name               | description | url    |
| ------------ | ------------------ | ----------- | ------ |
| `restaurant` | Generic Restaurant | (none)      | (none) |

- **SRC-SEED-1** Generic Restaurant can never be deleted. The delete control is not shown for it.
- **SRC-SEED-2** It can be edited like any other source.
- **SRC-SEED-3** Its identity must be stable, so the system can always recognize it (for example, a fixed key or a static-entity record).

### 3.2 Default settings

These are the values in Section 2.1. The settings record is created with them on first use.

### 3.3 Lookup lists

These are all the lists in Section 2.7.

No recipes, other sources, or meal plans are seeded.

---

## 4. Authentication

- **AUTH-1** Users sign in with an email address and a password.
- **AUTH-2** A user who has forgotten their password can request a self-service reset by email from the sign-in experience.
- **AUTH-3** Every screen requires a signed-in user except the sign-in experience and the Error screen. An unauthenticated request for any other screen goes to sign-in.
- **AUTH-4** A successful sign-in goes to the Dashboard.
- **AUTH-5** Logout is a menu item (Section 7). It signs the user out and goes to sign-in.
- **AUTH-6** Opening the application root (`/`) goes to the Dashboard.
- **AUTH-7** The sign-in experience shows no navigation menu.

The look of the sign-in screen is not a requirement. The target platform's own sign-in UI is acceptable if it meets AUTH-1 to AUTH-7.

---

## 5. Nutritional status (color coding)

Nutrition summaries are compared to the daily targets in Settings. Each nutrient gets one of five statuses, and each status has a distinct marker.

### 5.1 Nutrients with a range (calories, protein, carbs, fat, sodium)

```
allowedDeviation = ((min + max) / 2) × (max(tolerance, 0) / 100)

min ≤ value ≤ max                            → in-zone
min − allowedDeviation ≤ value < min         → low-warn
value < min − allowedDeviation               → low-danger
max < value ≤ max + allowedDeviation         → high-warn
value > max + allowedDeviation               → high-danger
```

Example with the default calories (1950–2150, 10%): the deviation is 205. 1745–1949 is low-warn, below 1745 is low-danger, 2151–2355 is high-warn, and above 2355 is high-danger.

### 5.2 Nutrients with a maximum only (sugar)

```
allowedDeviation = max × (max(tolerance, 0) / 100)

value ≤ max                                  → in-zone
max < value ≤ max + allowedDeviation         → high-warn
value > max + allowedDeviation               → high-danger
```

### 5.3 Rules

- **NS-1** If the value, a bound, or the tolerance is missing or not a number, no status (and no marker) is shown.
- **NS-2** The targets are **daily**. They are applied to a day's totals and to a week's per-day averages.

### 5.4 Status markers

| Status        | Icon            | Color role      | Accessible label / tooltip |
| ------------- | --------------- | --------------- | -------------------------- |
| `in-zone`     | Filled circle   | success (green) | "In zone"                  |
| `low-warn`    | Bold down arrow | warning (amber) | "Low warning"              |
| `low-danger`  | Bold down arrow | error (red)     | "Low danger"               |
| `high-warn`   | Bold up arrow   | warning (amber) | "High warning"             |
| `high-danger` | Bold up arrow   | error (red)     | "High danger"              |

### 5.5 Where status markers appear

- The Dashboard nutrient cards (today's totals).
- Weekly summary cards (weekly averages).
- The nutrition tooltip on a day's title in the Weekly Plan (that day's totals).

Status markers do **not** appear on a meal item's nutrition tooltip, in a recipe's nutritional information, or on the Dashboard meal cards.

---

## 6. Functional requirements by area

### 6.1 Calculations

- **CALC-1 Meal totals.** A meal's nutrition is the sum of its items' nutrition.
- **CALC-2 Day totals.** A day's nutrition is the sum of all its meals.
- **CALC-3 Weekly summary.** For a week that starts on date _S_:
  - The week runs from _S_ to the last day of that week, as defined by the `weekStartDay` setting.
  - **Days with Meals** is the number of dates in the week that have a meal plan with at least one meal.
  - Each average is the week's nutrient total divided by Days with Meals. If no day has meals, the divisor is 1. Each average is rounded to the nearest integer.
- **CALC-4 Current week.** The current week starts on the most recent occurrence of `weekStartDay` on or before today. Next week starts 7 days later. The "N weeks ago" weeks start 7 × N days earlier.

### 6.2 Meal planning and logging

- **PLAN-1** Meals can be entered for any date in the week being viewed: past (logging what was eaten), today, or future (planning). Every meal item can be edited or removed at any time.
- **PLAN-2 Add item.** The user chooses a date (one of the 7 days of the viewed week), a meal type, a recipe, and servings. Nutrition fields are pre-filled and can be overridden. On save:
  - If no meal plan exists for the date, one is created.
  - If the plan has no meal of the chosen type, a meal of that type is added. It is displayed in its MealType position (SORT-1).
  - The item is appended to that meal.
- **PLAN-3 Recipe pick list.** It lists every recipe, in recipe order (SORT-2). A prepared recipe is shown as `Recipe Name (Source Name)`. A homemade recipe is shown by name only.
- **PLAN-4 Nutrition pre-fill and scaling.**
  - When a recipe is selected (and servings has a value), all six nutrition fields are set to the recipe's per-serving values × servings.
  - When servings changes (and a recipe is selected), all six **current** nutrition values, including any manual overrides, are scaled by `newServings / previousServings`.
  - The user can type any nutrition field directly to override it. The values are stored exactly as shown, without rounding.
- **PLAN-5 Edit item.** The editor opens with the item's current date, meal type, recipe, servings, and nutrition. On save:
  - Date and meal type unchanged: the item is replaced in place. Its position and id are kept.
  - Meal type changed, same date: the item is removed from the old meal and appended to the meal of the new type, which is created if needed. A meal left empty is removed.
  - Date changed: the item is removed from the original date and appended to the target date's meal of the chosen type. The target plan and meal are created if needed. The source meal is removed if it is left empty, and the source plan is removed if it has no items left. **This must happen as one atomic operation.**
  - In all cases the item keeps its id. Its `name` is refreshed from the selected recipe.
- **PLAN-6 Remove item.** After confirmation, the item is removed. A meal left with no items is removed. A meal plan left with no items is deleted. This is atomic.
- **PLAN-7 Plan history.** Meal plans are never deleted except as described in PLAN-5 and PLAN-6. The UI reaches the current week, next week, and the 4 previous weeks (Section 6.4.2).

### 6.3 Recipes

- **REC-1 Create.** The user first picks a type, Homemade or Prepared, and then fills in the editor for that type. The kind cannot be changed later.
- **REC-2 Homemade fields.** Name, Description, Category, Cuisine, Servings, Difficulty, Preparation Time (minutes), Cooking Time (minutes), Ingredients, Steps, and the six nutrition values (per serving).
- **REC-3 Prepared fields.** Name, Description, Category, Cuisine, Servings, Source, and the six nutrition values (per serving). The editor does not show difficulty, times, ingredients, or steps.
- **REC-4 Save rules.**
  - Save is enabled only when every required field is valid **and** (when editing) something has changed from the opened values.
  - On save, the name, description, ingredient names, and step instructions are trimmed.
  - Ingredient and step rows that are incomplete are dropped. An ingredient needs units > 0, a unit of measure, and a non-blank name. A step needs a non-blank instruction.
- **REC-5 Ingredient and step lists.**
  - Rows can be added, edited, deleted (after confirmation), and reordered by dragging a handle.
  - "Add Ingredient" and "Add Step" are disabled while any row in that list is incomplete.
  - A new row receives focus on its first field (units for an ingredient, instruction for a step).
  - Pressing **Enter** in an ingredient name or a step instruction adds a new row below.
- **REC-6 Unit-of-measure entry.** The unit field is a type-ahead list showing unit names. Typed text matches a unit when it is any of:
  - a case-insensitive prefix of the name,
  - an exact match for the code,
  - the name with spaces removed. Spaces and hyphens in the input are ignored.

  Pressing **Tab** selects the first match.

- **REC-7 Type-ahead pick lists.** Every pick list in the app (category, cuisine, difficulty, source, calorie range, date, meal type, recipe, week start day) supports type-ahead. Pressing **Tab** selects the first item whose label contains the typed text (case-insensitive). If nothing matches, or nothing was typed, the selection is cleared.
- **REC-8 Delete.** After confirmation, the recipe is deleted. Deleting a recipe is **not** blocked by meal items that reference it. Those items keep their snapshot (Section 2.6).
- **REC-9 Search and filter (Recipes screen).** A recipe is shown when **all** of the following hold:
  - **Keywords.** The search text is split on spaces, and **every** keyword must match (AND). A keyword matches, case-insensitively, when it is any of:
    - a substring of the recipe name, the description, or any ingredient name,
    - exactly equal to the recipe kind (`homemade` / `prepared`),
    - a substring of the recipe's source name.
  - **Category** equals the selected category (if one is selected).
  - **Cuisine** equals the selected cuisine (if one is selected).
  - **Calories** (per serving) fall within the selected calorie range (if one is selected).
- **REC-10 Count.** The screen shows "Displaying _X_ of _Y_ recipe(s)". It uses "recipe" when _Y_ = 1 and "recipes" otherwise.

### 6.4 Sources

- **SRC-1** Users can list, add, and edit sources.
- **SRC-2** A source can be deleted only when:
  - it is not Generic Restaurant, and
  - no recipe references it.

  If the user tries to delete a source that is in use, they are told it cannot be deleted. If the recipe list could not be loaded, deleting sources is disabled and the screen says so.

- **SRC-3** When a source is edited, clearing the description or URL removes the stored value. The name is saved trimmed.

### 6.5 Settings

- **SET-1** Users edit the targets, tolerance, and week start day from Section 2.1. Validation messages are listed in Section 9.
- **SET-2** **Reset** restores the form to the stored values. **Save** is enabled only when the form is valid and changed. Saving keeps the user on the Settings screen.
- **SET-3** Changing `weekStartDay` changes how weeks are computed everywhere (CALC-3 and CALC-4).
- **SET-4** The Settings screen shows the application name and version.

### 6.6 Ordering

All text comparisons below are case-insensitive.

- **SORT-1 Meals within a day.** A day's meals are always shown in MealType order: Breakfast, Lunch, Dinner, Snack. The order in which the meals were added does not matter. Items within a meal stay in the order they were added.
- **SORT-2 Recipes.** Recipes are sorted alphabetically by name. When names are equal, the homemade recipe comes first, then prepared recipes ordered by source name. This order applies to the Recipes grid (after filtering) and the Select Recipe pick list in the meal item editor.
- **SORT-3 Sources.** Generic Restaurant always comes first. All other sources follow, alphabetically by name. This order applies to the Sources for Recipes list and the Source pick list in the prepared-recipe editor.

---

## 7. Navigation

### 7.1 Main menu (desktop)

The menu is a permanent navigation rail on the left edge of every authenticated screen. Collapsed, it shows icons only. On mouse hover it expands to show labels. The density is compact. A divider separates two groups, and the items appear in this exact order:

| #   | Group   | Label              | Icon (Material Design Icons) | Destination         |
| --- | ------- | ------------------ | ---------------------------- | ------------------- |
| 1   | Main    | Dashboard          | `view-dashboard-outline`     | Dashboard           |
| 2   | Main    | Planning & Logging | `clipboard-list-outline`     | Planning & Logging  |
| 3   | Main    | Recipes            | `pasta`                      | Recipes             |
| —   |         | _(divider)_        |                              |                     |
| 4   | Utility | Settings           | `cog-outline`                | Settings            |
| 5   | Utility | Recipe Sources     | `room-service-outline`       | Recipe Sources      |
| 6   | Utility | Logout             | `logout`                     | Signs out → sign-in |

The menu item for the current section is highlighted as active.

### 7.2 Screen map

`(R)` means the navigation **replaces** the current history entry, so Back does not return to the screen being left. `(P)` means it **pushes** a new entry.

| Screen              | Route (current app)                                                     | Reached from                       | Exits                                                                                                        |
| ------------------- | ----------------------------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Sign-in             | `/login`                                                                | Unauthenticated access, Logout     | Success → Dashboard (R)                                                                                      |
| Dashboard           | `/dashboard`                                                            | Menu, root, sign-in                | Meal card → Today's Meal (P). This Week / Next Week card → Weekly Plan for that week (P).                    |
| Today's Meal        | `/dashboard/recipes?mealType={breakfast\|lunch\|dinner\|snack}`         | Dashboard meal card                | Close → Dashboard (P)                                                                                        |
| Planning & Logging  | `/planning`                                                             | Menu                               | Any week card → Weekly Plan for that week (P)                                                                |
| Weekly Plan         | `/planning/week?weekStartDate=YYYY-MM-DD`                               | Week cards, Add/Update Meal Item   | Add (+) → Add Meal Item (P). Item pencil → Update Meal Item (P). Close → **browser back** (previous screen). |
| Add Meal Item       | `/planning/add?weekStartDate=YYYY-MM-DD`                                | Weekly Plan                        | Save → Weekly Plan, same week (R). Cancel → Weekly Plan, same week (R).                                      |
| Update Meal Item    | `/planning/update?weekStartDate=…&mealPlanId=…&mealType=…&mealItemId=…` | Weekly Plan                        | Save → Weekly Plan, same week (R). Cancel → Weekly Plan, same week (R).                                      |
| Recipes             | `/recipes`                                                              | Menu                               | Recipe card → Recipe Detail (P). Add (+) → Pick a Recipe Type (P).                                           |
| Pick a Recipe Type  | `/recipes/add`                                                          | Recipes                            | Homemade → Add Homemade Recipe (R). Prepared → Add Prepared Recipe (R). Cancel → Recipes (R).                |
| Add Homemade Recipe | `/recipes/add-homemade`                                                 | Pick a Recipe Type                 | Save → Recipes (R). Cancel → Pick a Recipe Type (R).                                                         |
| Add Prepared Recipe | `/recipes/add-prepared`                                                 | Pick a Recipe Type                 | Save → Recipes (R). Cancel → Pick a Recipe Type (R).                                                         |
| Recipe Detail       | `/recipes/{id}`                                                         | Recipe card                        | Close → Recipes (P). Modify → Update Recipe (P). Delete → confirm → Recipes (R).                             |
| Update Recipe       | `/recipes/{id}/update`                                                  | Recipe Detail                      | Save → Recipe Detail (R). Cancel → Recipe Detail (R).                                                        |
| Sources for Recipes | `/sources`                                                              | Menu                               | Source row → Update Source (P). Add (+) → Add Source (P). Row delete (×) → confirm, stay on the list.        |
| Add Source          | `/sources/add`                                                          | Sources                            | Save → Sources (R). Cancel → Sources (R).                                                                    |
| Update Source       | `/sources/{id}/update`                                                  | Sources                            | Save → Sources (R). Cancel → Sources (R).                                                                    |
| Settings            | `/settings`                                                             | Menu                               | Save and Reset stay on the screen.                                                                           |
| Error               | `/error`                                                                | Invalid or missing `weekStartDate` | Menu only. No authentication required.                                                                       |

- **NAV-1** If the Weekly Plan or Add Meal Item screen is opened with a missing or invalid `weekStartDate`, the app goes to the Error screen.
- **NAV-2** The Weekly Plan shows the 7 days starting at the given `weekStartDate`. It does not re-align the date to the `weekStartDay` setting.
- **NAV-3** Sign-in shows no menu. The Error screen is displayed inside the normal shell, with the menu.

---

## 8. Screens

The screen titles below are exact. Unless stated otherwise, a title is a centered level-1 heading.

### 8.1 Dashboard — "Today's Outlook"

1. **Nutrient cards.** Six stat cards in a responsive grid, 3 per row on desktop, showing **today's** totals. The order is:

   | Label       | Icon             | Status rule    |
   | ----------- | ---------------- | -------------- |
   | Protein (g) | `food-steak`     | Range (5.1)    |
   | Sugar (g)   | `candy-outline`  | Max only (5.2) |
   | Carbs (g)   | `baguette`       | Range          |
   | Sodium (mg) | `shaker-outline` | Range          |
   | Fat (g)     | `french-fries`   | Range          |
   | Calories    | `fire`           | Range          |

   Each card shows a large centered icon, then "**Label:** value". The status marker sits in the card's top-right corner. If there is no plan for today, every value is 0.

2. **Meal cards.** Four stat cards, 4 per row on desktop: Breakfast (`coffee-outline`), Lunch (`food-outline`), Dinner (`food-turkey`), Snacks (`peanut-outline`). Each card shows that meal's total calories for today, or `N/A` if today has no meal of that type. The cards have no status marker. Clicking a card opens **Today's Meal** for that type.
3. A horizontal divider.
4. **Weekly summary cards** (8.10) titled "This Week" and "Next Week (Planning)". Each card opens that week's Weekly Plan.

### 8.2 Today's Meal (Dashboard drill-down)

- Its level-1 heading is the dashboard label of the meal type: Breakfast, Lunch, Dinner, or Snacks.
- For each item in today's meal of that type, in order, the screen shows:
  - "Planned servings: _n_", then
  - the full **Recipe View** (8.11), with the recipe name as a level-2 heading and its sections as level 3.
- If an item's recipe no longer exists, the screen shows the item's name as a level-2 heading and the text "Recipe unavailable."
- If there are no items, the screen shows "No recipes planned for this meal today."
- If the meal type in the URL is not recognized, the screen shows "This meal type is not recognized." and no heading.
- A **Close** button returns to the Dashboard.

### 8.3 Planning & Logging — "Planning & Logging"

- Level-2 heading **"Current Weeks"**, then a divider, then the weekly summary cards "This Week" and "Next Week (Planning)".
- Level-2 heading **"Recent Weeks"**, then a divider, then cards for the 4 previous weeks, newest first, titled "Weeks Ago: 1" to "Weeks Ago: 4".
- Clicking a card opens that week's Weekly Plan.

### 8.4 Weekly Plan — "Weekly Plan"

- A loading indicator shows while data loads.
- The screen shows one **Daily Summary Card** for each of the 7 days, stacked vertically:
  - **Title.** The full date, for example "Thursday, November 5, 2026". When the day has meals, hovering the title shows a tooltip with the day's six nutrition totals and their status markers (8.12).
  - **No meals.** If the day has no meals, the subtitle reads "No meals have been entered".
  - **Meals.** Otherwise, for each meal in MealType order (SORT-1), the meal type name is shown as a heading, followed by its items, indented. Each item row shows:
    - the item name (truncated if long),
    - a list icon (`format-list-bulleted`) whose hover tooltip shows the item's nutrition, without status markers,
    - a pencil button (primary color) that opens **Update Meal Item**,
    - a trash button (error color) that asks for confirmation: "Are you sure you want to delete this item from the meal?" On **Yes**, the item is removed and the week refreshes.
- A **Close** button, right-aligned below the days, goes back to the previous screen.
- A floating **+** button at the bottom right opens **Add Meal Item** for this week.

### 8.5 Add Meal Item — "Add Meal Item" / Update Meal Item — "Update Meal Item"

The editor is one card with these fields, two per row on desktop:

| Row | Left                                                                                                             | Right                                                            |
| --- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 1   | **Select Date**. The 7 days of the viewed week, shown as "Thursday, November 5" (weekday, month, day). Required. | **Select Meal Type**. Breakfast, Lunch, Dinner, Snack. Required. |
| 2   | **Select Recipe** (see PLAN-3). Required.                                                                        | **Servings**. Decimal. Required, > 0. Defaults to 1.             |
| 3   | **Calories** · **Sodium (mg)** · **Sugar (g)** (three per row)                                                   |                                                                  |
| 4   | **Carbs (g)** · **Fat (g)** · **Protein (g)**                                                                    |                                                                  |

- All nutrition fields are required, ≥ 0, and decimal.
- The **Cancel** and **Save** actions are at the bottom of the card. Save is enabled only when the form is valid and (when updating) something has changed.
- On Add, date, meal type, and recipe start empty. On Update, the fields start with the item's values. A loading indicator shows until the item is loaded.

### 8.6 Recipes — "My Recipes"

- **Search field.** It spans the full width, uses the placeholder "Search for a recipe...", and can be cleared.
- **Filters.** Three pick lists, three across, each clearable: **Category**, **Cuisine**, **Calorie Range**.
- **Count.** The count line (REC-10) is right-aligned, de-emphasized, and light weight.
- **Results.** Recipe summary cards (8.9) in a grid, 3 per row on desktop, in recipe order (SORT-2).
- **Empty states.** These are centered level-2 headings:
  - "No recipes found." when no recipes exist.
  - "No recipes match your search criteria." when the filters exclude everything.
- **Add.** A floating **+** button at the bottom right opens **Pick a Recipe Type**.

### 8.7 Pick a Recipe Type — "Pick a Recipe Type"

- Two clickable cards side by side. Each can also be activated with the keyboard (Enter or Space):
  - **Homemade**. Icon `gas-burner`. Text: "Simple to complex, some assembly is required."
  - **Prepared**. Icon `chef-hat`. Text: "Premade meals from a delivery service or restaurant."
- A right-aligned **Cancel** button below the cards.

### 8.8 Recipe Editor (Add Homemade, Add Prepared, Update Recipe)

These screens have no page title. The editor starts directly with its sections, in this order:

1. **Section "Basic Information"** (a level-2 heading with a divider):
   - **Name** (full width). Placeholder "Enter the name of the recipe...". It has focus when the editor opens.
   - **Description** (full width, multi-line).
   - **Category** | **Cuisine**.
   - **Servings** | **Difficulty** (homemade) or **Source** (prepared). The Source list shows source names in source order (SORT-3).
   - Homemade only: **Preparation Time (minutes)** | **Cooking Time (minutes)**.
2. Homemade only: **"Ingredients"** (a level-2 heading with a divider). Each row has:
   - units (narrow, about 1/12 of the width),
   - unit of measure (about 2/12),
   - **Ingredient** name (the remaining width),
   - a delete icon (`delete-forever`).

   Each row has a drag handle (`drag-vertical`) on its left. Below the rows is a text button, **Add Ingredient**. Deleting a row asks: "Are you sure you want to delete this ingredient?"

3. Homemade only: **"Steps"**. Each row has an **Instruction** field, a delete icon, and a drag handle. Below the rows is a text button, **Add Step**. Deleting a row asks: "Are you sure you want to delete this step?"
4. **"Nutritional Information Per Serving"**: **Calories** · **Sodium (mg)** · **Sugar (g)**, then **Carbs (g)** · **Fat (g)** · **Protein (g)**, three per row. All are required, ≥ 0, and decimal.
5. Right-aligned **Cancel** and **Save** buttons.

### 8.9 Recipe Summary Card (Recipes grid)

The card is clickable and full height within its grid row. It shows:

- **Title:** the recipe name. **Subtitle:** the category.
- **Chips, top row:**
  - cuisine (primary color),
  - homemade: difficulty (secondary color),
  - prepared: the source name (secondary color), or "UNKNOWN" if the source cannot be found.
- **Body:** the description.
- **Chips, bottom row:**
  - servings (icon `account-multiple-outline`, primary color),
  - homemade only: total minutes, prep + cook (icon `clock-time-four-outline`, secondary color),
  - "_N_ kcal" (icon `fire`, tertiary color).

### 8.10 Weekly Summary Card

The card is outlined, clickable, and keyboard-activatable (Enter or Space). It shows:

- **Title:** for example "This Week" or "Weeks Ago: 2".
- **Subtitle:** the date range, written `M/D/YYYY - M/D/YYYY`.
- "Days with Meals: **n**".
- The nutrition block (8.12), with the prefix "Average" and status markers.

### 8.11 Recipe Detail / Recipe View

The Recipe Detail screen shows the Recipe View followed by the **Close**, **Modify**, and **Delete** buttons. Deleting asks "Are you sure you want to delete _{name}_?"

The Recipe View shows:

1. The recipe name as a heading.
2. The description, with line breaks preserved.
3. Two chips: cuisine (primary color) and category (secondary color).
4. Stat cards (icon above "**Label:** value", no status):
   - **Homemade:** Difficulty (`chef-hat`), Servings (`account-multiple-outline`), Prep Time "_n_ minutes" (`clock-outline`), and Cook Time "_n_ minutes" (`timer-outline`), 4 across.
   - **Prepared:** Source (`storefront`) and Servings, 2 across.
5. Homemade only, after a divider, two columns:
   - **Ingredients:** a square-bulleted list. Each line reads "_units code name_", for example "2 cup Flour". For the unit `item`, the code is omitted, for example "2 Eggs".
   - **Steps:** a numbered list.
6. A divider, then **"Nutritional Information"** with the nutrition block (8.12), without status markers, then a divider.

### 8.12 Nutrition block

The values are laid out in two columns:

| Left column   | Right column  |
| ------------- | ------------- |
| Calories: _n_ | Sodium: *n*mg |
| Protein: *n*g | Fat: *n*g     |
| Carbs: *n*g   | Sugar: *n*g   |

- Labels are bold. An optional prefix such as "Average" goes before each label.
- When targets are supplied, a status marker comes before each line.

### 8.13 Sources for Recipes — "Sources for Recipes"

- A loading indicator shows while sources or recipes load. If there are no sources, the screen shows the level-2 heading "No sources found".
- Otherwise it shows a list with one row per source, in source order (SORT-3), displaying the name. Clicking a row opens Update Source.
- Each row except Generic Restaurant has a close icon (`close`) at its right end. The icon is hidden when recipes failed to load.
  - Clicking the icon for a source that is in use shows a dialog titled "Source in use", with the message "This source is used in recipes and cannot be deleted." and an **OK** button.
  - Otherwise it asks "Are you sure you want to delete _{name}_?" **Yes** deletes the source, and the user stays on the list.
- If recipes failed to load, the screen shows the centered error-colored text "Recipes have failed to load, deletion of sources is disabled".
- A floating **+** button at the bottom right opens Add Source.

### 8.14 Source Editor (Add Source, Update Source)

These screens have no page title. The fields are:

- **Name** (full width). Placeholder "Enter the name of the food source...".
- **Description** (multi-line).
- **URL**.

Right-aligned **Cancel** and **Save** buttons follow. Save is enabled only when the form is valid and (when updating) something has changed.

### 8.15 Settings

- **Heading:** "KWS Daily Forkcast - v*{version}*". The current version is 2.2.0.
- **Form rows**, with min and max side by side for each range:
  1. Minimum / Maximum Daily Calories (kcal)
  2. Minimum / Maximum Daily Protein (grams)
  3. Minimum / Maximum Daily Fat (grams)
  4. Minimum / Maximum Daily Carbs (grams)
  5. Minimum / Maximum Daily Sodium (mg)
  6. Maximum Daily Sugar (grams), full width
  7. Tolerance (%), full width
  8. Week Start Day (Sunday … Saturday), full width
- **Actions:** right-aligned **Reset** and **Save**.

### 8.16 Error

The screen is centered and marked as an alert. It shows:

- a very large icon (`death-star-variant`),
- the title "I find this failure to load to be disturbing." (about 1.5rem),
- the subtitle "This is not the page you are looking for." (about 1rem, light weight).

### 8.17 Dialogs

Dialogs are at most 600px wide.

**Confirmation dialog**

- Title: "Are you sure?"
- Body: a 64px `help-rhombus` icon (error color for destructive actions), then the question.
- Actions: **Yes** (primary) and **No** (secondary). No closes the dialog without acting.

**Notification dialog**

- Body: a 64px icon chosen by type, then the message:
  - error: `alert-circle`, error color,
  - warning: `alert`,
  - info: `information`.
- A single **OK** button closes the dialog.

---

## 9. Validation messages

Each message appears inline under its field. The forms do not submit while any field is invalid.

| Rule                                  | Message                                                                                             |
| ------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Required (blank text or no selection) | `Required`                                                                                          |
| Positive number                       | `Must be a positive number` (`Must be a valid positive number` for non-numeric input)               |
| Zero or greater                       | `Must be zero or greater` (`Must be a valid number zero or greater` for non-numeric input)          |
| Range min < max (Settings)            | `Minimum {nutrient} must be less than maximum {nutrient}` (nutrient in lower case, e.g. "calories") |
| Range max > min (Settings)            | `Maximum {nutrient} must be greater than minimum {nutrient}`                                        |
| Tolerance ≤ 100                       | `Tolerance must be 100 or less`                                                                     |
| Unique name (recipe, source)          | `"{trimmed name}" already exists`                                                                   |
| URL                                   | `Must be an http or https URL`                                                                      |

Field-to-rule mapping:

- **Recipe:** Name (required, unique in scope); Category, Cuisine, Difficulty, Source (required); Servings (required, positive); Prep/Cook time (required, ≥ 0); nutrition (required, ≥ 0).
- **Ingredient row:** units (required, positive), unit (required), name (required).
- **Step row:** instruction (required).
- **Meal item:** date, meal type, recipe (required); servings (required, positive); nutrition (required, ≥ 0).
- **Source:** name (required, unique); URL (optional, must be http/https).
- **Settings:** every field required; mins and maxes positive with the min < max cross-check; tolerance 0–100; week start day required.

---

## 10. Look and feel (desktop)

The application follows **Material Design 3**, as provided by Vuetify's MD3 blueprint. A target system must reproduce the same hierarchy, density, color roles, and component styling as closely as its UI toolkit allows.

### 10.1 Theme

- **TH-1** The app follows the operating system's light/dark preference automatically. There is no in-app toggle.
- **TH-2** The color roles are:

  | Role       | Light     | Dark                                 |
  | ---------- | --------- | ------------------------------------ |
  | primary    | `#6750A4` | `#2196F3`                            |
  | secondary  | `#B4B0BB` | `#54B6B2`                            |
  | tertiary   | `#7D5260` | (not defined; falls back to default) |
  | error      | `#B3261E` | `#CF6679`                            |
  | success    | `#4CAF50` | `#4CAF50`                            |
  | warning    | `#FB8C00` | `#FB8C00`                            |
  | info       | `#2196F3` | `#2196F3`                            |
  | background | `#FFFFFF` | `#121212`                            |
  | surface    | `#FFFBFE` | `#212121`                            |

- **TH-3** The typeface is **Roboto** (weights 100–900). Icons are **Material Design Icons**. The `mdi-` names in this document identify each icon, and an equivalent icon set is acceptable if the meaning matches.

### 10.2 Layout

- **LAY-1** The navigation rail is permanent on the left and expands on hover (7.1). The content area fills the rest of the window.
- **LAY-2** Page content is centered, with a **maximum width of 1024px** and 2rem padding. The content area scrolls independently of the rail and fills the viewport height.
- **LAY-3** Page titles are centered level-1 headings. Section headings are level-2 headings followed by a divider.
- **LAY-4** Forms use a 12-column responsive grid. Paired fields are side by side on desktop.

### 10.3 Components

- **CMP-1 Buttons.** Action buttons are **text** style, not filled, with fully rounded corners:
  - Save and Modify use primary color.
  - Cancel, Close, and Reset use secondary color.
  - Delete uses error color.
- **CMP-2 Floating add button.** On Recipes, Sources, and the Weekly Plan, a primary, tonal, round **+** floating button sits at the bottom-right of the page.
- **CMP-3 Inputs.** Text fields, text areas, number inputs, and pick lists use the **outlined** variant. Pick lists are type-ahead autocompletes (REC-7). Optional pick lists in filters are clearable.
- **CMP-4 Cards.** Cards have large rounded corners. Weekly and daily summary cards use the outlined variant.
- **CMP-5 Chips.** Chips are small, with slightly rounded corners and 4px spacing.
- **CMP-6 Lists.** Each list item, such as a source row or a menu item, has:
  - a 1px border at 12% opacity,
  - an 8px corner radius,
  - 8px padding and an 8px bottom margin.

  On hover, the background tints to 4% and the border darkens to 20%. List backgrounds are transparent.

- **CMP-7 Tooltips.** Nutrition tooltips are 350px wide and appear below their trigger.
- **CMP-8 Loading.** A circular indeterminate indicator shows while data loads.
- **CMP-9 Keyboard.** Clickable cards such as Weekly Summary and Pick a Recipe Type respond to Enter and Space.

### 10.4 Application identity

- The application name is "KWS Daily Forkcast". It replaces the current app's name, "Meal Planner". It is used in the browser tab title and the Settings heading.
- The app has a favicon and an app icon (`public/favicon.ico`, `public/icon.png`).

---

## 11. Non-functional requirements

- **NFR-1 Atomicity.** Moving a meal item between dates (PLAN-5) and removing a meal item (PLAN-6) must each be a single atomic change. A failure must not leave the item duplicated, lost, or an empty meal or plan behind.
- **NFR-2 One plan per date.** The system must never hold two meal plans for the same date.
- **NFR-3 Shared data.** Changes made by one household member are visible to the other. The current app updates lists live, but a refresh on navigation is acceptable.
- **NFR-4 Access control.** All business data is readable and writable only by authenticated users (Section 4).
- **NFR-5 Dates.** Meal plan dates are calendar dates in the user's local time zone. "Today" is the local date.

---

## 12. Known defects in the current app (do not replicate)

- When a source is edited and its description or URL is cleared, the current app keeps the old stored value. Required behavior: clearing the field removes the value (SRC-3).
- The current app saves a source name without trimming it, although the uniqueness check trims. Required behavior: the name is stored trimmed (Section 2.2).
- The current app shows a day's meals in the order each meal type was first added to that date. Required behavior: Breakfast, Lunch, Dinner, Snack (SORT-1).
- The current app applies no sort to the Recipes grid, the Sources list, or the recipe and source pick lists, so they appear in storage order. Required behavior: SORT-2 and SORT-3.

---

## 13. Where the README differs from the code (code wins)

| Topic               | README says                                                                                             | Code does (and this document requires)                                                                                                                                                                                                                                                |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nutritional targets | Calorie limit, sugar limit, and protein target; tolerance applied symmetrically around a single target. | Min/max ranges for calories, protein, carbs, fat, and sodium, plus a maximum only for sugar. Tolerance widens each range by a percentage of its midpoint, or of the max for sugar (Section 5).                                                                                        |
| Status colors       | Yellow = under, green = within, red = above.                                                            | Five statuses: green circle = in range; amber arrow = outside range but within tolerance (low or high); red arrow = beyond tolerance (low or high) (5.4).                                                                                                                             |
| Dashboard           | Current and upcoming week stats (days planned, highest calories, protein, carbs) plus previous weeks.   | "Today's Outlook" shows today's six nutrient totals with status, today's calories per meal type with a drill-down, and This Week / Next Week cards with per-day **averages** of all six nutrients. Previous weeks are not on the Dashboard; they are on Planning & Logging (4 weeks). |
| Search              | Matches name and recipe type.                                                                           | Also matches description, ingredient names, and source name. Multiple keywords are ANDed (REC-9).                                                                                                                                                                                     |
| Meal slot name      | "Snacks".                                                                                               | The stored value and the editor label are "Snack". The dashboard label is "Snacks".                                                                                                                                                                                                   |
| Calculate Nutrition | Described as a feature.                                                                                 | Present in code, but **excluded** from these requirements by decision (Section 1.2).                                                                                                                                                                                                  |
| Generic Restaurant  | Described as an emulator seed.                                                                          | Required default data (Section 3.1).                                                                                                                                                                                                                                                  |

---

## 14. Accepted current behavior

These behaviors were reviewed and are acceptable for now.

1. **Error screen shell.** The Error screen is displayed inside the main shell, with the menu, even for an unauthenticated user.
2. **Weeks reachable in the UI.** Only the current week, next week, and the 4 previous weeks are reachable from the UI. Older plans are retained but not navigable.
