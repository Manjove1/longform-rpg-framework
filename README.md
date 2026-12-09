# Longform RPG Framework

**v0.2.0**

A modular system for long-form AI roleplay.

It keeps mechanical state recoverable after summaries, stops models from skipping multi-step processes, and constrains the most common continuity and prose failures without locking the writing into a single voice.

**Status:** v0.2.0 — expanded modular package with inventory, combat flow, growth, and optional multi-body/deployable systems. Core systems, quality layer, templates, docs, SillyTavern package, quickstart, example setting, changelog, and license terms are in place.

## Quick start

See **[QUICKSTART.md](QUICKSTART.md)**.

SillyTavern: import `packages/sillytavern/longform-rpg-core.json` and follow `packages/sillytavern/INSTALL.md`.

## Structure

```
longform-rpg-framework/
├── QUICKSTART.md
├── CHANGELOG.md
├── LICENSE
├── docs/
├── core-systems/
├── templates/
├── packages/sillytavern/
├── examples/minimal_port_city/
└── scripts/
```

## Design Goals

- Keep long sessions coherent after heavy summarization
- Stop models from skipping required multi-step processes
- Make mechanical state self-healing instead of hoping the model remembers
- Support multi-body and deployable systems without identity collapse
- Improve prose quality through a small set of Hard Rules
- Stay setting-agnostic so any world can sit on top

## License

Personal, non-commercial use is permitted.  
Commercial use requires a separate written license. See `LICENSE`.
