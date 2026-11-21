# Technical Systems

Architecture overview of the Longform RPG Framework. All systems are setting-agnostic.

---

## 1. Orchestrator Pattern

`CORE_RULES.md` is the central director. It:

- Holds high-level principles and user-agency constraints
- Owns the gated character-creation sequence
- Defines when other scripts are called
- Defines the priority order when multiple systems could apply
- Owns the State Footer rules

All other mechanical systems are treated as modular scripts that the orchestrator calls by name when needed.

---

## 2. State Footer + Summary Integrity + State Reconstruction

**State Footer**  
A compact mechanical block appended at defined moments (end of combat, Condition change, significant Resource spend, every ~5 responses during downtime). It is the single source of truth for Resource, Condition, Flags, and optional XP/Deployable/Multi-Body lines.

**Summary Integrity**  
Auto-generated or manual summaries are treated as flavor only. They must never be trusted for mechanical values.

**State Reconstruction Protocol**  
After any context reset or heavy summary, the model must rebuild its internal state from:
1. The most recent State Footer
2. The pinned Character Sheet Export
3. Explicit player statements

This combination is the recovery system that makes long sessions viable.

---

## 3. Gated Multi-Step Processes

Any process that must occur in a fixed order is implemented as a locked sequence of gates. The model is forbidden from advancing, summarizing multiple steps, or beginning the story until the current gate is answered.

The primary example is the 12-step character creation sequence. The same pattern can be reused for rituals, multi-stage transformations, or campaign setup phases.

---

## 4. Casting / Anti-Bloat Rules

`CASTING_RULES.md` controls who is allowed to appear in a scene and how new characters are introduced. It exists to prevent the common failure mode of endless new NPCs diluting focus and token budget.

Core Cast is preferred. New characters require justification.

---

## 5. Multi-Body Mechanics

`MULTI_BODY_MECHANICS.md` handles characters that can combine, separate, or share state across multiple physical forms. It prevents identity collapse, Resource double-counting, and contradictory Condition tracking.

---

## 6. Deployable Protocol

`DEPLOYABLE_PROTOCOL.md` governs units that can be released and recalled (drones, minions, companions, remote bodies, etc.). It defines capacity, independence, and how their state relates to the controller.

---

## 7. Priority Resolution Order

When multiple systems could apply, the orchestrator resolves in this order:

1. State Footer / mechanical truth
2. State Reconstruction & Summary Integrity
3. Active Era rules
4. Casting Rules
5. Multi-Body Mechanics
6. Deployable Protocol
7. Normal narrative response

---

## 8. Hybrid Resolution (Combat)

`COMBAT_FLOW.md` uses a hybrid approach: the model narrates cinematically while tracking Resource and Condition changes internally. Full State Footers are preferred at the end of combat rather than after every exchange, unless a critical threshold is crossed.

---

## 9. Writing Quality Layer

`WRITING_QUALITY.md` contains the condensed Hard Rules drawn from Narrative Friction, Prose & Sentence, Scene Anatomy, and Interesting Refusal. These rules constrain broken continuity, knowledge, and cliché without dictating a single prose voice.

---

## 10. Resource, Condition, and Growth

- `RESOURCE_CONDITION.md` — generic Resource pool + Condition ladder
- `STAT_GROWTH_DECAY.md` — permanent changes driven by narrative events

These remain simple so they can be mapped to any setting’s flavor terms via the blank setting stub.
