# 🎮 [Vishva Joshi] — Game QA & Security-Focused Software Tester

**Location:** Ahmedabad, India (Open to Remote / Hybrid / Relocation)  
**Connect:** [GitHub](https://github.com/supervishva2005-cloud) • [LinkedIn](#) • [Live Project: Kryptic Vision Hub](https://kryptic-vision-hub.onrender.com) • [Email](mailto:your.email@example.com)

---

## 👋 About Me

Final-year **B.Tech Information Technology** student and hands-on builder with practical experience in **black-box game testing, deterministic bug reproduction, and full-stack security auditing**. I combine structured gameplay edge-case isolation with technical debugging across input validation, UI scaling, and network layers.

* **Core QA Focus:** Functional Testing, Exploratory & Boundary Testing, State-Transition Soft-Locks, UI/Resolution Scaling, Regression Verification.
* **Technical Edge:** Experience building and auditing a full-stack cybersecurity platform (**Kryptic Vision Hub**), enabling clear developer-ready bug reports, log inspection, and adversarial input testing.

---

## 🛠️ QA & Technical Toolkit

| Category | Tools & Skills |
| :--- | :--- |
| **Testing & QA** | Black-Box Testing, Test Matrix Design, Severity/Priority Triage, Exploratory Testing, Regression Checks |
| **Capture & Logs** | OBS Studio, Windows Game Bar, Browser DevTools, Console/Player Log Inspection, Annotated Screenshots |
| **Dev & Security** | Python (Flask), PHP, JavaScript, MySQL, HTML5/CSS3, Docker, OWASP ZAP, Scapy, Git/GitHub |
| **Environments** | Windows 10 (64-bit), Android, Multi-Resolution Desktop Viewports (`1920×1080`, `1600×900`, `1280×720`) |

---

## 🐞 Game QA Case Studies (Sample Bug Reports)

> *Note: All gameplay bug reports below were captured on publicly available indie/open-beta builds with no NDA restrictions.*

### 1. `[Gameplay][Inventory] Opening pause menu during loot pickup animation soft-locks player movement`

| Attribute | Details |
| :--- | :--- |
| **Bug ID** | `QA-014` |
| **Severity / Priority** | **High** (Progression blocker; forces level restart) / **P1 — Must Fix** |
| **Reproducibility** | **100% (5/5 attempts)** |
| **Build & Environment** | `v0.8.4-beta` • Windows 10 (64-bit), 1920×1080 Fullscreen, Keyboard + Mouse (60 FPS) |

**Steps to Reproduce:**
1. Launch build `v0.8.4-beta` and load into **Level 1: Research Outpost**.
2. Approach any ground loot item until the `[E] Pick Up` prompt appears.
3. Press `E` to trigger the item-pickup animation.
4. Within ~0.3 seconds (before the item disappears from the floor), press `Esc` to open the Pause Menu.
5. Wait 2 seconds, press `Esc` again (or click **Resume**), and attempt `W / A / S / D` movement.

* **Expected Result:** Pause Menu closes, pickup animation completes, item is added to inventory, and player movement resumes cleanly.
* **Actual Result:** Pause Menu closes and the item disappears without entering inventory. The player character remains frozen in an idle state (`Warning: StateTransition blocked — InteractingState never exited`), requiring a restart.
* **Evidence:** `[📹 Watch 18s Repro Clip](#)` • `[📄 Console Log Snippet](#)`

---

### 2. `[UI][HUD] Quest objective text truncates and overlaps minimap border at 1280×720`

| Attribute | Details |
| :--- | :--- |
| **Bug ID** | `QA-019` |
| **Severity / Priority** | **Medium** (Readability loss on standard 720p displays) / **P2 — Normal** |
| **Reproducibility** | **100% (3/3 attempts)** |
| **Build & Environment** | `v0.8.4-beta` • Windows 10 (64-bit), 1280×720 Windowed (16:9) |

**Steps to Reproduce:**
1. Open **Settings → Video** and set display resolution to `1280×720`.
2. Load any mission containing a multi-line objective string (>45 characters).
3. Observe the top-right HUD container.

* **Expected Result:** Objective text wraps cleanly within safe-zone margins without overlapping adjacent HUD elements.
* **Actual Result:** Objective text overflows its bounding box and overlaps the left border of the minimap frame by ~24 px.
* **Evidence:** `[🖼️ View Annotated Screenshot](#)`

---

### 3. `[Audio][Menu] Rapidly toggling mute shortcut during scene transition causes overlapping BGM tracks`

| Attribute | Details |
| :--- | :--- |
| **Bug ID** | `QA-023` |
| **Severity / Priority** | **Low** (Audio degradation; resolved only by restarting client) / **P3 — Minor** |
| **Reproducibility** | **80% (4/5 attempts)** |
| **Build & Environment** | `v0.8.4-beta` • Windows 10 (64-bit), 1920×1080, Stereo Audio Output |

**Steps to Reproduce:**
1. On the Main Menu, click **Start Game** to trigger the fade-to-black loading transition.
2. Press `M` (Mute toggle) twice rapidly during the transition fade before gameplay audio initializes.

* **Expected Result:** Audio state respects the mute toggle cleanly and plays only the active level BGM track.
* **Actual Result:** Both the Main Menu theme and Level 1 ambient track play simultaneously out of sync.
* **Evidence:** `[📹 Watch 12s Audio Repro Clip](#)`

---

## 📋 Sample Test Matrix: 2D Action-Platformer Build

Structured test coverage designed before exploratory sessions to validate core mechanics, edge states, and UI scaling.

| Test ID | Area | Test Scenario | Condition / Input | Expected Outcome | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Controls** | Input device hot-swap mid-combat | Unplug controller or press keyboard key during attack combo | Prompts switch dynamically; zero dropped inputs or freeze | ✅ Pass |
| **TC-02** | **Boundary** | Acute corner collision check | Dash repeatedly into 45° terrain corners | Player collides cleanly without clipping out-of-bounds | ✅ Pass |
| **TC-03** | **State Logic** | Pause interrupt during loot pickup | Press `Esc` within 0.3s of pressing `E` on ground item | Interaction completes or cancels safely; movement stays active | ❌ Fail (`QA-014`) |
| **TC-04** | **Save / Load** | Force-close during autosave | Trigger `Alt+F4` while autosave indicator is active | Backup save restores cleanly with zero file corruption | ✅ Pass |
| **TC-05** | **UI / Display** | Non-native resolution HUD scaling | Switch between `1920×1080`, `1600×900`, and `1280×720` | All HUD widgets remain inside safe margins without overlap | ❌ Fail (`QA-019`) |
| **TC-06** | **Audio** | Mute toggle during scene load | Double-tap `M` during loading screen fade transition | Single active audio channel plays; no overlapping BGM tracks | ❌ Fail (`QA-023`) |

---

## 🔐 Technical QA & Edge-Case Engineering: Kryptic Vision Hub

**Role:** Project Lead & Full-Stack Developer  
**Tech Stack:** Python (Flask), PHP, JavaScript, Tailwind CSS, MySQL, Docker, Render  
**Links:** [Live Application](https://kryptic-vision-hub.onrender.com) • [GitHub Profile](https://github.com/supervishva2005-cloud)

### Why This Matters for Game QA
Building, testing, and deploying a full-stack cybersecurity and network-auditing suite trained me to think like both a **developer and an adversarial tester**—skills directly applicable to multiplayer stability, anti-cheat input validation, and client-server edge cases.

### Highlighted Defect & Security Case Studies
* **Malformed Input & Sanitization Bypass:** Discovered that nested/encoded payload strings bypassed initial client-side form validation in the vulnerability scanner module. Isolated minimal reproduction strings, enforced strict server-side sanitization, and executed regression checks across 20+ boundary test vectors.
* **Network Timeout & Session State Recovery:** Identified unhandled session drops during simulated packet loss and delayed API responses. Reproduced exact timeout thresholds, implemented graceful fallback states, and verified recovery across desktop and mobile viewports.
* **Cross-Team Defect Triage:** Coordinated a 5-member engineering team using structured issue tracking, severity prioritization, and post-fix regression verification prior to cloud deployment.

---

## ⚙️ My QA Workflow

1. **Isolate & Reproduce:** Strip away unrelated actions until a defect triggers reliably with minimal steps and a clear reproduction rate.
2. **Test Adjacent States:** Whenever a state-transition bug appears (such as pausing during pickup), immediately check sibling interactions (dialogue, jumping, inventory swaps).
3. **Document for Fast Fixes:** Use searchable `[Area][Sub-system]` titles, separate **Severity** from **Priority**, and attach concise video clips or logs so engineers can fix issues without guesswork.
