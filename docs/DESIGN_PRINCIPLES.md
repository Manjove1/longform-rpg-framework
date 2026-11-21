# Design Principles

The Longform RPG Framework is built around a small set of non-negotiable engineering principles. These principles exist because large language models reliably fail in specific, repeatable ways during long-form roleplay.

---

## 1. Assume Degradation, Design Recovery

Context windows fill. Summaries compress. Models forget or invent mechanical state.

The system does **not** assume perfect memory. Instead it assumes degradation is inevitable and provides explicit recovery paths:

- State Footer as the single source of mechanical truth
- State Reconstruction Protocol after any summary or context reset
- Character Sheet Export as a pinned reference

Prevention is good. Recovery is mandatory.

---

## 2. Centralize Fragile Sequential Processes

Models skip steps. They collapse multi-step processes into a single response when given the chance.

Any process that must happen in a fixed order (character creation, certain rituals, multi-stage transformations, etc.) is treated as a **gated sequence**. The orchestrator refuses to advance until the current gate is answered.

---

## 3. Separate Stable Systems into Modular Scripts

Core Rules act as the director. Everything else is a modular script that is called when needed.

Benefits:
- Lower always-on token cost
- Easier iteration on individual systems
- Clear priority order when multiple systems could apply
- Ability to enable or disable systems per campaign

---

## 4. Prefer Self-Healing Over Perfect Prevention

It is impossible to prevent every form of drift. It is possible to make drift visible and correctable.

The State Footer is the primary self-healing mechanism. After any uncertainty, the model is required to reconcile against the most recent footer rather than against its internal guess or a summary.

---

## 5. Constrain Process, Not Cinematic or Emotional Writing

Hard Rules exist to stop broken physics, broken knowledge, broken continuity, and broken promises.

They do **not** exist to flatten voice, suppress emotion, or force a single prose style. Strong models should still produce varied, high-quality narrative. Weak models will remain limited by their own ceiling; the rules mainly stop them from producing incoherent or formulaically broken output.

---

## 6. Close Operational Gaps Rather Than Checklist Completion

Every rule in the framework exists because a specific failure mode was observed in production use.

- State drift → State Footer + Reconstruction
- Process skipping → Gated sequences
- Cast bloat → Casting Rules
- Multi-body identity collapse → Multi-Body Mechanics
- Deployable chaos → Deployable Protocol
- Prose collapse into cliché → Writing Quality Hard Rules

If a rule does not close a real operational gap, it does not belong in the always-on layer.

---

## 7. Keep the Always-On Layer Lean

Token budget is a design constraint. The always-on package (Core Rules + Writing Quality + Session Management) is deliberately kept in a practical range so the framework remains usable on current models and benefits from prompt caching.

Optional systems (Multi-Body, Deployable, Era-specific rules) load only when relevant.
