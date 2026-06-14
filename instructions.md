task_kawaii_cafe: Kawaii Café Tycoon

Welcome to the development track for the Fenrir Project. Your objective is to build a production-ready, highly layout-adaptable web-based management game titled **Kawaii Café Tycoon**. This document establishes your structural development timelines, core engine steps, strict technical constraints, and asset boundaries[cite: 1].

---

 Project Phase Timeline & Milestones

The end-to-end development window scales across a 5-week timeline, organized into precise structural milestones:

| Milestone | Target Completion | Core Project Deliverables |
| :--- | :--- | :--- |
| **M1** | End of Week 1 | Repository configuration, workspace layout initialization, local state creation, and system access role guards. |
| **M2** | End of Week 2 | Main Café Dashboard interface creation, fluid-width viewport testing, layout assembly, and player profile components. |
| **M3** | End of Week 3 | Asynchronous Customer Queue generation, automated spawning loops, and numerical patience calculation arrays. |
| **M4** | End of Week 4 | Recipe selection validation engines, interactive cooking input matrices, and the Decoration Shop asset mutation system. |
| **M5** | End of Week 5 | Manager metrics panel, balancing metrics analysis, deployment execution, and delivery documentation handoff. |

---
️ Step-by-Step System Build Guide

Follow this sequential algorithmic architecture to construct the game's execution engine:

 Step 1: Establish the State Configuration Object
Initialize a global, non-mutating state parameters engine in your main script layer to track the running variables of the session profile. Do not allow global variables to leak outside this container:
```javascript
const CafeEngineState = {
    totalGoldReserves: 0,
    historicalHighScore: 0,
    activeCustomerQueue: [],
    purchasedUpgrades: [],
    currentSessionScore: 0
};