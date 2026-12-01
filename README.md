# Rolling Endless Calendar (v3.6.1) — *Papers, Please*

**Author:** Dimitrije Lukovski  
**Co-Developer / Reverse Engineering & Code Assistance:** Google Gemini ("M. Vonel", Ministry of Information)  
**Bug Reports & Feedback:** dimeluki@gmail.com  
**Target Game Version:** *Papers, Please* v1.4.11+ (Unity IL2CPP / Steam)  
**Mod Loader:** BepInEx 6 (Unity IL2CPP x64)

## Overview
In vanilla *Papers, Please* Endless Mode, every shift resets back to **January 1st–4th, 1983**, regardless of how many shifts you complete.  
**Rolling Endless Calendar** turns Endless Mode into an ongoing, persistent border career starting on **January 1st, 1983** (`01.01.1983`) and advancing forward **one calendar day after every completed shift**—while keeping your chosen **Endless Mode difficulty rules (1–4)** and **course mode (Timed, Perfection, Endurance)** completely intact.

## Features
- **True Multi-Day Progression:** Starts on **January 1st, 1983** and advances `+1 day` (`January 2nd`, `January 3rd`, ..., `January 7th`, and indefinitely onward) after each completed shift.
- **Persistent Career Save:** Automatically saves your current day progress (`DayOffset`) to `BepInEx/config/com.dimitrije.rollingendlesscalendar.cfg` so your calendar persists across game restarts.
- **Full Visual & Document Sync:**
  - **Intro Title Card:** Displays the exact rolling date (`January 1st, 1983`, etc.).
  - **Official Bulletin Header:** Syncs the top-right bulletin date (`01.01.1983`, `MM.dd.yyyy`) to match your current shift.
  - **Desk Calendar (`ConsoleEnt`):** Updates the booth desk clock/calendar (`01.01.83`).
  - **Dynamic Entrant Documents:** Passports, entry permits, ID supplements, and expiration dates (`DOB`, `EXP`, `Enter by`) dynamically generate relative to your current rolling date.
- **Difficulty Preservation:** Play Difficulty 2, 3, or 4 rules starting from **January 1st, 1983** without resetting or breaking rulebook progression.

## Installation
1. Install **BepInEx 6 (Unity IL2CPP x64)** into your *Papers, Please* game folder.
2. Extract the contents of this archive into your *Papers, Please* root directory so that `RollingEndlessCalendar.dll` is placed inside:
   `Papers Please/BepInEx/plugins/RollingEndlessCalendar.dll`
3. Launch *Papers, Please* and enter **Endless Mode**.

## Resetting Your Calendar
To start a fresh career back on **January 1st, 1983**, open `BepInEx/config/com.dimitrije.rollingendlesscalendar.cfg` and set:
`DayOffset = 0`

## Credits
- **Dimitrije Lukovski** — Concept, architecture, live testing, IL2CPP inspection, and release maintenance.
- **Google Gemini ("M. Vonel")** — IL2CPP reverse-engineering analysis, C# plugin implementation, and debugging assistance.
- **Lucas Pope (3909)** — *Papers, Please*.

## Bug Reports
Found an edge case on late calendar dates or specific Endless modifiers? Email **dimeluki@gmail.com** with your `BepInEx/LogOutput.log`.
