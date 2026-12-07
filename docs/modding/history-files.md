# History files

This doc says how the mod's province, title and character history combines with vanilla's, how a region's history files are named and keyed, what date an entry takes, and what a region checks before its history is merged. Every rule comes from a test: a mod with test entries was started at 1 January 373 in game version 1.21.1.1, and a script at game start logged what the game held. The test game ran with all expansions inactive; nothing here depends on an expansion, except what the mod's titles do under a government an expansion supplies.

## How history from several files combines

**Entries are added together, key by key.** Any number of files may hold an entry for the same province or title; the game combines them. An undated key in a mod file replaces the same key from vanilla and leaves vanilla's other keys and dated entries in force. *Test:* a `wk_` file gave province 1609 (Bamburgh) `culture = welsh` and `holding = city_holding`. The province started Welsh with a city, and kept vanilla's rite and the Hadrian's Wall district vanilla dates to 122.

**Dated entries apply in date order, and the latest at or before the start wins.** A mod entry dated before a vanilla entry is overridden by it, though the mod's file applies later. *Test:* a mod holder for `c_zamakhshar` at 340.1.1 lost to vanilla's holder at 350.1.1.

**At an equal date, the file the game applies later wins.** The game applies the files directly in a history folder in name order, vanilla's and the mod's together, and then the files in its subfolders, in path order. An undated value counts as one date before every dated one. *Tests:* at 373.1.1, `c_khotan`'s holder from a `wk_` file beat vanilla's in `k_khotan.txt`, and one from a `00_` file lost to it; undated, a `00_` file's culture for province 1654 lost to vanilla's `k_wales.txt`, and a `wk_` file beat a `00_` file for province 4456; a file in the subfolder `aa_sub/` beat a `wk_` file directly in `history/titles`; vanilla's `ce3/00_ecclesiastical_titles.txt` beat a `wk_` file directly in `history/titles` for `d_et_toledo` at 325.1.1, and lost to one in the subfolder `wk/`. That subfolders follow one another in path order is inferred from the last test alone.

**A file with a vanilla file's name replaces that file whole.** Every entry in vanilla's file is gone, for every province or title in it, along with what later game updates add there. *Tests:* a mod `history/provinces/k_bulgaria.txt` holding one province left the rest of vanilla's Bulgaria without culture or faith; a mod `history/titles/k_ireland.txt` holding one county left the other Irish counties without vanilla's holder. The mod never replaces a vanilla history file.

**A county's culture and faith are those of its capital barony's province, and the capital barony is the first one listed in the county in `common/landed_titles`.** *Test:* with `b_mangalia` moved before `b_constanta` in `c_constanta`, Mangalia became the capital, and the county started without culture or faith ("County c_constanta is missing culture"), since vanilla sets them on Constanta's province. Where the mod's title tree changes a county's first barony, the province of the new capital takes the county's culture and faith.

**A province's `faith` and `rite` replace each other.** *Test:* a mod `faith = hellenic_pagan` on province 1654 replaced vanilla's `rite = insular_celtic`. The mod sets both on every county capital, as `history/_provinces.info` advises, so that the game can fall back to the faith's main rite.

**`change_prosperity_level` sets the level; entries do not add up.** *Test:* entries of 3 at 372.1.1 and 5 at 373.1.1 gave level 5.

**`holder`, `liege` and `government` in a mod entry take effect like vanilla's.** *Test:* at 373.1.1 a mod entry gave `c_gurganj` a new holder with tribal government, and `c_kath` a new holder as vassal of `d_khotan`'s holder.

## Counties without a living holder

The game refuses `holder = 0` for a county and keeps the holder it had (`history/titles/wk_dead_holders_373.txt` records this). A county with no holder at the start, or with a holder who is dead, goes to the holder of its lowest de jure liege title that has one; where no de jure liege title is held, the game makes up a ruler for it. It logs the first case as "doesn't have a holder after history" and the second as "is not alive. Hole in history discovered", but says nothing of where the county went. *Tests:* `c_galloway` went to the holder of `d_galloway`, not to the holder of `k_scotland` above it; `c_constanta`, with no holder in vanilla before 681, went to Valens, who holds `e_byzantium` in vanilla's history; `c_ennis`, its kingdom's history removed, went to a made-up ruler.

So every county the mod has not given a holder adds to the domain of whoever holds a title above it in vanilla's tree, and an empire's holder can start with hundreds of counties. A region is finished only when each of its counties has a living holder from the mod's files.

## Characters

**Keys.** A character the mod adds is keyed `wk_` and the person's name in lower case, with words joined by underscores, as `wk_junius_soranus`; a number or a place is added where two would share a key. Vanilla keys characters by number or by its own prefixes, and no vanilla key starts with `wk_`, so the two cannot collide. *Test:* characters keyed `wk_exp_a` and so on held titles like vanilla's.

**The minimum to hold a title without an error** is a `name` with a localization key, a birth date before the date of the title entry, a `culture`, and a `faith` or `rite`. A dynasty is not needed: a character without one is lowborn. *Tests:* a character with only a name and a birth date held a county, with "Missing loc for name", "does not have a faith scripted, will default to first scripted faith" and "has no culture" in `error.log`. A title entry naming a character born after the start logs "no such character"; such a character does not exist at the start.

