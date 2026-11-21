# Longform RPG Framework

A modular system for long-form AI roleplay.

It keeps mechanical state recoverable after summaries, stops models from skipping multi-step processes, and constrains the most common continuity and prose failures without locking the writing into a single voice.

**Status:** Core systems, Writing Quality, Templates, and Documentation are complete. SillyTavern packaging is the remaining major piece.

## Structure

```
longform-rpg-framework/
├── docs/                 # Design principles, technical systems, case study, prompt samples
├── core-systems/         # Orchestrator + modular scripts + Writing Quality
├── templates/            # Gated character creation, state footer examples, blank setting
├── packages/sillytavern/ # Ready-to-import World Info / lorebook
└── scripts/              # Build tools
```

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
