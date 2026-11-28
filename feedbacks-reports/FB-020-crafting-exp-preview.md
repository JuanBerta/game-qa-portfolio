---
id: FB-020
title: "Display Expected EXP Gain Before and During Crafting/Processing"
game: BitCraft Online
company: Clockwork Labs
category: "Feedback / UI & Quality of Life"
severity: Feature Request / QoL
status: Submitted
---

# FB-020: Display Expected EXP Gain Before and During Crafting/Processing

## Problem Description
When opening a station's **Craft Recipe** menu, the interface shows the requirements (station level, profession level, tool level, materials), the **Effort to craft**, the **Estimated time** and the outputs, but it does **not** show how much EXP the player will earn from the craft.

The same applies while a craft is already running: the HUD progress bar shows the item name, progress (e.g. `1564/3900`), stamina cost and action interval, but no EXP information. The only EXP feedback is the floating `EXP` text that appears over the character **after** each action has completed (e.g. `41 EXP`), which is too late to help with any decision.

As a result, players cannot compare recipes by EXP efficiency or plan their profession leveling (e.g. "how many crafts until the next level?") from inside the game. They have to leave the game and use a third-party tool (such as the Bitjita XP Calculator) or craft a few items and read the floating numbers to estimate it.

---

## Feedback & Proposed Solutions

### Solution 1: EXP Line in the Craft Recipe Menu
* In the **Craft Recipe** panel, add an **EXP per craft** (or **EXP reward**) stat line in the requirements/stats list, next to **Effort to craft** and **Estimated time**.
* Optionally also show the total EXP for the full queued job (e.g. `EXP per craft: 41 / Total: 2,460`), since the recipe screen already displays the output quantity and the total effort.

### Solution 2: EXP Information on the Active Crafting HUD
* On the HUD progress bar of the running job, add the expected EXP of the current craft and/or the accumulated EXP earned so far in the job, next to the existing stamina cost and action-time indicators.

### Solution 3 (Optional): Progress to Next Level
* Show an estimate of how much of the current profession level the job will cover (e.g. `+12% to Level 41 Tailoring`) so players can plan long crafting sessions.

---

## Expected Impact
* Lets players choose the most efficient recipe for leveling directly from the station menu, without external calculators or trial and error.
* Complements the existing information (Effort, Estimated time) so players can reason about time vs. EXP at a glance.
* Improves transparency of the progression system and reduces friction for new players learning which recipes are worth crafting.
* Pairs well with the stamina-duration indicator proposed in [FB-018](FB-018-stamina-depletion-timer-crafting-ui.md).

## Screenshots
**Active crafting HUD** (progress bar, stamina cost and action time are shown; expected EXP is not, only the floating `EXP` text above the character after each action):

![Crafting HUD without EXP information](feedback-images/FB-020-1.png)

**Craft Recipe menu** (Effort to craft and Estimated time are shown; EXP reward is missing):

![Craft Recipe menu without EXP information](feedback-images/FB-020-2.png)