**Names.** A character's `name` is a localization key. Where vanilla has the name in `localization/english/names/character_names_l_english.yml`, the mod uses it. A name vanilla lacks goes in `localization/english/wk_character_names_l_english.yml`, keyed by the name itself as vanilla's are, not by a `wk_` key, because culture name lists share these keys. *Test:* `name = "Soranus"` with the key `Soranus` showed the name with no error.

**Dynasties and houses.** A dynasty is keyed `wk_dyn_<name>` in `common/dynasties`, with `name = wk_dynn_<name>` and a `culture`; a house is keyed `wk_house_<name>` in `common/dynasty_houses`, with `name = wk_dynn_<name>` and `dynasty = wk_dyn_<name>`. The name keys go in the region's localization file. A character takes `dynasty` or `dynasty_house`, and one given a house belongs to the house's dynasty. *Tests:* a mod dynasty and house were shown by their localized names, and a dynasty whose name key had no localization logged "Missing name for dynasty".

**Vanilla's characters stay untouched where the start does not need them.** A vanilla character born after the start does not exist at the start, and one dead before it exists only as a dead ancestor; neither logs anything unless a title names him as holder at the start. Vanilla's characters alive in 373, such as Valens and Shapur II, exist in the mod's world with whatever vanilla gives them.

**Changing a vanilla character.** Where the mod needs a person vanilla already has, it keeps vanilla's character and key, so that vanilla's family and title entries that name him still hold, and changes him from the region's file with `history_override_priority = 1`. The override replaces every base attribute and the birth date, and keeps none of vanilla's, so it restates each one the character should have; its dated entries are added to vanilla's. *Tests:* an override of character 1700 with only a birth date gave a nameless lowborn without culture or faith, with errors for each; one that restated the name, dynasty, culture and rite gave "Basileios Makedon" with no error. An override without a birth date logged "No birth date for character".

**Removing a vanilla character** from the start is done by an override that adds a death before the start, restating his base attributes and birth. Every title he holds at the start then needs a new holder. *Test:* a death added to character 159431 at 372.6.1 left `c_devon` and `c_cornwall` held by a dead man, and the game gave them a made-up ruler.

## Files and keys

The mod's history goes in a subfolder `wk/` of each history folder. The game applies it after every vanilla history file, including those vanilla keeps in subfolders such as `history/titles/ce3/`, so at an equal date the mod's entry wins.

| Kind | File | Keys |
| --- | --- | --- |
| Province history | `history/provinces/wk/wk_<region>.txt` | vanilla's province ids |
| Title history | `history/titles/wk/wk_<region>.txt` | vanilla's or the mod's titles |
| Characters | `history/characters/wk/wk_<region>.txt` | `wk_<name>` |
| Dynasties | `common/dynasties/wk_<region>.txt` | `wk_dyn_<name>` |
| Houses | `common/dynasty_houses/wk_<region>.txt` | `wk_house_<name>` |
| Dynasty and house names | `localization/english/wk_<region>_l_english.yml` | `wk_dynn_<name>` |
| Character names | `localization/english/wk_character_names_l_english.yml` | the name itself |

`<region>` is the region's name in lower case with underscores: `wk_thrace`, `wk_asia_minor`. A region whose rulers layer is split by realm still writes one file per kind. Each entry carries a comment naming the barony, county or person, and where a key stands in for one the mod has not yet defined, such as a vanilla culture for a period one, the comment says so. History of the framework layers, such as the top rulers, goes in files named for the layer, as `wk_top_rulers.txt`.

**Generated holders.** History made by the generator is in files named `wk_generated_<region>.txt` in the same `wk/` folders and in `common/dynasties`, and its keys start `wk_gen_`. No hand-made file takes that name or prefix, and no hand edit is made in a generated file. When a region's rulers layer gives a county its holder, the same commit removes the generated entries for that county and every generated character left holding nothing. Two mod files must never set the same title or province at the same date: which wins would depend on the file names, and `wk_generated_balkans.txt` sorts after `wk_balkans.txt`.

**`history/titles/wk_dead_holders_373.txt`** leaves vacant the titles vanilla gives a holder who is dead in 373. A region that writes a title listed there removes its entry in the same commit.

## Dates

- **The state at the start is dated 373.1.1**: every holder, liege, government and prosperity a region sets for 1 January 373. A dated entry follows every vanilla entry before the start, and in the `wk/` folder it wins vanilla's entries at 373.1.1.
- **An earlier date only for an earlier event**, such as an earlier holder of the title. It does not set the state at the start, because a vanilla entry between it and the start overrides it.
- **Province values are undated.** No vanilla province sets culture, faith, rite or holding in a dated entry before 373, so the mod's undated value holds at the start. Vanilla's districts dated before 373 stay in force beside it, as Hadrian's Wall did in the test above; `history/_provinces.info` says a later `districts` entry replaces a province's regular districts, which these tests did not try.
- **Characters** are born before 373.1.1, and die after it or not at all.

## What a region checks

Before a region's history is merged, its session runs, on its branch and on `main`:

- ck3-tiger, which must report nothing new;
- the coverage count, in which the region's counties pass Culture and faith, Holder, Ruler and Holdings;
- the launch test, whose report counts the counties without a holder after history and the titles held by a dead character. The first falls by the number of counties the region gave a holder where vanilla had none, and the second must not rise. The entries counted under `characterhistory.cpp`, `history.cpp` and `titlehistory.cpp` must not rise either: they hold the missing names, cultures, faiths and characters, and most name no file.
