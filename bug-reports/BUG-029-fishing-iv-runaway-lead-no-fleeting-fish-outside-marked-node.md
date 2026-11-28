---
id: BUG-029
title: "Fishing IV: A Runaway Lead Quest Does Not Spawn Fleeting Fish When Fishing at Nodes Other Than the Quest-Marked Node"
game: BitCraft Online
company: Clockwork Labs
category: "Gameplay / Quests & Fishing"
severity: Low
status: Submitted
---

# BUG-029: Fishing IV: A Runaway Lead Quest Does Not Spawn Fleeting Fish When Fishing at Nodes Other Than the Quest-Marked Node

## Problem Description
The quest **Fishing IV: A Runaway Lead** states that *"There is a chance for a Fleeting Fish to appear when catching ocean fish"*, and its objective is to catch the **[Impressive Linus]** by interacting with the Fleeting Fish that appears.

The quest guides the player to a specific fishing node. When the player fishes at a different ocean fish node (not the one marked by the quest), no Fleeting Fish (runaway fish) appears. This contradicts the quest text, which describes the event as happening when catching ocean fish in general, and nothing in the quest tells the player that only the marked node can trigger it.

---

## Environment
* **Game:** BitCraft Online
* **Region / Location:** Talora (R7), Calm Forest (N 4398, E 3977)
* **Activity:** Fishing from a boat, *Frenzied School Of Briny Linus* (Tier 1 – Chummed Ocean Fish School)
* **Character:** Fishing Lv. 17, Rod Tier 1
* **Build version:** Not shown in client at time of report

---

## Preconditions & Steps to Reproduce
1. Have the quest **Fishing IV: A Runaway Lead** active.
2. Ignore the fishing node marked by the quest and go to a different ocean fish node (e.g., a *Frenzied School Of Briny Linus* node).
3. Keep fishing at that node until its timer is almost over, catching fish continuously (the screenshot shows consecutive catches of 23 EXP each).
4. Observe whether a Fleeting Fish appears and whether the quest tooltip hint (Press `U` to toggle tooltips) shows one.

---

## Expected vs. Actual Result

| Type | Result |
| :--- | :--- |
| **Expected Result** | Per the quest text, there is a chance for a Fleeting Fish to appear when catching ocean fish, so it should be able to appear at any ocean fish node (or, if it is meant to work only at the marked node, the quest should say so). |
| **Actual Result** | No Fleeting Fish appears when fishing at a node that is not the one marked by the quest. The quest cannot be advanced from those nodes. |

---

## Technical Observations & Potential Causes
* **Quest-Scoped Spawn Condition:** The Fleeting Fish spawn may be tied to the specific node/resource ID the quest points to, instead of to the general "ocean fish" category described in the quest text.
* **Misleading Quest Text:** If the restriction is intended, the description ("when catching ocean fish") does not communicate it, and the player loses time at nodes that can never trigger the event.
* **Note on Reproducibility:** The quest describes the event as a *chance*, so a low spawn rate could also explain a few failed attempts. In this case the player fished continuously until the node's timer was almost over and no Fleeting Fish appeared at all, which makes bad luck unlikely; the rate at the marked node was not measured.

## Screenshot

![Fishing IV: A Runaway Lead quest active while fishing at a non-marked node](bug-reports-images/Bug-029.png)
