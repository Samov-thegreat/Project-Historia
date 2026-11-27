================================================================================
PROJECT HISTORIA :: dlcs/README_DLCS.txt
ROLE: Additional Content (DLC) Mount Directory for Project Historia
CROSS-REFERENCES: ../engine/12_expansions_and_dlc_hooks/00_dlc_hook_specification.txt,
                  ../engine/12_expansions_and_dlc_hooks/README_PLANNED_DLCS.md
================================================================================

[1] EXPANSION / DLC DIRECTORY
--------------------------------------------------------------------------------
Drop Project Historia Additional Content (DLC) folders into this `./dlcs/`
directory (or `./engine/12_expansions_and_dlc_hooks/`).

Each expansion pack consists of plain-text `.txt` (and optional `.md`) modules
headed by a `00_DLC_MANIFEST.txt` declaring which named `[DLC_HOOK]` points in
`Historia-Engine` it activates.

Pre-Installed Free DLC (Active by Default):
- `dlc_00_arms_of_the_west/` — **Arms of the West**: Adds the zero-time
  `/console` cheat suite (structured commands + natural-language `/console`,
  with optional Ironman Lock) and deep shared **Western European Land Military**
  mechanics (*British Isles, Iberia, Gaul [France], Low Countries, Germania,
  Italia + Crusader/Colonial Offshoots*, plus institutional inheritance for any
  other *European* nation).

Planned Expansion Slot #1:
- `dlc_01_subnational_and_vassal_rulers/` — Unlocks starting and playing as
  non-sovereign vassals, feudal dukes/counts, provincial governors/satraps,
  colonial viceroys, Chartered Company directors, and non-shogun daimyo.
