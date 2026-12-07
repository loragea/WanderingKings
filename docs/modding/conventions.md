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

## Validation

The mod is checked with ck3-tiger. Where tiger lags behind the game and reports valid script, such as a token added in 1.21 that vanilla uses, the report is suppressed with a `# tiger-ignore(...)` comment as narrow as works (a key or text filter, a line or block before a whole file) that says why. A comment that follows the parentheses must not contain a comma.

## Cultures

The cultures, heritages and languages of 1 January 373 are defined in `common/culture`, one file per heritage group: `cultures/wk_<heritage>.txt` and the name lists in `name_lists/wk_<heritage>.txt`. A people the mod adds gets a `wk_` culture key, such as `wk_isaurian`. Where a vanilla culture stands for a people of 373, the mod keeps its key, so that vanilla content keyed on it keeps working, and redefines it whole in the mod's file for its heritage: the game takes the later definition of a culture. Each such file says what it changed from vanilla and why. Vanilla cultures that do not exist at the start stay as vanilla defines them, unused.

| Vanilla culture | In | Changed |
| --- | --- | --- |
| `roman` | `wk_latin.txt` | traditions, name list, name order |
| `greek` | `wk_greek.txt` | traditions, name list, name order |
| `pictish` | `wk_brythonic.txt` | traditions |
| `irish` | `wk_goidelic.txt` | traditions |
| `basque` | `wk_iberian.txt` | traditions |
| `assyrian` | `wk_syriac.txt` | traditions, name list, ethnicities; named Syrian |
| `swabian` | `wk_west_germanic.txt` | language, traditions, name list, clothing; named Alamannic |
| `old_saxon` | `wk_west_germanic.txt` | heritage, traditions, name list; named Saxon |
| `langobard` | `wk_west_germanic.txt` | buildings, clothing, coat of arms, ethnicities |
| `swedish`, `geatish`, `norwegian` | `wk_north_germanic.txt` | creation date and parents, traditions, name list; `swedish` named Suionic |

**Languages.** A language the mod adds is in `common/culture/pillars/wk_languages.txt`: `wk_language_gothic`, the East Germanic tongue of the Goths and their kin, whom vanilla gives the Central Germanic language.

**Localization.** The names of the mod's cultures and languages are in `localization/english/wk_cultures_l_english.yml`: the key is the adjective, `_collective_noun` the people and `_prefix` the first part of a hybrid's name. A vanilla culture or heritage whose name is wrong for 373 is renamed in `localization/english/replace/wk_cultures_l_english.yml`, without being redefined where nothing else changes: `remenkimi` is Coptic, `hebrew` Jewish and `bavlim` Babylonian Jewish. Vanilla's `heritage_central_germanic` holds every West Germanic people of 373 and is named West Germanic; vanilla's `heritage_west_germanic`, left to the English cultures that form in Britain, is named Anglo-Saxon.

**Name lists.** Given names are their own localization keys, shared with vanilla where vanilla has the name; the names vanilla lacks are in `localization/english/wk_culture_names_l_english.yml`, which a character history with the same name uses as well. Dynasty and house names of the lists are keyed `wk_dynn_<name>` in the same file. A list says in its comment where its names come from. A people with few attested names takes in, at lower weight, the names of the stock it shared, in the same list.

**Roman names.** A late Roman was known by his nomen and cognomen, as Petronius Probus. The Latin and Greek cultures show the dynasty first (`name_order_convention = dynasty_always_first`), with nomina as dynasty names and cognomina as given names, and a cadet house takes a second nomen. The engine gives a dynasty one name for both sexes, so a woman shows the masculine nomen.
