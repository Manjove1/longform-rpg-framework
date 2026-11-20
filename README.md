# Longform RPG Framework

**Generic modular long-form AI Dungeon Master / RPG system**

Orchestrator pattern • State recovery (ReZero) • Gated multi-step processes • Casting & anti-bloat rules • Multi-body mechanics • Deployable units protocol

Fully IP-clean abstraction of production-tested prompt architecture for reliable long-session AI roleplay.

---

## Status

**Phase 1 complete** — Repository structure established.  
Core systems and documentation are currently placeholders awaiting abstraction from the original architecture.

## Planned Structure

```
longform-rpg-framework/
├── docs/                 # Case study, technical systems, samples, design principles
├── core-systems/         # Orchestrator + modular mechanical scripts
├── templates/            # Gated character creation, state footer examples, blank setting
├── packages/sillytavern/ # Ready-to-import World Info / lorebook
└── scripts/              # Build tools
```

## Design Goals

- Keep long-form AI roleplay coherent after heavy summarization and context pressure
- Enforce sequential processes that models normally skip
- Provide self-healing mechanical state
- Support multi-body / deployable systems without identity collapse
- Remain setting-agnostic so any world can be dropped on top

## License

All Rights Reserved (for now).  
Commercial licensing will be defined once the system is product-ready.
