# Project Tradelands: A Hoi4 Mod

A Hearts of Iron IV total-conversion mod set in the world of the Roblox game *Tradelands*, built on a blank-map template. The planned focus is the **Yuletide Extravaganza** event.

This repository holds the mod folder exactly as it was last saved (version 0.1, built for HOI4 1.12.12 / 1.12.14, Steam Workshop id `2966579880`). Nothing has been changed yet except adding this README and a `.gitattributes`.

## What's in it

- **Countries (7 tags):** WCT Kingdom of Whitecrest, NVB Republic of Nova Balreska, UNV Union of New Verdantium, BWC Blackwind Pirates, NAS Republic of Nassau, ROF Republic of Freeport, and TST (a leftover test country from the template).
- **Map:** custom `provinces.bmp`, 214 states, 26 strategic regions, terrain, heightmap, rivers, supply nodes and railways.
- **Content:** focus trees for Whitecrest, Nova Balreska, New Verdantium and Blackwind plus a generic tree; 17 event files; decisions; ideas; characters for six nations with portraits; flags; loading screens; a 1936 "The Coming Storm" bookmark.
- **Localisation:** English only.

## Installing locally

Copy (or clone) this repo into `Documents/Paradox Interactive/Hearts of Iron IV/mod/I_LOVE_TRADELANDS`, then put a copy of `I_LOVE_TRADELANDS.mod` one level up in `.../mod/` and fix its `path=` line to point at that folder.

## Known issues for current HOI4

The current game is on the 1.20.x line, so the mod is about eight major patches behind. Things that stand out from reading the files:

1. **`supported_version` is `1.12.14`.** The launcher will flag the mod as out of date. Bump it once the mod loads cleanly.
2. **Copies of vanilla files frozen at 1.12.** `common/technologies/*`, `common/units/equipment/*` (plus modules and upgrades), `common/ideas/_economic.txt`, `common/terrain/00_terrain.txt` and `interface/countrydoctrinetreeview.gui` appear to be copies of 1.12 base-game files. They override the current versions, which have changed in later patches, so they are the most likely source of crashes and errors. Best fix: delete the ones that weren't actually edited and re-copy only what the mod needs from the current game.
3. **`map/supplyareas/` (358 files) is obsolete.** Supply areas were replaced by supply nodes in 1.11; `map/supply_nodes.txt` is what the game reads now. The folder and its `replace_path` line can go.
4. **Undefined characters.** `history/countries/*` recruits 20 `ALG_*` characters (e.g. `ALG_stc`, `ALG_democratic_guy`) that aren't defined in `common/characters/`. They're leftovers from copied Algeria files and will error on load.
5. **`descriptor.mod` problems.** `replace_path="country_leader"` isn't a real folder, `replace_path="common/units/names_divisions"` doesn't match the actual folder `common/units/names_divisons` (misspelled, so the game ignores it), and the tags `Map`/`Utilities` are from the template.
6. **Misspelled folder `common/opinion_modifers`.** The game only reads `common/opinion_modifiers`, so those files are currently ignored.
7. **Old leader art layout.** `gfx/leaders/` and `interface/_leader_portraits.gfx` use the pre-1.11 portrait setup alongside the newer `gfx/characters/` one. Worth consolidating into the character system.
8. **Template leftovers.** `readme.txt` is the blank-map template's readme, and the TST test country, test strategic region and test supply area are still in.
9. **Neutrality ideology braces.** In `common/ideologies/`, the line `# anarchism = {` is commented out but its closing `}` is not, which closes the neutrality `types` block early. Whitecrest is a neutrality country, so this is worth fixing.

These were spotted by reading the files, not by launching the game. Running the mod with `-debug` and reading `error.log` will give the full list.

## FlipppyJr's Yuletide Extravaganza

The Nova Balreska vs Whitecrest war of December 18-26, 2020, as recorded in the TL War Rules archive.

- **Start:** Nova Balreska takes the decision *Launch the Yuletide Extravaganza* (needs Whitecrest to own Perth and 30% war support). It declares war with a wargoal on Perth, gives Nova Balreska the *Yuletide Spirit* for 180 days and fires a world news event.
- **Battles:** each battle is a decision in the *FlipppyJr's Yuletide Extravaganza* category that takes 5 to 7 days and then resolves. Results are weighted 60/40 toward the historical outcome and shift with the real army or navy strength of both sides. A lost Balreskan battle can be fought again after 14 days of regrouping.

| # | Date | Battle | Attacker | Historical result in game |
|---|------|--------|----------|---------------------------|
| 1 | Dec 18 | Invasion of Whitecrest | Nova Balreska | Admiral orobloxian98 captured (retired), Whitecrest gets *Admiralty in Disarray* |
| 2 | Dec 20 | Naval Battle off Nova Balreska | Whitecrest | Invasion prevented, Whitecrest gets *Scattered Invasion Fleet* |
| 3 | Dec 21 | Naval Battle off Whitecrest | Nova Balreska | Whitecrest gets *Blockaded Harbours* |
| 4 | Dec 21 | Second Invasion of Whitecrest | Nova Balreska | Vice Admiral MaxuimMax captured (retired) |
| 5 | Dec 22 | Siege of Clydesdale | Whitecrest | Whitecrest retreats |
| 6 | Dec 22 | Invasion of Perth | Nova Balreska | King Tram killed, Whitecrest picks a regency, revenge, or crowning Cladtain Zachgaudio |
| 7 | Dec 26 | Second Invasion of Perth | Nova Balreska | Nova Balreska occupies Perth, Whitecrest is offered the Yuletide Peace |

- **Peace:** Whitecrest can accept (Perth transfers to Nova Balreska, white peace, world news event) or refuse and fight on, after which Nova Balreska can re-offer the peace every 30 days while it holds Perth.

Files: `common/decisions/yuletide_extravaganza.txt`, `common/decisions/categories/yuletide_decision_categories.txt`, `common/scripted_effects/yuletide_scripted_effects.txt`, `common/ideas/yuletide_extravaganza.txt`, `events/YuletideExtravaganza.txt`, `localisation/english/yuletide_l_english.yml`, and the two admirals in `common/characters/WCT.txt`.
