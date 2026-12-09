# Nutrition Concierge — v7.45.0

Single-file React PWA. No build step. Edit `index.html`, push, GitHub Pages rebuilds in ~30 seconds.

**Live:** https://marianishawn-sys.github.io/health-dashboard/

---

## v7 — Closed-Loop Inventory + Recipes + Grocery System

### M1 · v7.0.0 — Ingredient Registry + Pantry Inventory
- **Ingredient registry** (`ingredients[]`) — canonical items with `id`, `name`, `defaultUnit`, `category`. All pantry entries and recipe ingredients reference registry by `itemId`.
- **Schema v4 migration** — idempotent. Preserves existing pantry items, name-matches to seed registry, merges 26 seed inventory entries for first-time installs.
- **25 seeded ingredients** — Freezer, Fridge, and Pantry staples (strip loin, chicken, eggs, EVOO, etc.)
- **New Pantry tab UI** — grouped by Freezer / Fridge / Pantry. Two tracking modes:
  - **Count** — inline ±stepper. Border turns 🟡 at ≤ par level, 🔴 at 0.
  - **State** — have / low / out pill toggles.
- **Expiry tracking** — per-item date picker + N/A checkbox. Items expiring within 3 days → yellow; expired → red.
- **"Never flag"** — items like sourdough starter get no status colour.
- **Show Flagged** toggle — surfaces all at-risk items.
- **Pantry scan + manual add** — AI scan links to registry; manual add creates registry entry + pantry item.
- **Unit conversion helpers** — `toBaseUnit`/`fromBaseUnit` for weight/volume/count families.

### M2 · v7.1.0 — Grocery List Revamp
- **groceryList schema** replaces old `grocery`. Each item has `source: "manual"|"low"|"plan"|"coach"`.
- **NEEDS RESTOCKING section** — auto-derived from 🟡/🔴 pantry items; shows OUT/LOW badge; "+ LIST" button adds to shopping list as `source:"low"`.
- **Shopping list** — checkboxes, optional qty+unit, source badges (LOW/PLAN/COACH).
- **Done section** — checked-off items at 55% opacity.
- **DONE SHOPPING** — clears all checked items.
- **Migration** — `migrateGroceryList` renames old `grocery` → `groceryList` with `source:"manual"`.

### M3 · v7.2.0 — Recipe Library
- **RECIPES tab** added between GROCERY and PANTRY.
- **Recipe schema** — `{ id, name, servings, ingredients[{itemId, quantity, unit}], instructions, createdAt }`.
- **Recipe editor** — modal with ingredient search (live dropdown from registry), per-row qty+unit, instructions.
- **Collapse/expand** recipe cards showing ingredient count and servings.
- **AI Recipe Parser** — paste free-text recipe → Claude extracts name/servings/ingredients/instructions, fuzzy-matches to ingredient registry, creates new registry entries for unknowns, opens editor for review.

### M4 · v7.3.0 — Meal Plan Builder
- **MEAL PLAN section** embedded in Grocery tab (collapsible).
- **7-day rolling calendar** — each day has a searchable recipe picker and adjustable servings count.
- **BUILD SHOPPING LIST** — demand calculation:
  1. Sums ingredient quantities across all planned meals (scaled by servings ratio).
  2. Subtracts pantry count-tracked stock (same unit family only).
  3. State-tracked items: `"have"` = sufficient; `"low"`/`"out"` = left in NEEDS RESTOCKING.
  4. Replaces all previous `source:"plan"` grocery entries with fresh shortfall list.

### v7.45.0 — Recipes log like every food (both tabs)
- Logging or editing a recipe uses the standard portion screen with BY SERVINGS and BY WEIGHT. The serving line states its size (e.g. "1 cup = 172 g") and editing it is remembered on the recipe (`servingUnit`, and `estServings` for per-gram recipes).

### v7.44.0 — Estimated servings for 1 g = 1 serving recipes
- Per-gram recipes carry an editable estimate of how many servings a batch makes (`estServings`). Cards show "923 g batch · ≈ 2 servings (~462 g each)" with macros per serving; logging offers ½ / 1 / 1½ / 2 serving buttons in grams.

### v7.43.0 — Coach can remove grocery items
- `coach-grocery.json` items may carry `"op": "remove"`: every grocery row with a matching name is removed (case, spacing, plural "s" and a trailing "(312g)" note ignored), from both the shopping list and the legacy list. Items without `op` are added as before.

### v7.42.0 — Plan future days
- ▶, swipe left and the date pickers now go past today, so you can plan tomorrow or the week. Future days are marked TOMORROW / IN N DAYS · PLANNING.

### v7.41.0 — Recipe entry editing, recent-first food list, native units, decimals
- Tapping a logged recipe opens the right numbers (per-gram recipes edit in grams, others in servings). Per-gram recipes log as "542 g".
- Before you search, the food list shows what you logged in the last 5 days — this meal first, then other meals — then everything else.
- Portions open in the unit you last used, else the label unit (oz, cup, tbsp…), else ounces for liquids. New recipe rows start in the ingredient's own unit.
- Decimal amounts work in recipe quantities, recipe servings and meal-plan servings. Package units like "2lb bag" convert correctly.
- Recipes tab "Add to Diary" button shows ✓ ADDED.

