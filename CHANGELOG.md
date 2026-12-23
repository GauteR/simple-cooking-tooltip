# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Tooltips show source lines worded by how you get it (`Dropped by:`, `Fished:`, `Gathered:`, `Looted from:`, `Sold by vendors`) and a `Keep for:` line naming the nearest Cooking recipe that still needs the ingredient and is still orange or yellow for you (none when every recipe using it has turned green).
- Faction filtering: recipes and source zones only the other faction can use are hidden.
- Recipe data for all 132 Forever Cooking recipes (`Data/Recipes.lua`) and ingredient sources (`Data/Sources.lua`), with generator `scripts/gen-recipes.py`.

### Changed
- Clam meats list the clams that hold them (`Contained in: Small Barnacled Clam`) before mob drops. Data from Wowhead's "contained in item" list via `scripts/crawl-wowhead-items.py`.
- Labels (`Dropped by:`, `Fished:`, `Keep for:`, `Sold by vendors`, ...) have their own colour (`LABEL_COLOR`, default gold) and the values are plain white.
- Zone names in the source lines are coloured by level against your character (red / yellow / green / gray); `COLOR_ZONES`, `ZONE_YELLOW_RANGE`, `ZONE_GRAY_BELOW` in `Config.lua`. `/sct` also prints your level.
- Config: `SHOW_KEEP_FOR` added; `SHOW_SKILL` removed.

### Removed
- The "Cooking skill needed for recipes" line (redundant with the recipe list) and `Data/Ingredients.lua` (split into `Recipes.lua` and `Sources.lua`).

### Fixed
- Cooking skill is read through the modern profession API (`GetProfessions`, `C_TradeSkillUI`) before the old skill list, so recipes you have outgrown are hidden. `/sct` prints the detected faction and skill.
- `scripts/publish-local.*` ran tests that do not exist in this repository.

## [1.1.0] - 2026-12-23

### Changed

- bump version to 1.1.0
- sync agent skills and rules
- rewrite README in plain language and align with code
- update CHANGELOG for v1.0.0
- add PR skill
- synced skills and rules
- add GLOSSARY.md

## [1.0.0] - 2026-11-26

### Changed

- Show faction-aware recipes per ingredient (max 5) (#1)
- Show mob types and areas; align texts with product description

## [0.1.0] - 2026-11-24

### Changed

- Add Simple Cooking Tooltip addon
