# Project Historia

**Project Historia** is a fully text-based, AI-powered historical role-playing and grand strategy game spanning all of human history—from the Bronze Age to the modern nuclear and digital age.

Powered by **[Historia-Engine](./engine/)** (mounted at `engine/` as a Git submodule), Project Historia places you inside the mortal body of a **single sovereign ruler**—never an omniscient "national spirit"—while the AI simulates the entire surrounding living world with historical accuracy and deep structural mechanics inspired by *Crusader Kings III*, *Europa Universalis IV*, and *EU4: MEIOU and Taxes v3.0*.

---

## How to Launch & Play

Point your AI assistant (in Arena Agent Mode, Claude Code / Cursor, or an LLM Project Knowledge pack) to:

```text
00_PLAY_PROJECT_HISTORIA.txt
```

When launched, the AI automatically:
1. Checks `saves/` for an active campaign save file (enabling instant **Continue Campaign** if present),
2. Loads the core kernel of **`engine/00_BOOT_AND_ROUTER.txt`**, and
3. Renders the **Project Historia Main Menu** in clean Markdown (`menu_and_ux/01_main_menu_screen.md`).

---

## Key Features

- **Play Any Sovereign on Any Date in History:** Choose from **11 Featured Historical Bookmarks** (`1279 BCE` to `1962 CE`, including `1066`, `1356`, and `1444`) OR enter **any custom calendar date** and sovereign polity on Earth.
- **Historical Sovereign or Grounded Custom Ruler Designer:** Step into the shoes of a real historical leader or design a strictly human-realistic custom ruler integrated organically into your polity's succession and politics.
- **Embodied Rulership & Epistemic Fog of War:** Govern from one physical location at a time. News and decrees travel at era-accurate **Communication Efficiency (CE)** speeds, and chancery ledgers are filtered through **State Reach**, census capacity, and official corruption.
- **MEIOU & Taxes v3 Structural World Simulation:** Living social classes, subsistence, autonomous estate & private infrastructure investment, sovereign debt & central banking, Subject Nations, Embodied Personal Unions, overseas & internal Colonization, multi-stage Disasters (`%` meters), and an internal AI **Hidden Tech Tree** driving your visible unified **Technology Level**.
- **Pre-Installed Free DLC — *Arms of the West* (`dlcs/dlc_00_arms_of_the_west/`):** Includes the zero-time **`/console` Cheat Suite** (structured Paradox-style commands + natural-language `/console`, with optional Ironman Lock) and a full **Western European Land Military** overhaul (*British Isles, Iberia, Gaul/France, Low Countries, Germania, Italia + Crusader/Colonial Offshoots*, plus institutional inheritance for any other *European* nation: Officer Corps politics, Named Regiments/Household Guards/Chivalric Orders, Contract Mercenaries, Bastion Siegecraft, Magazine & Canton Reserves, Professionalism/Drill, and Asymmetric Land Doctrines).
- **Tunable Experience & Git-Tracked Single Save:** Adjust the **Narrative ↔ Mechanical Slider**, **Autosave Policy**, **AI Thinking Length**, and **Battle Command Control** anytime. Your campaign writes and overwrites a single `.txt` save file inside `saves/` (tracked in Git so you can commit and sync your reign across sessions or machines).

---

## Repository Layout

```text
Project-Historia/
├── 00_PLAY_PROJECT_HISTORIA.txt       # Master Game Launcher & AI Boot File (.txt)
├── README.md                          # Repository overview (.md)
├── .gitmodules                        # Mounts Historia-Engine at engine/
├── engine/                            # [Git Submodule] Historia-Engine v1.1 (42 .txt + 4 .md)
├── menu_and_ux/                       # Main Menu, New Campaign, Custom Ruler Designer & Settings (.md/.txt)
├── bookmarks/                         # 11 Featured Historical Bookmarks + Any-Date Start Guide (.txt)
├── player_guide/                      # Quickstart controls & sovereign statecraft survival guide (.md/.txt)
├── saves/                             # Git-tracked folder holding the single overwritten campaign save (.txt)
└── dlcs/                              # Expansion pack mount directory (e.g., Sub-National / Vassal Rulers DLC)
```

---

## Cloning With the Engine Submodule

Because `engine/` is a Git submodule pointing to `Historia-Engine`, clone with `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/<YOUR-USERNAME>/Project-Historia.git
```

Or if already cloned without submodules:

```bash
git submodule update --init --recursive
```
