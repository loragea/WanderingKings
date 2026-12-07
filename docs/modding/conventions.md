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
| `roman` | `wk_latin.txt` | traditions (with Roads to Power the Roman ceremonies, in place of Roman legacy, noble adoption and Roman law), name list, name order |
| `greek` | `wk_greek.txt` | traditions (formation fighting, legalism, philosophers, religious patronage and, with Roads to Power, the Roman ceremonies, in place of the tagmata, palace politics and cultivated sophistication), name list, name order |
| `pictish` | `wk_brythonic.txt` | traditions (coastal raiding, or seafaring without The Northern Lords, in place of poetry) |
| `irish` | `wk_goidelic.txt` | traditions (coastal raiding, or seafaring without The Northern Lords, in place of monastic communities and maritime mercantilism) |
| `basque` | `wk_iberian.txt` | traditions (mountain homes in place of the Visigothic codes) |
| `assyrian` | `wk_syriac.txt` | traditions (language scholars in place of loyal soldiers and philosophers), name list, ethnicities (no Turks); named Syrian |
| `swabian` | `wk_west_germanic.txt` | ethos (bellicose for communal), language (Central Germanic for High German), traditions (swords for hire, hill dwellers and forest fighters in place of mountain homes, parochialism and hard work), name list, clothing; named Alamannic |
| `old_saxon` | `wk_west_germanic.txt` | coastal raiding added with The Northern Lords, name list; named Saxon |
| `frisian` | `wk_west_germanic.txt` | heritage (North Sea Germanic for Central Germanic) |
| `langobard` | `wk_west_germanic.txt` | buildings, clothing, coat of arms, ethnicities |
| `swedish`, `geatish`, `norwegian` | `wk_north_germanic.txt` | creation date and parents; rune stones dropped; `swedish` seafaring and hereditary hierarchy in place of zealotry and the assembly; `norwegian` fishermen in place of storytellers and maritime mercantilism; name list; `swedish` named Suionic |

Each file's comment gives the reason for each change. Vanilla splits the Norse into these cultures between 950 and 990 by copying the unused `norse` culture's traditions onto them; `common/on_action/wk_culture_setup.txt` sets at the start the global variable that marks the split done, so it never runs.

**Languages.** A language the mod adds is in `common/culture/pillars/wk_languages.txt`: `wk_language_gothic`, the East Germanic tongue of the Goths and their kin, whom vanilla gives the Central Germanic language.

**Localization.** The names of the mod's cultures and languages are in `localization/english/wk_cultures_l_english.yml`: the key is the adjective, `_collective_noun` the people and `_prefix` the first part of a hybrid's name. A vanilla culture or heritage whose name is wrong for 373 is renamed in `localization/english/replace/wk_cultures_l_english.yml`, without being redefined where nothing else changes: `remenkimi` is Coptic, `hebrew` Jewish and `bavlim` Babylonian Jewish. `heritage_byzantine` is named Greek, the speech of its cultures, since the eastern empire of 373 is Roman and holds Syrians and Copts as well. The West Germanic peoples of 373 fall in two vanilla heritages: `heritage_central_germanic`, named Continental Germanic, holds the Rhine and Elbe peoples (Alamanni, Franks, Quadi, Langobards); `heritage_west_germanic`, named North Sea Germanic, holds the Saxons, Angles and Frisians, so that vanilla's content on that heritage (the witan, the longbow, the burhs, the Danelaw) and any English culture that diverges from them keep it.

**Name lists.** Given names are their own localization keys, shared with vanilla where vanilla has the name; the names vanilla lacks are in `localization/english/wk_culture_names_l_english.yml`, which a character history with the same name uses as well. Dynasty and house names of the lists are keyed `wk_dynn_<name>` in the same file. A list says in its comment where its names come from. A people with few attested names takes in, at lower weight, the names of the stock it shared, in the same list.

**Roman names.** A late Roman was known by his nomen and cognomen, as Petronius Probus. The Latin and Greek cultures show the dynasty first (`name_order_convention = dynasty_always_first`), with nomina as dynasty names and cognomina as given names; no nomen in their lists is also a given name, so no man is called Symmachus Symmachus. A cadet house takes a second nomen, which the engine shows in place of the first, as Ceionius Rufius Albinus is also cited Rufius Albinus. Left to itself, the engine often names a landed founder's house from his title (Alfenius-Viterbo), so `common/scripted_effects/wk_cadet_houses.txt` overrides vanilla's `create_cadet_house_with_name_effect`, which the cadet-house decision and the conversion interaction use, to pick the second nomen from the culture's cadet pool for `roman` and `greek`; the pool there and the name list's `cadet_dynasty_names` are changed together. A cadet house made by other vanilla script, such as the merchant republics', can still take the engine's name.

The engine gives a dynasty or house one name for both sexes, and neither the name lists nor the cultures can give a feminine form, so a woman shows the masculine nomen: a Proba of the Anicii shows as Anicius Proba. Changing this would mean overriding the engine's name-format localization for every culture, which the mod does not do.