### v7.40.0 — No more sign-in on every launch (private connector)
- A small Apps Script web app in your own Google account ("Nutrition Concierge Connector") reads/writes only `dashboard-data.json` and the `coach-*.json` drop files, protected by a long secret key stored on each device. The connector link + key live in the data file (`connector`), so a device that signs in with Google once remembers it and never asks again.
- Offline launches open on the device backup; if the connector is ever unreachable/unauthorized the app falls back to Google sign-in for that session and shows why. **Sign out** forgets the connector on that device.
- To revoke access: in the Apps Script project, change `KEY` (and the `connector.key` in the data file) or archive the deployment.

### v7.39.0 — Every recipe ingredient has macros + real unit conversions
- **Unit conversion rebuilt** (`gramsPerUnit(unit, ingredient)`): MyFitnessPal-import units (`1 portions`, `tbsp (15g)`, `milliliter`, `fluid ounce`, `container (900 ml ea.)`, `container (1.8 cup (121 g) ea.)`, butter `stick`, `dash`…) now convert properly instead of silently counting as 100 g. Cups/spoons use each ingredient's own density (new optional ingredient field `gPerCup`, e.g. flour 125 g/cup), and a label weight on a cup/spoon that contradicts the density is ignored.
- **Data**: all 459 recipe ingredients that had no macros now have them (plus per-item size and cup density); every recipe's per-serving macros recomputed and cross-checked against the old MyFitnessPal totals. Ciambelle kept on its MFP total pending which version is used.
- **Meal search**: only stocked items are labelled 🫙 PANTRY at the top; other ingredients appear after recipes as 🧂 INGREDIENT (best 6 matches).

### v7.38.0 — Conflict-safe sync (no more silent overwrites)
- Before every save the app checks whether the Drive file changed elsewhere (another device, the coach, or a manual edit). If so it **merges** item-by-item instead of overwriting: recipes, ingredients, foods, pantry, grocery, meal plan and every log entry from both sides are kept. Same-field conflicts go to the device saving.
- Saves are serialized; unsynced device work found at load is merged with Drive, not swapped in wholesale.
- Fixes the stale-phone overwrite that erased the sourdough loaf / crumpet / flour edits on 2026-10-15.

### v7.37.0 — Readable recipe instructions
- Recipe cards keep line breaks in instructions (numbered steps and notes sections no longer collapse into one italic paragraph).

### v7.36.0 — Recipes from photos: real ingredient lists + steps
- Recipe editor 📷 now asks: **Whole recipe** (camera, or 1–5 gallery photos for multi-page recipes/screenshots) or **One ingredient** (label/barcode). Whole-recipe mode fills the open recipe with line-item ingredients (macros looked up), servings, and numbered instructions — merging, not overwriting.
- Recipes tab CREATE WITH AI: 📷 CAMERA + 🖼️ PHOTOS (multi-photo).
- Steps are transcribed verbatim, never invented. A photo of just a finished dish gets an **estimated** typical ingredient breakdown with a warning banner to check amounts.
- Photos are downscaled to 1600 px before upload (avoids API size errors on big phone photos).

### v7.35.0 — Accurate "1 g = 1 serving" recipes
- Per-serving macros keep 3 decimals when a serving is tiny (kcal < 20), so weigh-the-batch / weigh-the-scoop recipes log accurately. Previously 2.218 kcal/g was stored as 2 (~10% undercount per scoop). Normal recipes unchanged.

### v7.34.0 — Recipe editor: hand-edited amounts now count
- Editing an ingredient's **quantity or unit** in the recipe builder now clears any stored per-row `grams` override (left over from a scan or AI parse). Previously that stale gram value silently overrode what you typed, so the recipe total ignored your edit (a tuna row typed as 394 g was still counted as 85 g). Amounts you type now drive the macros.

### v7.33.0 — Meal search: AI/web always available + tighter relevance
- **🤖 ASK AI / 🌐 SEARCH WEB always shown** once you type 2+ chars (not only when local results are empty), so loose matches no longer hide the internet/AI escape hatch. AI reliably handles arbitrary foods ("cheese steak sandwich").
- `scoreFood` requires a majority of a multi-word query's words to match (no more every-cheeseburger for "cheese steak sandwich"). AI lookup surfaces real errors.

