# Longform RPG Framework

A modular system for long-form AI roleplay.

It keeps mechanical state recoverable after summaries, stops models from skipping multi-step processes, and constrains the most common continuity and prose failures without locking the writing into a single voice.

**Status:** Core systems, Writing Quality, Templates, Documentation, and a draft SillyTavern package are in place. Remaining work for product readiness: quickstart polish, one filled example setting, versioning, and commercial terms.

## Structure

```
longform-rpg-framework/
├── docs/                 # Design principles, technical systems, case study, prompt samples
├── core-systems/         # Orchestrator + modular scripts + Writing Quality
├── templates/            # Gated character creation, state footer examples, blank setting
├── packages/sillytavern/ # Importable World Info + INSTALL guide
└── scripts/              # Build tools
```

## Quick start (SillyTavern)

1. Open `packages/sillytavern/INSTALL.md`
2. Import `longform-rpg-core.json` into World Info
3. Keep Core Rules, Writing Quality, and Session Management constant
4. Enable modular entries as needed for your campaign

## Design Goals

- Keep long sessions coherent after heavy summarization
- Stop models from skipping required multi-step processes
- Make mechanical state self-healing instead of hoping the model remembers
- Support multi-body and deployable systems without identity collapse
- Improve prose quality through a small set of Hard Rules
- Stay setting-agnostic so any world can sit on top

## License

All Rights Reserved (for now).  
Commercial licensing will be defined once the system is product-ready.
