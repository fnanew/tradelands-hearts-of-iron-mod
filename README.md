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
9. **No Yuletide content yet.** Nothing in the events, focuses or localisation mentions the Yuletide Extravaganza, so that part still needs to be written.

These were spotted by reading the files, not by launching the game. Running the mod with `-debug` and reading `error.log` will give the full list.
