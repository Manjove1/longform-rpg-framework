# Core Systems

Modular mechanical scripts for the **Longform RPG Framework**.

These scripts are designed for use in SillyTavern (and similar frontends) as Author’s Note entries, World Info / Lorebook entries, or ranked system prompts.

---

## Contents

| File | Purpose | Priority Recommendation |
|------|---------|-------------------------|
| `CORE_RULES.md` | Central orchestrator / director | Highest (load first) |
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
2. Session Management & Safety
3. Active Era rules
4. Casting Rules
5. Multi-Body / Deployable (when relevant)
6. Combat / Resource / Growth systems
7. Setting lore & character entries

---

## Installation Notes

- Place `CORE_RULES.md` in an Author’s Note or high-priority constant World Info entry.
- Load the remaining systems as separate World Info entries or Author’s Notes below Core Rules.
- Use clear keys for conditional activation where possible (especially Era, Multi-Body, and Deployable).
- After any update to these scripts, rebuild the SillyTavern lorebook if you are using the packaged version.

---

## Status

All core systems have been fully abstracted and are setting-agnostic.
