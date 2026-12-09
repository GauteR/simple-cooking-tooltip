# Glossary — Simple Cooking Tooltip

Terms specific to this addon. Scope: **World of Warcraft: Forever** (`Interface: 16001`). Generic WoW/Forever terms live in the parent collection glossary.

See also: [`DATA.md`](DATA.md), [`RELEASE.md`](RELEASE.md), [`../README.md`](../README.md).

---

## Domain concepts

| Term | Meaning |
| --- | --- |
| **Ingredient** | A Cooking reagent tracked in `Data/Ingredients.lua`, keyed by item id. Untracked items get no extra lines. |
| **Tracked** | An item id with an entry in the data table (`Ingredients:IsTracked`). |
| **Skill line** | Tooltip line `Cooking skill needed for recipes: N` (`SKILL_LINE_FMT`). |
| **Skill (`skill`)** | Lowest Cooking skill at which any recipe using the item is learned (`learnedat`; 0 stored as 1). The earliest point of use, not all recipe levels. |
| **Source** | A `{ name, area }` pair: where an ingredient was observed to come from. Up to three per entry, ordered by observed count. |
| **Source name** | Mob or object name, or the literal `Fishing`. |
| **Area** | Zone where the source was seen most. May be `nil` when the zone was unnamed in the data. |
| **Found line** | Tooltip line `Found: <name> (<area>)`, or `Found: <name>` without an area. |
| **Vendor flag (`vendor`)** | `true` when vendors sell the item. Such entries list no sources; the tooltip shows `Sold by vendors` when no sources are listed. |
| **Skill-only item** | Entry with no sources and no vendor flag (e.g. Exquisite Spices, Chimaerok Tenderloin); only the skill line is shown. |

---

## Modules and files

Paths are relative to `simple-cooking-tooltip/` (the addon folder). TOC load order: Config, Locale, Data, Ingredients, Core, Tooltip, UI/Options.

| Term | Meaning |
| --- | --- |
| **`SimpleCookingTooltip`** | Global addon table. All modules hang off it. |
| **`Config.lua`** | Feature flags and shared settings in `SimpleCookingTooltip.Config`. Constants live in Lua, not SavedVariables. |
| **`Locale/enUS.lua`** | UI strings in `SimpleCookingTooltip.L`, plus the `SimpleCookingTooltip:T(key, ...)` resolver. Falls back to the key when missing. |
| **`Data/Ingredients.lua`** | Generated table `SimpleCookingTooltip.Data.INGREDIENTS`, `[itemId] = { skill, sources, vendor }`. |
| **`Ingredients.lua`** | Pure Lua lookup and line formatting (`ParseItemId`, `GetEntry`, `IsTracked`, `GetSources`, `BuildLines`). No client API. |
| **`Core.lua`** | Bootstrap: on `PLAYER_LOGIN` registers the slash command and initialises Tooltip and Options. Provides `IsEnabled` and `PrintStatus`. |
| **`Tooltip.lua`** | Hooks item tooltips and appends the lines built by `Ingredients:BuildLines`. |
| **`UI/Options.lua`** | About panel registered through the Settings canvas layout. Shows icon, title, version and help text; has no editable settings. |
| **`BuildLines`** | Returns the ordered list of tooltip line strings for an item id and config; empty for untracked items. |
| **`ParseItemId`** | Extracts the numeric id from an `item:<id>` link; `nil` otherwise. |
| **`T`** | Locale lookup with optional `string.format` arguments. |

---

## Config feature flags

| Term | Meaning |
| --- | --- |
| **`ENABLED`** | Master flag (default `true`). `false` disables slash command, tooltip lines and Options actions; login prints the disabled message. |
| **`SHOW_SOURCES`** | Show the `Found:` lines and the vendor line (default `true`). |
| **`SHOW_SKILL`** | Show the Cooking skill line (default `true`). |
| **`MAX_SOURCES`** | Number of sources listed, clamped to 1-3 (default `3`). |
| **`SLASH_COMMAND`** | Slash command string (default `"/sct"`). |
| **`VERSION`** | Fallback version shown in Options while the TOC still holds `@project-version@`. Also read by release scripts. |
| **`ADDON_NAME`** | Display name in Config. |

---

## Slash command and chat

| Term | Meaning |
| --- | --- |
| **`/sct`** | Prints status only (`Tooltips enabled.` or `Addon is disabled in Config.`). Registered as `SLASH_SIMPLECOOKINGTOOLTIP1` / `SlashCmdList["SIMPLECOOKINGTOOLTIP"]`. |
| **`CHAT_PREFIX`** | Coloured `Simple Cooking Tooltip` prefix for chat output. |

---

## Tooltip hooks

| Term | Meaning |
| --- | --- |
| **Post-call path** | When `TooltipDataProcessor.AddTooltipPostCall` and `Enum.TooltipDataType.Item` exist, one post-call for item tooltips is registered. |
| **Classic hook path** | Fallback: `HookScript("OnTooltipSetItem")` on each frame in `CLASSIC_TOOLTIP_NAMES`. |
| **`CLASSIC_TOOLTIP_NAMES`** | `GameTooltip`, `ItemRefTooltip`, `ShoppingTooltip1`, `ShoppingTooltip2`, `EmbeddedItemTooltip`. |
| **Append flag** | `_SimpleCookingTooltipAppended` on a tooltip, holding the item id already appended. Prevents duplicate lines when other tooltip addons refresh the same item. |
| **`ClearAppendState`** | Resets the append flag; hooked to `OnTooltipCleared` and `OnHide` so a new show can append again. |
| **Hooked flags** | `_SimpleCookingTooltipHooked` and `_SimpleCookingTooltipClearHooked` mark frames already hooked. |
| **`AppendForItem`** | Adds a blank line, then each line in gold (1, 0.82, 0.2) with wrapping. |

---

## Data generation

| Term | Meaning |
| --- | --- |
| **Generated data** | `Data/Ingredients.lua` was produced once (2026-11-24) from Wowhead Classic pages, not hand-written. |
| **Reagent list** | Distinct reagents of the Cooking spell list (93 recipes, 93 reagents per `DATA.md`). |
| **Observed count** | Relative community sample used to order sources; not a drop rate. |
| **10 % cut-off** | Sources below 10 % of the top source are dropped. |
| **Same-name merge** | Same-name mobs are summed; fishing is listed per zone. |
| **Unnamed zones** | Zone ids `15475` and `16236` were not named, so a mob seen only there has no area. |
| **Regeneration script** | None committed; the generator was throwaway. Correct data by hand and record findings in the parent `MEMORIES.md`. |

---

## Tests and release scripts

| Term | Meaning |
| --- | --- |
| **Pure Lua tests** | Plain `lua tests/<file>.lua` scripts; `dofile` the addon files and use no client. |
| **`assert_eq`** | Local test helper printing `PASS:` / `FAIL:` lines and counting failures. |
| **`test_ingredients.lua`** | Data and `BuildLines` / lookup tests. |
| **`test_tooltip.lua`** | Append and dedupe tests using a mock tooltip. |
| **`test_changelog_meta.lua`, `test_release_meta.lua`** | Tests for the helpers in `scripts/changelog_meta.lua` and `scripts/release_meta.lua`. |
| **`release_meta.lua`** | Pure helpers for release tag and zip naming, e.g. `parse_version` (reads `VERSION` from `Config.lua`) and `bump_patch`. |
| **`update_changelog.lua`** | Builds `CHANGELOG.md` sections from commit subjects on stdin (Keep a Changelog). |
