# GMP-001 – Eye Control Allows the Player to See Through Room Walls

---

## 1. Bug Information

| **Field** | **Details** |
|:---|:---|
| **Game** | Grandma Multiplayer |
| **Module** | Eye Control / Visibility System |
| **Bug Type** | Gameplay / Visual / Camera Clipping |
| **Platform** | Android |
| **Testing Type** | Exploratory Testing |
| **Severity** | Low |
| **Priority** | High (Provisional) |
| **Status** | Active and Reproducible |

---

## 2. Bug Description

During normal gameplay, the eye control allows the player to rotate the camera approximately 180 degrees to view the area behind the character, such as checking whether an enemy is following.

However, when the player stands very close to a wall or room boundary and activates the eye control, the camera unexpectedly provides visibility through the wall, allowing the player to observe areas inside adjacent rooms.

---

## 3. Preconditions

- The game is running in multiplayer mode.
- At least two players are participating in the same session.
- The player is standing close to a wall or room boundary.

---

## 4. Steps to Reproduce

1. Launch **Grandma Multiplayer** and enter a gameplay session.
2. Navigate to a corridor or basement area.
3. Stand close to a wall or room boundary.
4. Position the character directly beside the wall.
5. Activate the eye control to view the area behind the character.
6. Observe whether the camera reveals areas through the wall.
7. Repeat the same action at different wall boundaries.

---

## 5. Expected Result

The eye control should provide the intended rear-view perspective without revealing areas that should be blocked by walls.

---

## 6. Actual Result

The camera appears to clip through or bypass the wall boundary, allowing visibility into otherwise obstructed rooms.

---

## 7. Reproducibility

The behaviour was observed multiple times across approximately five days of gameplay.

- **Reproduction Frequency:** 8/10 attempts.
- **Observation Period:** Approximately five days.

---

## 8. Impact

- May reveal enemy positions through walls.
- May provide unintended gameplay information.
- Could affect the intended difficulty and fairness of gameplay.

---

## 9. Evidence

**Evidence to be attached:**

- Screenshot showing the normal eye-control view.
- Screenshot showing visibility through the wall.
- Gameplay recording demonstrating the issue.

---

## 10. Tester Notes

This report is based on independent exploratory gameplay testing. The issue was observed repeatedly during gameplay. Further controlled testing is required to confirm the exact reproduction conditions and whether the behaviour occurs across different wall boundaries.

---

*This is an independent Game QA practice report and is not an official report submitted to the game's developers.*
