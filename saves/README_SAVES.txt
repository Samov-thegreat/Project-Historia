================================================================================
PROJECT HISTORIA :: saves/README_SAVES.txt
ROLE: Campaign Save Directory Specification (Git-Tracked Single Save File)
CROSS-REFERENCES: ../engine/03_settings_and_configuration/02_autosave_and_thinking_settings.txt,
                  ../engine/11_setup_saves_and_continuity/03_single_save_file_schema.txt
================================================================================

[1] HOW SAVES WORK IN PROJECT HISTORIA
--------------------------------------------------------------------------------
1. SINGLE OVERWRITTEN SAVE FILE (ZERO SAVE SLOTS):
   When you start a new campaign, Historia-Engine creates ONE plain-text save
   file in this directory:
   `saves/historia_save.txt`

   Whenever an autosave triggers (controlled by your `autosave_policy` setting—
   `EVERY_TURN` by default) or when you request a manual save, the AI OVERWRITES
   `saves/historia_save.txt` in place.

2. GIT TRACKING:
   Save files inside `saves/` are intentionally NOT ignored by `.gitignore`, so
   you can commit and push your active campaign (`git add saves/historia_save.txt`)
   to GitHub to back up or continue your reign from anywhere.

3. SPOILER WARNING FOR PLAYERS:
   `saves/historia_save.txt` is split into two halves:
   - Top half (`[SECTION A: RULER_VIEW]`): Safe for the player to read anytime!
   - Bottom half (`[SECTION B: ENGINE_TRUTH — DO NOT READ]`): Contains the AI's
     internal M&T true ledgers, the **Hidden Tech Tree**, true NPC/Spymaster
     loyalties, in-transit couriers, and undiscovered coup/assassination plots.
     Stop scrolling at the `# SPOILER BOUNDARY #` banner to preserve Fog of War!
