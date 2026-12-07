# Faith keys

This doc lists the faith and rite keys a region's province and character history uses for 1 January 373, with what each stands for. How the faiths are defined is in `common/religion`, their state at the start in `history/faiths`, and the rules for history files in [history-files.md](history-files.md). A county capital and a character take both keys, `faith` and `rite`.

## Christian

The parties that contest the one imperial church, and the churches of Persia and Armenia, are rites of one faith, `christian_faith`, the catholic church. Communions with their own hierarchy outside it are faiths of their own.

| `faith` | `rite` | Stands for |
| --- | --- | --- |
| `christian_faith` | `wk_nicene_rite` | the Nicene party: Rome, Alexandria, the West, Basil's Cappadocia; the churches of Iberia and Aksum |
| `christian_faith` | `wk_homoian_rite` | the Homoian party, Valens' creed, and Ulfila's Goths; the main rite at the start |
| `christian_faith` | `wk_homoiousian_rite` | the Homoiousians and the Macedonians among them |
| `christian_faith` | `wk_persian_rite` | the church in the Sasanian realm |
| `christian_faith` | `wk_armenian_rite` | the church of Armenia, and of the Armenian satrapies |
| `wk_novatian` | `wk_novatian` | the Novatian church |
| `wk_donatist` | `wk_donatist` | the Donatist church of Africa |
| `wk_donatist` | `wk_rogatist` | the Rogatists of Mauretania |
| `wk_eunomian` | `wk_eunomian` | the Eunomians (Anomoeans) |

- **Not at the start.** `wk_apollinarian_rite`, the Apollinarians of the catholic church, exists only once play creates it; history does not use it.
- **Vanilla's Christian keys.** Vanilla's medieval rites of `christian_faith` (`roman_rite`, `byzantine_rite` and the others) are closed to conversion at 373, and the faiths that come later (`catholic`, `orthodox`, `nestorian`, `miaphysitism`, `armenian_apostolic` and the heresies) have no followers. History uses none of them.
