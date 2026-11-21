# Design Principles

These principles exist because the same failures keep appearing in long-form AI roleplay.

---

## 1. Assume Degradation, Design Recovery

Context windows fill. Summaries compress. Models forget or invent mechanical state.

The system does not assume perfect memory. It assumes degradation will happen and provides recovery paths:

- State Footer as the single source of mechanical truth
- State Reconstruction Protocol after any summary or context reset
- Character Sheet Export as a pinned reference

Prevention is useful. Recovery is required.

---

## 2. Centralize Fragile Sequential Processes

Models skip steps. They collapse multi-step processes into one response when given the chance.

Any process that must happen in a fixed order (character creation, certain rituals, multi-stage transformations) is treated as a gated sequence. The orchestrator does not advance until the current gate is answered.

---

## 3. Separate Stable Systems into Modular Scripts

Core Rules act as the director. Everything else is a modular script called only when needed.

This keeps the always-on token cost down, makes individual systems easier to change, and lets you enable or disable systems per campaign.

---

## 4. Prefer Self-Healing Over Perfect Prevention

You cannot prevent every form of drift. You can make drift visible and correctable.

The State Footer is the main self-healing tool. After any uncertainty, the model reconciles against the most recent footer instead of its internal guess or a summary.

---

## 5. Constrain Process, Not Voice

Hard Rules stop broken physics, broken knowledge, broken continuity, and broken promises.

They do not exist to flatten voice, suppress emotion, or force a single prose style. Strong models should still write with range. Weak models stay limited by their own ceiling; the rules mainly stop them from producing incoherent or formulaically broken output.

---

## 6. Close Real Gaps, Not Checklists

Every rule exists because a specific failure showed up in live play:

- State drift → State Footer + Reconstruction
- Process skipping → Gated sequences
- Cast bloat → Casting Rules
- Multi-body identity collapse → Multi-Body Mechanics
- Deployable chaos → Deployable Protocol
- Prose collapse into cliché → Writing Quality Hard Rules

If a rule does not close a real gap, it does not belong in the always-on layer.

---

## 7. Keep the Always-On Layer Lean

Token budget is a design constraint. The always-on package (Core Rules + Writing Quality + Session Management) stays in a practical range so the system remains usable on current models and can benefit from prompt caching.

Optional systems (Multi-Body, Deployable, Era rules) load only when relevant.
