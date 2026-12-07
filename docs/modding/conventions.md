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

### Vanilla keys the mod overrides

| Key | In | Value | Reason |
| --- | --- | --- | --- |
| `NCulture.FIRST_ERA_START_YEAR` | `common/defines/wk_defines.txt` | 1 (vanilla 476) | A bookmark dated before this year hangs the game at "Initializing Game". The mod's first era starts with the calendar, as the tribal era does. |

## Localization

- English is written first and is the source for other languages.
- Files are `localization/<language>/wk_<subject>_l_<language>.yml`, one file per subject, for example `localization/english/wk_bookmarks_l_english.yml`.
- Each file starts with a byte-order mark and the language line (`l_english:`), and each key is indented by one space.
- A vanilla key the mod rewords goes in `localization/<language>/replace/`, in a `wk_` file, so that it wins over vanilla's.

## Assets

Vanilla images, icons and sounds are reused wherever they fit the period. A reused file is copied under the mod's own name when the game looks a file up by key, and the script that uses it says where it came from.

## Faiths

The faiths and rites of 1 January 373 are defined in `common/religion`, one file per kind and religion, such as `faith_types/wk_christian_faiths.txt` and `rite_types/wk_christian_rites.txt`. Their state at the start, the main rite, the rites each faith holds and its tenets, is in `history/faiths/wk_<religion>.txt`, dated 373.1.1. The keys that province and character history use are in [faith-keys.md](faith-keys.md).

A faith or rite the mod adds gets a `wk_` key. Where a vanilla faith stands for a body of 373 and vanilla content hangs on its key, the mod keeps the key and redefines the faith whole in its own file, saying what changed: the game takes the later definition of a faith. A rite type with a parent faith exists at every start unless it sets `create = no`, so vanilla's rites of a kept faith stay in it and are closed to conversion in the faith's history. Vanilla faiths that do not exist at the start stay defined and unused: a faith that no county or character follows counts as not yet founded, and nobody can convert to it (`history/faiths/_faith_history.info`).

| Vanilla key | In | Changed |
| --- | --- | --- |
| `christian_faith` | `faith_types/wk_christian_faiths.txt` | the catholic church of 373: main rite, icon, holy sites, no holy order names; renamed in `localization/english/replace/wk_christian_faiths_l_english.yml`; its medieval rites closed to conversion in `history/faiths/wk_christianity.txt` |

## Validation

The mod is checked with ck3-tiger. Where tiger lags behind the game and reports valid script, such as a token added in 1.21 that vanilla uses, the report is suppressed with a `# tiger-ignore(...)` comment as narrow as works (a key or text filter, a line or block before a whole file) that says why. A comment that follows the parentheses must not contain a comma.
