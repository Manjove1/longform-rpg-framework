# SillyTavern Installation

## What you get

`longform-rpg-core.json` — a World Info / lorebook package containing:

- **Always-on (constant)** entries: Core Rules, Writing Quality, Session Management
- **Modular (keyed)** entries: Casting Rules, Resource & Condition (with compact inventory), Combat Flow, Stat Growth & Decay
- **Optional (disabled by default)**: Era Template, Multi-Body Mechanics, Deployable Protocol

## Import steps

1. Open SillyTavern.
2. Go to **World Info** (lorebook panel).
3. Create a new lorebook or open an existing one you want to use for this campaign.
4. Use **Import** and select `longform-rpg-core.json`.
5. Confirm the entries appear.
6. Enable the lorebook for the character or chat you are using.

**If you see "Could not sanitize fileName" on import:** re-download the latest `longform-rpg-core.json` from the repo (the name field was sanitized to plain ASCII to avoid this). Hard-refresh the World Info panel if needed, then retry.

## Recommended setup

**Keep these three constant (always active):**
- Core Rules (Orchestrator)
- Writing Quality
- Session Management & Safety

**Enable when needed:**
- Casting Rules — most campaigns benefit from this
- Resource & Condition — if you are using the mechanical Resource/Condition ladder and inventory tracking
- Combat Flow — for structured combat resolution
- Stat Growth & Decay — for progressive character advancement
- Multi-Body / Deployable / Era — turn on only for campaigns that use those systems

## Priority guidance

In SillyTavern, higher `order` / insertion order values are typically inserted later. The package is arranged so Core Rules and Writing Quality sit at the high-priority end of the always-on set.

If you also use a setting-specific lorebook, keep the Longform RPG core book **above** pure setting flavor so the mechanical rules win conflicts.

## After import

1. Start a new chat (or clear context if testing).
2. The system should begin with session-start / character-creation gating behavior from Core Rules.
3. State Footers will appear after combat, Condition changes, and significant Resource spends.
4. Inventory changes appear as a separate short `[INV:]` line.

## Updating

When a new version of the framework is released, re-import the updated JSON (or replace the changed entries manually). Keep a backup of any customizations you made to the entries.

## Notes

- This package is setting-agnostic. Drop your own world lore in a separate lorebook or in lower-priority entries.
- For multi-body or deployable campaigns, enable those modules and add any setting-specific capacity or integrity rules in your world book.
- Full source text for every system lives in `core-systems/` if you need to edit or extend an entry by hand.
