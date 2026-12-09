# Changelog

## v0.2.0 — 2026-12-08

Expanded modular package ready for practical use.

### Added
- Compact inventory tracking as a separate `[INV:]` line (does not bloat the main status footer)
- Combat Flow entry (keyed): player-only dice, outcome tiers, footer only on significant change or combat end
- Stat Growth & Decay entry (keyed): XP from successful risky actions, +1 stat at 10 XP, decay only from permanent events
- Era Template entry (keyed, disabled by default)
- Multi-Body Mechanics and Deployable Protocol as disabled-by-default optional entries

### Changed
- Writing Quality expanded with concrete hard rules (physical continuity, knowledge, prose, scene anatomy)
- Casting Rules expanded with Core Cast criteria and anti-bloat limits
- Resource & Condition expanded with ladder, spend guidelines, and recovery costs
- Character Sheet immutability strengthened: permanent changes that appear in a footer must be preserved on reconstruction
- User agency exception: model may supply dialogue only when the player states intent without exact words, and must match the locked sheet

### Notes
- All optional systems (Multi-Body, Deployable, Era) ship disabled in the SillyTavern package.
- Setting-agnostic. No third-party IP.

## v0.1.0 — 2026-11-21

Initial product-oriented baseline.

### Included
- Core systems (orchestrator, session/recovery, casting, resource/condition, multi-body, deployable, combat, growth, era template)
- Writing Quality Hard Rules layer
- Templates: gated character creation, state footer examples, blank setting stub
- Documentation: design principles, technical systems, case study, prompt samples
- SillyTavern World Info package (`packages/sillytavern/longform-rpg-core.json`) + INSTALL guide
- Top-level QUICKSTART
- Minimal example setting (`examples/minimal_port_city/`)
- LICENSE (personal use permitted; commercial use requires separate license)

### Notes
- Setting-agnostic. No third-party IP.
- Optional modules (Multi-Body, Deployable) ship disabled in the lorebook by default.
