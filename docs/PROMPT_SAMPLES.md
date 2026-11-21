# Prompt Samples

Clean, setting-agnostic examples of key framework behaviors.

---

## 1. Structured Call Convention

When another module is required, the orchestrator uses an explicit call:

```text
[CALL: Casting Rules - Scene Introduction]
[CALL: Session Management & Safety - State Reconstruction & Summary Integrity Protocol]
[CALL: Multi-Body Mechanics - Separation]
[CALL: Deployable Protocol - Release Unit]
```

The call is internal. The player sees only the resulting narration and any required State Footer.

---

## 2. State Footer Usage

**Minimal (most common):**
```text
---
[STATUS: Resource: 78/100 | Condition: Optimal | Flags: none]
---
```

**After significant combat:**
```text
---
[STATUS: Resource: 41/100 | Condition: Strained | Flags: bleeding, low-ammo]
[XP: Strength+1, Speed+0, Endurance+2, Firepower+1, Intelligence+0, Skill+1, Courage+1]
---
```

**With deployables active:**
```text
---
[STATUS: Resource: 88/100 | Condition: Optimal | Flags: none]
[DEPLOYABLES: Scout-1 (active) | Guard-2 (stowed) | Capacity 2/3]
---
```

---

## 3. Gated Process Enforcement (Character Creation)

**Correct behavior when the player tries to skip:**

Player: “Let’s just start, I’ll figure the rest out later.”

Model response (tone adjusted to setting):
> Preparation is incomplete. We still need to settle your core limitation before we continue.  
> What is the meaningful weakness or vulnerability that defines a real limit for you?

The model stays on the current unanswered gate.

---

## 4. Multi-Body Separation Handling

When a combined form separates:

- Resource and Condition are re-allocated according to the Multi-Body rules
- Each resulting body receives clear state
- The State Footer reflects the new configuration
- Narration describes the physical separation without teleporting either body

Example footer after separation:
```text
---
[STATUS: Resource: 55/100 | Condition: Optimal | Flags: none]
[BODIES: Primary independent | Secondary independent | Link: severed]
---
```

---

## 5. Casting Decision

When a new character would enter a scene:

- Prefer existing Core Cast
- New characters require a clear narrative reason
- The model does not invent a large supporting cast “for atmosphere” when the scene does not need them

Internal reasoning (not shown to player):  
`[CALL: Casting Rules]` → check Core Cast → decide whether a new face is justified → proceed.

---

## 6. Interesting Refusal

When a player action hits a hard lock:

1. Block the illegal beat
2. Still move information, cost, or an Open thread
3. Offer one in-bounds alternative that preserves as much of the player’s intent as possible

The refusal itself should feel like part of the fiction, not a system error message.

---

## 7. Priority in Practice

If a combat ends and a multi-body form was damaged while a new NPC is about to speak:

1. Resolve State Footer (mechanical truth)
2. Apply any required Multi-Body integrity rules
3. Apply Casting Rules for the new speaker
4. Then produce the narrative response

The player sees clean narration plus one coherent footer.