### v7.32.0 — Stocked items always in meal search · edit-by-serving · volume units
- **Stocked pantry items always appear in the 🫙 pantry section** of the meal search (even after being logged, e.g. Turkey Pepperette), de-duped from the logged list. "Needs macros" stubs limited to real stocked items.
- **Editing a serving-logged entry** now always offers the BY-SERVING toggle (reconstructs the food's serving info if lost) — was weight-only.
- **Volume units** g/oz/lb/ml/cup/tbsp/tsp in the portion adjuster + edit screen (`unitToGrams`/`gramsToUnit` + `WEIGHT_UNITS`). Recipes already accept them via free-text.

### v7.31.0 — Meal search order: pantry at the top
- Reordered meal-search results so 🫙 pantry leads: pantry (macros) → pantry (needs macros) → previously-logged → 🍳 recipes.

### v7.30.0 — Recipes loggable from the meal search
- Searching to add a food to a meal now shows a **🍳 RECIPES** section (recipes with per-serving macros matching the query), alongside 🫙 PANTRY and logged foods. Tap one → servings picker (stepper + 0.5/1/2/3 presets + live macro preview) → logs perServing × servings. New `RecipeLog` component + `logRecipeEntry`; FoodPicker gains `onLogRecipe`.

### v7.29.0 — Data-safety / resilience
- **Device backup:** every change is mirrored to localStorage BEFORE the Drive write, so a failed save can't lose it. If a reload finds the local backup NEWER than Drive (saves had been failing), it keeps local + pushes it up; if the Drive READ fails (token broke), it falls back to the local backup instead of going empty.
- `writeDriveFile` now checks `res.ok` and throws the real HTTP status (no silent "saved" on a failed write); writes compact JSON.
- **Settings → DATA BACKUP:** EXPORT all data to a file, RESTORE from a backup file.

### v7.28.0 — Pantry search bar
- A search box at the top of the Pantry tab filters freezer/fridge/pantry lists **live** as you type (substring on item name). Category headings for non-empty groups stay; empty ones hide. Clear (×) resets.

### v7.27.0 — Recipe builder redesign · Phase 2 (scan / units / quick-add)
- **Per-ingredient 📷 scan** in the builder — scans a barcode/label (reuses PantryScan), registers the ingredient with its macros, drops it in as a row.
- **Natural units:** `gramsPerUnit` now converts cup/tbsp/tsp/pinch (~water density), so rows in those units compute grams + macros instead of falling back.
- **QUICK ADD chips:** your most-used ingredients (recipes + pantry, macro'd only) as one-tap chips when the search box is empty.

### v7.26.0 — Recipe builder redesign · Phase 1 (full-screen + photo/paste)
- **Full-screen builder** replaces the cramped modal: sticky Cancel/Save header, name, servings **stepper**, ingredient rows that each show their **macro contribution** (g · kcal · P/C/F) or a "no macros" flag, inline **create-new-ingredient**, **live PER SERVING totals + whole-recipe kcal**, instructions.
- **Create WITH AI:** **📷 From Photo** (snap a recipe card / cookbook page / screenshot → AI extracts ingredients + macros → opens the builder pre-filled) and **📋 Paste text** (or URL). Shared pipeline: `buildRecipeSpec` / `callAnthropic` / `extractJSON` / `applyParsedRecipe` for both text + image.
- Phase 2 (per-ingredient barcode scan, natural units, recents/favorites) still to come.

### v7.25.0 — Pantry macros entered per serving (label), not per 100g
- The item edit screen now takes the **serving size first**, then **macros PER SERVING** — enter the label values directly. They convert to per-100g internally on save and back for display on open, so no more manual per-100g math for any pantry/fridge/freezer item.

### v7.24.0 — Recipes: parse fixed, macros computed, add-ingredient inline
- Fixed **"parse failed: failed to fetch"** — `parseRecipe` was missing the `anthropic-dangerous-direct-browser-access` header that every other AI call has.
- Recipes now get real macros: the parser asks for per-ingredient **grams + per-100g macros**, `computePerServing()` sums them ÷ servings → `recipe.perServing` (so recipes are loggable), and the editor shows a **live per-serving macro preview**.
- The recipe editor can **add a new ingredient inline** — the search always offers "＋ Add '<text>' as new ingredient", which creates the registry item and pulls its macros via AI (`createIngredient`). Existing items with no macros show a NO MACROS tag.

### v7.23.0 — In-app update detection
- Browser / installed-PWA caches can pin an old build (clearing Chrome's browsing data does **not** clear an installed app's storage — that's a separate "Clear storage" under App info). The app now polls its own deployed `index.html` cache-busted (on load, then every 5 min), compares the `VERSION` constant, and shows a tappable **"⟳ UPDATE AVAILABLE (vX.Y.Z) — TAP TO RELOAD"** bar above the bottom nav that hard-reloads with a cache-busting query.
- **Stale-version debugging:** check `/health-dashboard/` **and** `/health-dashboard/index.html` (the PWA `start_url`) — they're separate cache entries. If both serve the new version and there's no service worker (there isn't one), the staleness is client-local.

### v7.22.0 — Swipe to change day (Today tab)
- **Swipe right → previous day, swipe left → next day** (never past today). Bound to the Today tab's own container so overlays (food picker, edit/copy sheets) don't change the day behind them; ignores mostly-vertical gestures (scroll / pull-to-refresh) and swipes starting within 28px of a screen edge (Android back gesture). 60px minimum travel.

### v7.21.0 — Move an entry between meals + copy a whole meal
- **Move:** the edit screen has a **MEAL picker** (BRE/LUN/DIN/SNA). Change it and the entry moves out of its old slot into the new one on save (hint: "Will move from DINNER → LUNCH"). `saveEditedEntry` takes an optional `newSlot`.
- **Copy meal:** each meal header shows a **⧉ COPY** button (when it has entries) → sheet to pick a target **date + meal**, then clones every entry there (fresh ids/timestamps, immediate save) with a confirmation toast. Page back a few days and re-copy the same meal onto today.

### v7.20.0 — Edit diary entry reuses PortionAdjust (count/serving + clearable qty)
- Editing a logged diary entry now opens the **same PortionAdjust** used when adding, pre-filled to the entry's current portion. So a count/serving entry (eggs, sticks…) edits **by that unit** with a BY-WEIGHT toggle — not weight-only — and the quantity field is **fully clearable** (fixes the stuck-first-digit bug that only affected the edit modal).
- `PortionAdjust` gained optional props (`initial`, `logLabel`, `onDelete`, `initialNotes`, `title`); `EditEntryModal` is a thin wrapper (reconstructs a food from the entry's stored macros if the library food is gone). Removed the duplicated weight-only edit UI.

### v7.19.0 — Dismiss (✕) restock suggestions + data cleanup
- **NEEDS RESTOCKING rows have an ✕** to dismiss an item (sets the pantry item's `neverFlag` → stops flagging it low/out/expiring). Reversible from the item's edit screen via a **"Restocking alerts ON/OFF"** toggle.
- **Data (2026-07-01):** backfilled macros + servings for 13 pantry foods that were missing them (onions, carrots, bananas, tomatoes, cherries, rapini, green onions, Oikos Pro yogurt, salsa, cumin, paprika ×2, San Pellegrino) — Band-aids & dishwasher rinse aid left macro-less on purpose (non-food). Merged the duplicate **Cucumber** pantry entry (qty folded together). Backup: `dashboard-data.backup-2026-07-01T*.json`.

### v7.18.0 — Grocery add links to existing pantry items
- Manual grocery add now shows **pantry autocomplete**: as you type, items you already stock appear ("IN YOUR PANTRY — TAP TO LINK") with their category + current qty. Tapping one adds a grocery item **linked by `itemId`**, so checking it off later updates that exact pantry item (no duplicate, macros already present). Typing an exact stocked name + ADD links it automatically too.
- Coach `coach-grocery.json` ingest already links by exact ingredient name (unchanged).

### v7.17.0 — Grocery purchase pulls macros + no duplicates; pantry sorted A–Z
- Checking off a grocery item now **pulls macros** into the pantry item — reuses known macros (the linked ingredient, or a matching food/ingredient), else an **AI lookup** when a key is present — so it's loggable with real macros in the diary.
- `stockPantry` matches by **id → exact name → normalized name** (case/space/plural), so an already-stocked item gets its quantity **incremented instead of duplicated**. Macros also backfill onto a matched macro-less ingredient.
- **Pantry tab now lists freezer / fridge / pantry items alphabetically (A–Z)** by default; "flagged first" keeps status order, then A–Z within each status.

### v7.16.0 — Grocery list ↔ pantry linked (purchased → stock, scan → clear)
- **Check off a grocery item** → a **PURCHASED** popup (quantity + unit + freezer/fridge/pantry). **✓ ADD TO PANTRY** creates or **increments** the pantry item (real restock) and removes it from the grocery list; **"just check off"** moves it to DONE as before.
- **AI pantry scan** (single + bulk) now also **clears matching items off the grocery list** (matched by ingredient id or exact name); the toast reports the count.
- Links by the ingredient the grocery item already points to (LOW/COACH/PLAN items carry it), so checking a "low" item bumps that exact pantry count and clears it from NEEDS RESTOCKING. New module helper `stockPantry()`.

### v7.15.0 — Pull-to-refresh
- Installed PWAs disable Chrome's native pull-to-refresh, so the app implements it: **long swipe down from the top** (when signed in) re-runs `loadData()` — re-pulling `dashboard-data.json`, re-ingesting coach files, syncing the API key — with **no page reload**, so no re-login and the UI stays put. Non-passive touch listeners armed only at scroll-top with no modal open; resisted drag + animated spinner. (A new app *version* still needs a full reopen/hard-refresh.)

### v7.14.1 — Scanned items use the label's serving size (not 100g)
- When a nutrition label/barcode is scanned, the label's **serving size** becomes the default portion in both the pantry and the Today food list.
- **MealScan** (Today tab): prompt reads `servingG` + `servingUnit` from a visible label; the food it builds defaults `PortionAdjust` to "1 serving (Xg)" instead of the plate-estimate/100g. No label → unchanged (visible-grams estimate).
- **PantryScan**: `servingG` is now always required and explicitly read from the Nutrition Facts serving size (e.g. "Per 40g" → 40), not left null.
- `addFoodToPantry` carries `servingUnit` through when a scanned food is added.
- **Data sweep (2026-06-23):** all 89 pantry items + 3 loggable library ingredients backfilled with real serving sizes (count units like apple/patty/drumstick where natural); fixed 3 broken servings (grated Grana Padano 1064g→5g, coleslaw 400→85, pickles 500→30). Then a **curated macro backfill** gave 34 common recipe ingredients real macros + servings (sour cream, heavy cream, tomato paste, ghee, kidney beans, pecans, chia, etc.) — searchable foods went ~90→124. The remaining ~477 macro-less recipe ingredients (duplicates + junk fragments) were left invisible-in-search on purpose. Backups: `dashboard-data.backup-2026-06-23T*.json` in the Health Concierge folder.

### v7.14.0 — Pantry decrements on diary log + macro lookup on manual add
- Logging a **pantry-sourced food from the Today tab** now decrements that pantry item's stock (count-tracked items), matching the Pantry tab's "Add to Diary". Pantry-derived foods carry `pantryItemId`; older logged copies are detected by their `ing_`-prefixed id. `gramsPerUnit` hoisted to module scope (shared by `PantryTab` + `useFood`).
- Manual **"Add to pantry"** has a **🔎 LOOK UP MACROS** button — reuses macros from the food library/ingredients if known, else an AI lookup — and saves `per100g` + serving size onto the new item.

### v7.13.1 — HOTFIX: pin CDN versions (Babel 8 broke everything)
- The head loaded `@babel/standalone` (and React) **unpinned**, so unpkg auto-served the just-released **Babel 8.0.0**, whose in-browser transform throws "Cannot use import statement outside a module" → React never mounts → **blank dark page on all devices at once**. No code change caused it.
- Pinned to **react@18.3.1, react-dom@18.3.1, @babel/standalone@7.26.4**. **Never unpin** — an upstream release otherwise blanks the app with no warning.

### v7.13.0 — Coach can drive groceries + deals
- Two new coach drop-box file types in `ingestCoachFiles`: **`coach-grocery.json`** (adds shopping-list items tagged `source:"coach"`, links to ingredient by exact name, dedupes unchecked coach items) and **`coach-deals.json`** (replaces the Deals tab "Active Deals" list with `{store,item,price,note,expires}` entries + `updatedAt`).
- **Deals tab is now data-driven** (`DealsTab` renders `data.deals`); the static placeholder only shows when no deals are loaded.
- Added the **Orchestrator brief** (`HEALTH-CONCIERGE-ORCHESTRATOR-BRIEF.md` in the Health Concierge folder) and copy-paste **templates** (`coach-templates/`). Corrected the documented coach folder (Health Concierge folder, not `macro-log`).

### v7.12.0 — Add to Diary from each recipe
- Expanded recipe cards get an **ADD TO DIARY** panel: date picker, meal selector (Bre/Lun/Din/Sna), servings input, and a live "will log" macro preview.
- `addRecipeToDiary` logs `perServing × servings` to `data.logs[date][meal]` (displayQty/displayUnit = "N servings"), saves immediately, shows a green confirmation toast. Only shown for recipes that have `perServing`.

### v7.11.1 — Pantry scan captures macros
- The pantry-scan prompt only asked for name/category/quantity, so scanned items had **no per100g** (most of the pantry ended up macro-less). The prompt (single + bulk) now requires `per100g {cal,protein,carbs,fat,fibre}` plus optional `servingG`/`servingUnit` — read the Nutrition Facts panel if visible, else typical values. `max_tokens` 2000→4000.
- `handleScanResult` stores `per100g` (+ serving info) on new ingredients and backfills macros onto an existing matched ingredient that lacks them. Scan review shows the captured per-100g line.
- One-time data backfill: standard per-100g macros written to all 53 existing pantry items that were missing them (meats, dairy, produce, full condiment/sauce set), with natural serving units where obvious. Written to the Drive data file with a backup.

### v7.11.0 — Log by natural unit + token auto-refresh
- **Drive token auto-refresh:** the OAuth access token expires ~1h into a session; previously every save then failed silently (red ERROR, data loss). `driveFetch` now silently re-requests a token on 401 and retries once (`refreshToken` via the GIS callback). Fixes the recurring "didn't save" episodes.
- **PortionAdjust reworked** — **BY ‹UNIT› / BY WEIGHT** toggle:
  - Count mode logs 1/2/3 of a named unit. The unit + grams-per-unit are derived from `servingUnit`/`refPortion` (e.g. "Free-run eggs" 50 g → "large egg"), **editable inline** ("1 stick = 12 g") and **persisted to the food** (`servingG`/`servingUnit`/`refPortion`) so it's the default next time.
  - Defaults to count only when there's a real named unit; weight-natural foods (Skyr/honey) default to weight. Both always toggleable.
  - `useFood` gains an `opts` arg `{displayQty, displayUnit, servingDef, preferredUnit}`.
- **Clearable inputs:** portion fields are string state (`type=text inputMode=decimal`), clearable/retypable; clamp on blur, not per keystroke.
- **EditEntryModal:** count-unit entries (e.g. "large eggs") now edit in grams instead of mis-treating the count as grams.

### v7.10.2 — Scan/recipe matching fix (data corruption)
- Pantry-scan/recipe ingredient matching was fuzzy on first-word substring across all registry names → a scanned "Organic Medjool Dates" hijacked "Organic chicken drumsticks" quantity. Now **exact (case-insensitive) name match only** in the pantry scan, coach ingest, and AI recipe parser.

### v7.10.1 — Immediate pantry saves + toast
- Pantry scan/manual adds save immediately (`saveData(newData, immediate=true)`) with a green confirmation toast.

### v7.10.0 — API key syncs across devices
- The Anthropic API key now syncs through the Drive data file instead of being per-device localStorage only. Enter it once on any device → others adopt it on next load.
- `saveApiKey()` writes the key into `data.apiKey` (→ Drive); `loadData()` adopts `data.apiKey` from Drive, or bootstraps by pushing this device's localStorage key up if Drive has none yet.
- **Security tradeoff (intentional):** the key now lives in `dashboard-data.json` on Google Drive in plaintext — same trust boundary as the rest of the synced data. Scan/AI requests still send the key only to the Anthropic endpoint. (This relaxes the earlier "key never leaves the device" rule by explicit user choice.)
- A version string (`VERSION`) shows next to CONCIERGE in the header for fresh-build verification.

### v7.9.1–v7.9.2 — Clearer AI error messages
- Meal scan maps API failures to actionable text: 401 → re-paste key in Settings; 400+credit → low balance; 429 → rate limited; 404 → model unavailable; and "Failed to fetch" → network/extension/VPN block (not an auth error), with troubleshooting hints.

### v7.9.0 — Add scanned/library foods to the pantry
- **From a meal scan** (Diary → + ADD FOOD → 📷 SCAN MEAL → review): select items and tap **📦 ADD N TO PANTRY**. Shows "Added N to pantry ✓" / "Already in pantry".
- **From the food search list**: each previously-logged result has a 📦 button (turns ✓ once added) beside the 🗑 delete.
- `addFoodToPantry(foods)` creates/links an ingredient (with the food's `per100g` macros + serving size) and a count-tracked pantry entry (qty 1), skipping items already present. Threaded App → FoodPicker → MealScan.
- Note: editing a pantry item's macros already exists (item edit modal → MACROS PER 100g → SAVE CHANGES) and was left unchanged.

### v7.8.0 — Pantry "Add to Diary" with portion adjuster
- Tap a pantry item → **ADD TO DIARY**: pick a date + meal, then **SET PORTION →** opens the same portion adjuster used for normal foods (count steppers for egg/portion items, grams for the rest, with a live WILL-LOG macro preview).
- Confirming logs the food to the chosen day/meal **and** decrements pantry stock by the amount used (count-tracked items; stock decrement = logged grams ÷ grams-per-unit).
- Requires the item to have per-100g macros set (the modal prompts if missing).

### v7.7.2 — Food search reorder + delete
- Search result priority: **pantry items (🫙) → previously logged foods → pantry stubs → internet/AI fallback** (fallback only fires when nothing local matches).
- Each previously-logged result has a 🗑 button (with confirm) to remove it from `data.foods`, so duplicate entries stop appearing in future searches. Pantry rows stay managed in the Pantry tab.

### v7.7.1 — Version number in header
- `VERSION` constant shown next to CONCIERGE in the header, so a fresh build is instantly verifiable (cache vs code).

### v7.7.0 — Add to Diary from pantry (initial)
- First version of pantry → diary logging (inline quantity; superseded by the v7.8.0 portion adjuster).

### v7.6.1 — CSV import: no API key needed
- The in-app import hit a 401 on the AI ingredient lookup. Replaced the live Claude call with a built-in per-100g nutrition table (`PER_GRAM_MACRO_TABLE`, keyword-matched) covering every ingredient in the 9 "1g=1serv" bulk recipes (venison, beef, chicken, shrimp, tuna, avocado, sauces, dairy, produce, oils, flour, etc.).
- Import now runs fully offline/local — no internet, no API key — and the app saves recipes via its normal idempotent Drive write. Updated the import card copy accordingly.

### v7.6.0 — MFP Recipe CSV Import (rebuilt)
- **IMPORT MFP RECIPE CSV** rebuilt for the full ~90-recipe export. No Open Food Facts lookups for normal recipes — MFP already stores accurate per-serving macros on every row, so import is near-instant.
- **Serving labels parsed from recipe names** — `(1 Cup Servings)`, `(8 Oz Servings)`, `(2tbsp Servings)`, `(per gram)`, `(1/12 of Pie)`, etc. are stripped from the display name and stored as `recipe.servingLabel`. Name encoding artifacts (`�`, nbsp, curly quotes) are cleaned.
- **"1g=1serv" bulk recipes** (venison stew, taco meat, curries, etc.): MFP's per-serving macros round to ~0, so they are recomputed. Each non-trivial ingredient's per-100g macros are looked up via **one batched Claude call** (OFF is unreliable for whole foods like venison/shrimp), the batch total is summed by converting each ingredient quantity to grams, then divided by total grams. Serving is preserved as provided — **1 g = 1 serving** (`servings` = total grams) — with per-gram macros kept to 2–3 decimals so they are never 0. Requires an API key.
- **Ingredient quantity → grams** converter (`toGrams`) handles g/kg/ml/L/cup/tbsp/tsp/oz/lb plus count units (egg, clove, avocado, onion, etc.).
- Recipes that already exist (by cleaned name) are skipped. Removed the now-unused `fetchOFFSingle` helper.

### v7.5.5 — Auto internet search; AI fallback
- When local + pantry search is empty (3+ chars), Open Food Facts fires automatically (600 ms debounce). If it returns nothing, a **🤖 ASK AI** button appears for an exact lookup.

### v7.5.4 — AI food lookup
- 🤖 ASK AI button in the food picker — single Claude call returns per-100g macros for any food (fixes fresh-produce gaps in Open Food Facts).

### v7.5.3 — Internet food search fallback
- 🌐 internet search (Open Food Facts) when local results are empty.

### v7.5.2 — Count-mode portion adjuster
- Count-based pantry items (eggs, bacon strips, steaks, fillets, sausages, racks, potatoes) get a count stepper ("HOW MANY EGGS?", −1/+1, 1–4 presets); weight items keep grams. `servingUnit` added to seeds + backfilled.

### v7.5.1 — Heart & Soil macros
- Name-based backfill for Heart & Soil Whey Chocolate Sea Salt (per 100g: 372 cal / 58.1P / 30.2C / 2.3F / 2.3 fibre, 43 g serving).

### v7.5.0 — Pantry Macros Backfill
- All 24 seed pantry ingredients now carry `per100g` macros and `servingG` (standard serving size) directly in `SEED_INGREDIENTS`.
- `backfillIngredientMacros` migration runs on every load: for each stored ingredient matching a seed ID that lacks macros, copies `per100g` + `servingG` from seed data. Idempotent. Triggers a Drive save when changes are made.
- Serving sizes: strip loin 170g, chicken thigh/breast 150g, venison 170g, pickerel 150g, shrimp 85g, BBQ sausage 85g, turkey 150g, round roast 170g, beef ribs 280g, bison 113g, eggs 50g, bacon 28g, greek yogurt 170g, cottage cheese 113g, cheeses 30g, beef stock 240g, sweet potato 150g, EVOO 14g, pasta 85g, olives 30g, honey 21g.

### v7.4.9 — Serving Size Field for Pantry Items
- Pantry item edit modal: new **Serving size (g)** field below the macro grid. Saved as `ing.servingG`.
- FoodPicker: pantry foods with `servingG` open the portion adjuster pre-set to that serving instead of defaulting to 100g.

### v7.4.8 — Macros on Pantry Items
- Pantry item edit modal: new **MACROS PER 100g** section (Cal / Pro / Crb / Fat / Fib) — optional, persisted to `ing.per100g`.
- FoodPicker: pantry ingredients with macros show as full loggable results with a 🫙 PANTRY badge; those without show as stubs with a "Add macros to log" prompt.
- Logged pantry-ingredient foods are added to `data.foods` via the normal `useFood` pipeline.

### v7.4.7 — Pantry Items in Food Search
- Food picker now searches `data.ingredients` (pantry registry) alongside `data.foods`.
- Typing 2+ characters surfaces pantry items that have no food library entry as stub rows.
- Tapping a stub opens Manual Entry pre-filled with the ingredient name.
- `ManualEntry` gains `initialName` prop.

### v7.4.6 — Sticky Headers
- **App header** (`CONCIERGE / date / HIGH·LOW`) is now `position:sticky` — stays pinned across all tabs when scrolling.
- **Today tab** macro/fibre card + date nav pinned below the app header; meal log scrolls underneath.
- **Pantry tab** SCAN/BULK/ADD buttons, FLAGGED FIRST toggle, and INVENTORY label pinned; inventory items scroll underneath.

### v7.4.5 — Sticky Macro Card (Today Tab)
- Date nav + macro/fibre summary + MEALS section label are now a sticky block pinned to the top of the viewport on the Today tab. Meal entries scroll beneath them.

### v7.4.4 — Section Dividers + Fibre Auto-Fetch
- Section dividers replaced with labeled flex rows (`── MEALS ──` / `── INVENTORY ──`) — visible regardless of device rendering quirks.
- On session start, a background fetch populates fibre data from Open Food Facts for the top 10 most-used foods that are missing it. Combined with the retroactive fibre lookup in `sumLogged`, historical log entries now show fibre without re-logging.

### v7.4.3 — Date Fix + Fibre Retroactive Lookup
- **Date bug**: `isoToday()` was using `toISOString()` (UTC), causing the app to show tomorrow's empty log after ~7–8 PM. Fixed to use local year/month/day.
- **Fibre retroactive lookup**: `sumLogged` now accepts the food library as a third argument. For log entries where `fibre` is 0 but a `foodId` exists, fibre is computed on the fly from the current food library — fixing all historical entries without touching stored data.
- **Fibre in MealScan**: AI prompt updated to include `fibre` in the JSON spec; OFF re-fetch (`🔍`) now also returns fibre.

### v7.4.2 — Pantry Item Edit Modal + Fibre in Scan Review
- Tap any pantry item name to open a bottom-sheet edit modal (name, location, tracking mode, unit, par level). SAVE CHANGES updates both the ingredient registry and the pantry entry.
- MealScan review grid now shows a FIB/100g field (grid restructured to 3 columns × 2 rows).

### v7.4.1 — Pantry Quantity Editing Fixes
- **iOS decimal input** — Qty/par fields changed from `type="number"` to `type="text" inputMode="decimal"`; avoids WebKit controlled-input bug.
- **Larger stepper buttons** — −/+ buttons enlarged 28→34 px for easier mobile tap.
- **Tracking-type toggle** — Every pantry item now shows QTY / STATUS chips in its sub-row. Tap to switch any item between count mode (stepper) and status mode (HAVE/LOW/OUT) at any time.
- **Inline qty edit** — Tapping the quantity number opens a direct-edit field; shows a visible border so it reads as a button. "Done" key (iOS) closes it.
- **Null qty** displayed as 0 instead of blank for count items.
- **Add-form unit reset** — Unit field resets to "portions" after submitting the manual add form.

### M5 · v7.4.0 — Coach Ingest
- **Drive scope** upgraded `drive.file` → `drive` (one-time re-consent on next sign-in).
- **Drain-and-delete** pattern: on every load, searches Drive folder for `coach-*.json` files, ingests, deletes each.
- **Supported file types** (created by Claude.ai via Google Workspace MCP):

| File | Content |
|------|---------|
| `coach-additions.json` | `{ type:"additions", foods:[{name, brand, per100g:{cal,protein,carbs,fat,fibre}}] }` |
| `coach-recipes.json` | `{ type:"recipes", recipes:[{name, servings, ingredients:[{itemName, quantity, unit}], instructions}] }` |
| `coach-mealplan.json` | `{ type:"mealplan", entries:[{date, slot, recipeName, servings}] }` |
| `coach-grocery.json` _(v7.13)_ | `{ type:"grocery", items:[{name, quantity?, unit?}] }` → shopping list, source `coach` |
| `coach-deals.json` _(v7.13)_ | `{ type:"deals", updatedAt?, deals:[{store?, item, price?, note?, expires?}] }` → Deals tab |

- Files go in the **`04 - Personal / Health Concierge`** folder (with `dashboard-data.json`), not `macro-log`. Errors during ingest leave the file in place for retry on next load. Full contract: `HEALTH-CONCIERGE-ORCHESTRATOR-BRIEF.md`; templates: `health-dashboard/coach-templates/`.

---

## What was in v6.2.x

- **Internet macro search** — Open Food Facts search bar at the top of Manual Entry.
- **Fibre field** on Manual Entry — auto-populated from search results.
- **Meal scan: log all items** — batch-log 2+ items. Per-row 🔍 re-fetch button.
- **Fibre tracking** — `scaleMacros` carries fibre through. Divider on Today tab.
- **Fibre backfilled** into all 75 seeded foods.

## What was in v6.1.x

- **Edit + delete log entries** — tap entry → edit modal. 5-second undo toast.
- **Multi-unit input** — g / oz / lb. Unit preference per food.
- **Dual AI scan buttons** — 📷 CAMERA + 🖼️ UPLOAD.
- **Date picker fix**.

## What was in v6.0.0

- **Date navigation** on Daily Tracker — ◀/▶ + calendar picker. Future dates blocked.
- **Fibre bar** — 30 g/day target.
- **Notes field** on log entries.
- **P0 pantry + grocery fix** — v2→v3 migration.
- **CLAUDE_MODEL const**.

## What was in v5.0

- Food library (~75 seeded foods), search-first picker, portion adjustment, AI meal scan, AI pantry scan, MFP import, manual entry, Drive sync.

---

## Schema versions

| Version | When | Notes |
|---------|------|-------|
| v1 | original | bare logs/grocery/pantry |
| v2 | v5 | adds `foods` array |
| v3 | v6 | renames pantry/grocery fields; `schema_version: 3` |
| v4 | v7 M1 | adds `ingredients[]` registry; pantry entries get `itemId`, `trackingType`, `quantity`/`state`, `parLevel`, `expiry` |
| v4b | v7 M2 | renames `grocery` → `groceryList` with `source` field |

Migrations are idempotent and run automatically on load.

---

## Coach file format (for Claude.ai / the Health Concierge Orchestrator)

The coach drives the app by writing `coach-*.json` files into the Google Drive folder
**`04 - Personal / Health Concierge`** — the folder that contains `dashboard-data.json` (NOT the
`macro-log` subfolder). On every load the app **drains and deletes** them: reads each, merges into
`dashboard-data.json`, deletes the file. The coach **reads** `dashboard-data.json` to see pantry/logs/recipes/etc.

Five file types (each needs the correct top-level `"type"`); ingest order per load is additions → recipes → mealplan:

| File | `type` | Effect |
|------|--------|--------|
| `coach-additions.json` | `additions` | Add foods to library. `{ foods:[{name, brand?, per100g:{cal,protein,carbs,fat,fibre}}] }`. Skips existing names. |
| `coach-recipes.json` | `recipes` | Add recipes. `{ recipes:[{name, servings, ingredients:[{itemName, quantity, unit}], instructions}] }`. Ingredients matched to registry by exact name. Skips existing names. |
| `coach-mealplan.json` | `mealplan` | Schedule meals. `{ entries:[{date, slot, recipeName, servings}] }`. Resolves `recipeName`→recipe; skips unresolvable / exact dupes. |
| `coach-grocery.json` | `grocery` | Add shopping-list items (tagged COACH). `{ items:[{name, quantity?, unit?}] }`. Skips a coach item already on the list & unchecked. |
| `coach-deals.json` | `deals` | **Replace** the Deals tab list. `{ updatedAt?, deals:[{store?, item, price?, note?, expires?}] }`. |

Full contract: **`HEALTH-CONCIERGE-ORCHESTRATOR-BRIEF.md`** (in the Health Concierge folder).
Copy-paste templates: **`health-dashboard/coach-templates/`**.

> The pantry is read-only for the coach (managed in-app). Groceries are also built in-app from the
> meal plan minus pantry stock; `coach-grocery.json` is for extras the demand calc won't catch.

---

## Deployment

```bash
git add index.html README.md
git commit -m "vX.Y.Z: <summary>"
git push origin main
# GitHub Pages rebuilds in ~30 sec
```

On phone: hard-refresh the PWA (Ctrl+Shift+R desktop; clear site data on mobile if needed).

## Cost notes

API calls use the Anthropic key stored in `ant_api_key` (localStorage) and synced via `data.apiKey` in the Drive data file (v7.10.0). Meal scan ~1¢, pantry scan ~1¢, recipe parse ~0.5¢, MFP import 5–15¢ one-time. Drive sync, food library, Open Food Facts, and coach ingest are free.
