# Core Systems

Modular mechanical and quality scripts for the **Longform RPG Framework**.

These scripts are designed for use in SillyTavern (and similar frontends) as Author’s Note entries, World Info / Lorebook entries, or ranked system prompts.

---

## Contents

| File | Purpose | Priority Recommendation |
|------|---------|-------------------------|
| `CORE_RULES.md` | Central orchestrator / director | Highest (load first) |
| `WRITING_QUALITY.md` | Condensed Hard Rules (Narrative Friction, Prose, Scene Anatomy, Interesting Refusal) | Highest (always-on quality layer) |
| `SESSION_MANAGEMENT_SAFETY.md` | State Reconstruction Protocol + Summary Integrity | High |
| `RESOURCE_CONDITION.md` | Resource tracking + Condition ladder | High |
| `STAT_GROWTH_DECAY.md` | Progression and permanent stat changes | High |
| `COMBAT_FLOW.md` | Hybrid resolution and tactical adjudication | High |
| `CASTING_RULES.md` | Character introduction, Core Cast, anti-bloat | High |
| `MULTI_BODY_MECHANICS.md` | Shared-state multi-body / gestalt systems | High (when relevant) |
| `DEPLOYABLE_PROTOCOL.md` | Deployable units, minions, drones, companions | High (when relevant) |
| `ERA_TEMPLATE.md` | Flexible campaign-era / setting-phase rules | Medium (when era active) |

---

## Priority Order (Target)

1. Core Rules (Orchestrator)
2. Writing Quality (Hard Rules)
3. Session Management & Safety
4. Active Era rules
5. Casting Rules
6. Multi-Body / Deployable (when relevant)
7. Combat / Resource / Growth systems
8. Setting lore & character entries

---

## Installation Notes

- Place `CORE_RULES.md` and `WRITING_QUALITY.md` in high-priority constant World Info or Author’s Note entries.
- Load the remaining systems as separate World Info entries or Author’s Notes below them.
- Use clear keys for conditional activation where possible (especially Era, Multi-Body, and Deployable).
- After any update to these scripts, rebuild the SillyTavern lorebook if you are using the packaged version.

---

## Status

All core systems and the condensed Writing Quality layer have been fully abstracted and are setting-agnostic.
