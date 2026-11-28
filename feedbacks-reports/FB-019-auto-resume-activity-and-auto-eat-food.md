---
id: FB-019
title: "Auto-Resume Gathering/Crafting After Stamina Recovery and Auto-Eat Food When Effects Expire"
game: BitCraft Online
company: Clockwork Labs
category: "Feedback / Quality of Life & Stamina Management"
severity: Feature Request / QoL
status: Submitted
---

# FB-019: Auto-Resume Gathering/Crafting After Stamina Recovery and Auto-Eat Food When Effects Expire

## Problem Description
During long gathering or crafting sessions, the player has to keep manually monitoring two things:

1. **Stamina:** When stamina runs out, the active gathering or crafting action stops. Once stamina has recovered, the player must notice this and manually start the activity again.
2. **Food effects:** When a food buff expires, the player must notice it and manually eat another food item from the inventory to keep the benefit active.

Both tasks interrupt sustained play and are easy to miss, which costs time and progress, especially during long, AFK-style sessions.

---

## Feedback & Proposed Solutions

### Solution 1: Auto-Resume Activity After Full Stamina Recovery (Toggle)
* **Option:** Add an on/off toggle button (e.g., *"Auto-resume activity after stamina recovers"*) in the settings and directly on the active activity UI (see Solution 3).
* **Behavior:** When enabled, if the player runs out of stamina while gathering or crafting and later recovers their **full** stamina, the same activity starts again automatically (same recipe or resource target, same station or node context).
* **Suggested safeguard:** Automatic restart should not trigger if the player manually stopped the activity, moved away from the station or node, or changed the activity target.

### Solution 2: Auto-Eat Food When Effect Expires (Toggle)
* **Option:** Add an on/off toggle button (e.g., *"Auto-eat food when effect ends"*) in the settings and directly on the active activity UI (see Solution 3).
* **Behavior:** When enabled, once a food effect stops, the game automatically consumes a food item from the player's inventory to reapply the effect.
* **Suggested safeguard:** If the inventory has no suitable food, the feature should do nothing and notify the player, and it should never consume food the player has marked as protected or reserved.

### Solution 3: Quick-Access Toggle Buttons on the Activity HUD
* **Placement:** Show two small toggle buttons (one for auto-resume, one for auto-eat) next to the active gathering/crafting progress bar, and also in the station's Craft Recipe menu, so players can switch them on or off without opening the settings menu.
* **State indicator:** Each button clearly shows whether it is ON or OFF (highlighted vs. dimmed icon) and has a tooltip describing what it does.
* **Persistence and defaults:** Both options are **disabled by default** and the chosen state is remembered between sessions. Each toggle works independently, so a player can use one without the other.
* **Notifications:** When an automatic action cannot be performed (e.g., no suitable food in the inventory, or the activity cannot be resumed because the player moved away), show a short notification and leave the toggle state unchanged.

---

## Expected Impact
* Reduces manual interruptions during long gathering and crafting sessions.
* Lets players keep progress going while stamina recovers, without constant monitoring.
* Keeps food buffs active consistently, which supports stamina and efficiency management during sustained activity.
* Both options are opt-in toggles (off by default), so players who prefer full manual control are unaffected.
* Quick-access buttons on the HUD make it easy to enable or disable the automation depending on the situation (e.g., enabling it before stepping away).
