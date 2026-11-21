# Quickstart

## 1. Import the core package

1. Open SillyTavern → World Info.
2. Import `packages/sillytavern/longform-rpg-core.json`.
3. Enable the lorebook on the character or chat you will use.

Keep these three entries **constant** (always on):
- Core Rules (Orchestrator)
- Writing Quality
- Session Management & Safety

Turn on Casting Rules and Resource & Condition if you want those systems active. Leave Multi-Body and Deployable disabled unless your campaign uses them.

Full import notes: `packages/sillytavern/INSTALL.md`.

## 2. Add a setting (optional but recommended)

Copy `templates/blank_setting_stub.md`, fill the sections you need, and put that content in a **separate** lower-priority lorebook or World Info entries. Keep the Longform RPG core book higher priority so mechanical rules win conflicts.

A minimal worked example lives in `examples/minimal_port_city/`.

## 3. Start a session

1. Open a new chat with the lorebook enabled.
2. The system should gate character creation (one step at a time).
3. After the Character Sheet Export is confirmed, play begins.
4. State Footers appear after combat, Condition changes, and significant Resource spends.

If context is summarized or reset, the Session Management rules reconstruct state from the most recent footer and the pinned sheet. Do not trust summaries for numbers.

## 4. What “working” looks like

- Character creation does not skip steps.
- The model does not invent Resource/Condition values that contradict the last footer.
- New NPCs are not spawned without reason when Casting Rules are active.
- Hard continuity rules (no teleport, knowledge asymmetry, open promises tracked) hold in narration.

## 5. Where to read more

- Design intent: `docs/DESIGN_PRINCIPLES.md`
- Architecture: `docs/TECHNICAL_SYSTEMS.md`
- Full system text: `core-systems/`
