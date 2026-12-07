# Scripting conventions

This doc says how the mod's script is named, laid out and localized, and how it overrides the base game. It applies to every file the game loads from this repository.

## The `wk_` prefix

Every key the mod adds starts with `wk_`: bookmarks and bookmark groups, events and their namespaces, scripted effects and triggers, script values, modifiers, flags and variables, on_actions, localization keys, and new titles, cultures, faiths, dynasties and characters. A vanilla key the mod changes keeps its vanilla name.

The prefix keeps the mod's keys apart from vanilla's and from other mods', so that a vanilla update cannot collide with them.

## File names

- A new file is named `wk_<subject>.txt` (or `.yml`, `.gui`, `.dds`), in the folder where the game reads its kind, for example `common/bookmarks/bookmarks/wk_bookmarks.txt`.
- A file that carries a vanilla file's name replaces that file whole. The mod does this only on purpose, and every such file is listed below with its reason.
- Files are UTF-8 with a byte-order mark, as vanilla's are, and indented with tabs.

## Overriding vanilla

Change as little of vanilla as works, so that game updates and DLC keep working. In order of preference:

1. **Add, do not replace.** Most databases take new keys from any file. Title history from several files is added together, so a mod file can add a dated entry to a vanilla title without replacing vanilla's history file (`history/titles/wk_dead_holders_373.txt` does this).
2. **Hook in.** To add to a vanilla on_action, give it an `on_actions = { wk_... }` entry in a `wk_` file and put the effects in the mod's own on_action, as `common/on_action/_on_actions.info` describes.
3. **Override one key.** Where a database lets a later definition of a key replace the earlier one, redefine only that key in a `wk_` file.
4. **Override the file.** Only where none of the above can work. Copy into the mod only what it keeps, and say in the file why each kept part stays.

The mod does not use `replace_path` in `descriptor.mod`: it hides whole vanilla folders, including files a later update adds, which is wider than the mod needs so far.

### Vanilla files the mod overrides whole

| File | Content | Reason |
| --- | --- | --- |
| `common/on_action/game_start.txt` | empty | Vanilla's game-start setup is written for its own dates, characters and titles. An on_action holds only one effect block, so it cannot be trimmed from another file. The mod's setup is in `common/on_action/wk_game_start.txt`, which keeps every part of vanilla's that is not tied to vanilla's dates, characters or titles, with the reason for each. Buildings vanilla places built are placed as slots where they postdate 373. Where a dropped part must be replaced by the mod's own setup for 373, such as the Silk Road innovation lists, the file says so where vanilla had it. |
| `common/bookmarks/bookmarks/00_bookmarks.txt` | empty | Hides the 867, 1066 and 1178 bookmarks, which would start vanilla dates on the mod's setup. |
| `common/bookmarks/groups/00_bookmark_groups.txt` | empty | Hides the empty 867, 1066 and 1178 year groups. |
| `common/bookmarks/challenge_characters/00_challenge_characters.txt` | empty | Hides the challenge characters, which start at vanilla dates. |
| `common/culture/eras/00_culture_eras.txt` | the five eras | The mod inserts its antique era, `wk_culture_era_late_antiquity`, between vanilla's tribal and early medieval keys, and moves the early medieval era's year and modifiers. The engine orders eras as they are defined, not by year, so a new era in a file of its own would come after vanilla's four; the file is replaced whole to put the antique era second. |

### Vanilla keys the mod overrides

| Key | In | Value | Reason |
| --- | --- | --- | --- |
| `NCulture.FIRST_ERA_START_YEAR` | `common/defines/wk_defines.txt` | 1 (vanilla 476) | A bookmark dated before this year hangs the game at "Initializing Game". The mod's first era starts with the calendar, as the tribal era does. |
| `building_holding_early_medieval_trigger` | `common/scripted_triggers/wk_building_requirement_triggers.txt` | asks for Late Antiquity | The second tier of the holding districts opens with the mod's antique era, in which the empires of 373 start. |
| `legitimacy_era_value` and the five legitimacy gains vanilla halves before the early medieval era | `common/script_values/wk_legitimacy_values.txt` | Late Antiquity counts as vanilla's early medieval era | The empires of 373 need and gain legitimacy as a vanilla early medieval realm does; only the Iron Age is halved. |
| `armored_horsemen`, `mangonel`, `cloud_ladder` | `common/men_at_arms_types/wk_maa_types.txt` | shown from Late Antiquity | Display only: vanilla shows them before they can be recruited from the early medieval era. |
| `convert_to_feudalism_liege_converted_decision` | `common/decisions/wk_major_decisions.txt` | a liege in Late Antiquity is ahead of an Iron Age vassal | The bonus holdings for a tribal vassal behind his liege's era count the antique era. |

A key redefined in a later file replaces vanilla's for scripted triggers, script values, men-at-arms types and decisions, so these copy only the entry they change, whole, and mark the change.

## Localization

- English is written first and is the source for other languages.
- Files are `localization/<language>/wk_<subject>_l_<language>.yml`, one file per subject, for example `localization/english/wk_bookmarks_l_english.yml`.
- Each file starts with a byte-order mark and the language line (`l_english:`), and each key is indented by one space.
- A vanilla key the mod rewords goes in `localization/<language>/replace/`, in a `wk_` file, so that it wins over vanilla's.

## Assets

Vanilla images, icons and sounds are reused wherever they fit the period. A reused file is copied under the mod's own name when the game looks a file up by key, and the script that uses it says where it came from.

## Validation

The mod is checked with ck3-tiger. Where tiger lags behind the game and reports valid script, such as a token added in 1.21 that vanilla uses, the report is suppressed with a `# tiger-ignore(...)` comment as narrow as works (a key or text filter, a line or block before a whole file) that says why. A comment that follows the parentheses must not contain a comma.
