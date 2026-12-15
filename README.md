# GraphPlan Simulator — Trucking Domain (Tea & Jam)

Interactive visualizer for the **GraphPlan** algorithm from Automated Planning.  
Single‑file HTML app — no build step, no dependencies, works in any modern browser.

**Live demo:** https://22F3001706.github.io/graphplan-simulator/

---

## What it does

- Builds the planning graph **one layer at a time**:
  `P0 → A1 → P1 → A2 → P2`
- Each **Next** click adds **one applicable action** to the action layer.
- Once the last action of a layer is added, the next click creates the **next proposition layer all at once** (with persistence `[nop-i]` lines and add‑edges).
- Hover any node to isolate its edges; **click an action** to pin it and see its **mutex** actions and propositions.
- Built‑in **practice quizzes** below the graph with instant feedback and explanations.

---

## The problem

**Trucking domain** — cargo transport and refueling. Actions are instantaneous.

### Start state (`P0`)
