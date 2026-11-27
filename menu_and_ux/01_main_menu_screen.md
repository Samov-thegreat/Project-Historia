# Project Historia — Main Menu Specification

**Module:** `menu_and_ux/01_main_menu_screen.md`  
**Style Law:** Pure clean Markdown headings, dividers, tables, and blockquotes (**zero** ASCII/Unicode box-drawing characters), matching `engine/10_ui_and_narrative/01_markdown_ui_spec.md`.

---

## Canonical Main Menu Screen Template

Render this clean Markdown Main Menu when booting `00_PLAY_PROJECT_HISTORIA.txt` (populating the **Continue Campaign** banner dynamically from `./saves/historia_save.txt` if present):

---

### **PROJECT HISTORIA**
*Embodied Sovereign Role-Playing & Historical Grand Strategy · Powered by Historia-Engine v1.1*

> **Active Campaign Save (`saves/historia_save.txt`):**
> - *(If save exists)* **[Ruler Title & Name]** of **[Official Polity Name]** · *[Current Date & Season]* *(Turn [N])*
> - *(If no save exists)* *No active campaign in `saves/` — select a New Campaign option below to begin.*

---

| Option | Mode | Description |
| :--- | :--- | :--- |
| **1. Continue Campaign** | *Resume Reign* | Load `saves/historia_save.txt` directly at your sovereign's current seat of power |
| **2. Featured Historical Bookmarks** | *Curated Starts (1279 BCE – 1962 CE)* | Browse 11 iconic world-historical start dates (including **1066**, **1356**, **1444**, **1789**, **1936** & **1962**) |
| **3. Custom Date & Any Sovereign** | *Universal History Sandbox* | Enter **any exact date (`BCE` or `CE`)** and lead **any sovereign polity** on Earth |
| **4. Custom Ruler Designer** | *Create a Grounded Ruler* | Design a human-realistic custom leader for any start date & sovereign polity |
| **5. Engine Settings & Sliders** | *Configure Experience* | Tune the **Narrative ↔ Mechanical Slider**, **Autosave Policy**, **AI Thinking Length** & **Battle Control** |
| **6. Expansions (DLC) & Sovereign Guide** | *Modules & Handbook* | View installed Additional Content hooks & the Embodied Sovereign Quickstart Guide |

---

**Current Default Settings:** `Narrative-First Hybrid (Slider: 30)` · `Autosave: Every Turn` · `AI Thinking: Standard` · `Battle Control: Embodied Strict` · `Console: Enabled (Ironman OFF)`  
**Active Expansions:** `Arms of the West (Free DLC — Active)`

*Select an option by number or name—or simply state the **date, nation, and ruler** you wish to play to jump straight in.*
