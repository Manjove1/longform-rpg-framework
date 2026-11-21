# Case Study: Building a Long-Form AI RPG System

This document records the problem space, architectural decisions, and lessons that produced the Longform RPG Framework. All setting-specific references have been removed.

---

## The Problem Space

Long-form AI roleplay reliably fails in a small number of ways:

**State Drift**  
After enough turns or an aggressive summary, Resource, Condition, injuries, and open promises diverge from what the player last saw. The model begins inventing or forgetting mechanical state.

**Process Skipping**  
When given a multi-step procedure (character creation, multi-stage transformations, etc.), models collapse the steps into a single response or jump to the end.

**Cast Bloat**  
New NPCs are introduced freely. Focus dilutes, token cost rises, and earlier characters are forgotten or inconsistently characterized.

**Multi-Body / Deployable Collapse**  
Characters that can split, combine, or control remote units quickly produce contradictory state (double Resource spends, unclear who is injured, identity bleed).

**Prose Degradation**  
Under pressure, output falls into common AI formula phrases, contradictory body states, knowledge the character should not have, and silent drops of on-page promises.

**Token Pressure**  
Attempting to solve the above by loading ever more rules into the always-on context makes the system expensive and still fails once history grows.

---

## Architectural Response

### 1. Orchestrator + Modular Scripts
A single Core Rules document acts as director. All other systems are modular and called only when needed. This keeps the always-on token cost manageable and makes individual systems easier to iterate.

### 2. State Footer as Single Source of Truth
A compact mechanical footer is appended at defined moments. After any uncertainty, the model must reconcile against the most recent footer rather than against memory or summaries.

### 3. State Reconstruction Protocol
After context resets or heavy summarization, the model is required to rebuild state from the footer + pinned character sheet. Summaries are treated as flavor only.

### 4. Gated Sequences
Fragile multi-step processes are implemented as locked gates. The model may not advance until the current gate is answered.

### 5. Explicit Casting Rules
Who may appear in a scene is governed by rules that prefer a Core Cast and require justification for new characters.

### 6. Dedicated Multi-Body and Deployable Systems
Shared-state and remote-unit problems receive their own focused rule modules instead of being left to general narration.

### 7. Condensed Writing Quality Layer
Hard Rules targeting the most common prose and continuity failures are kept always-on but deliberately lean. Soft stylistic preferences are left out of the mandatory layer.

---

## Iteration Pattern

Each major system was added only after a concrete failure mode was observed in live play:

- Drift observed → State Footer introduced
- Summaries still corrupting numbers → Summary Integrity + Reconstruction Protocol
- Character creation still being skipped → Gated sequence with internal checkpoint language
- Too many new faces → Casting Rules
- Combined forms breaking state → Multi-Body Mechanics
- Remote units creating chaos → Deployable Protocol
- Prose collapsing into cliché and contradiction → Writing Quality Hard Rules

The framework is therefore the accumulated answer to real operational failures rather than a theoretical completeness checklist.

---

## Results and Lessons

- Self-healing (footer + reconstruction) is more reliable than trying to prevent all drift.
- Gating works when the refusal language is clear and the model is forced to stay on the current step.
- Modular loading is essential for token discipline.
- Hard Rules that target specific broken patterns improve output quality without forcing a single voice.
- Weaker models remain limited by their own ceiling; the rules mainly stop them from producing incoherent or formulaically broken text.
- The always-on layer must stay lean enough to be practical on current models and to benefit from prompt caching.

---

## What This Framework Is Not

- It is not a complete game system with its own setting.
- It is not a replacement for strong models or good player direction.
- It is not a guarantee of literary quality on weak models.

It is a production-tested architecture for keeping long-form AI roleplay coherent, recoverable, and mechanically honest.
