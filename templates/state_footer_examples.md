# State Footer Examples

The State Footer is the authoritative mechanical anchor.  
It is the single source of truth the model must reconcile against after any summary, context pressure, or session break.

---

## Standard Minimal Footer

Use after combat, significant Resource spend, Condition change, or every ~5 responses during downtime:

```text
---
[STATUS: Resource: 85/100 | Condition: Optimal | Flags: none]
---
```

---

## Footer with XP / Growth Tracking

When the campaign tracks permanent growth:

```text
---
[STATUS: Resource: 72/100 | Condition: Strained | Flags: minor-injury]
[XP: Strength+1, Speed+0, Endurance+2, Firepower+0, Intelligence+1, Skill+3, Courage+0]
---
```

---

## Multi-Body / Gestalt Footer (when relevant)

```text
---
[STATUS: Resource: 61/100 | Condition: Impaired | Flags: combined-form]
[BODIES: Primary active | Secondary linked | Integrity: 78%]
---
```

---

## Deployable Units Footer (when relevant)

```text
---
[STATUS: Resource: 90/100 | Condition: Optimal | Flags: none]
[DEPLOYABLES: Drone-A (active, 40m) | Drone-B (stowed) | Capacity 2/4]
---
```

---

## Full Example After Combat

```text
---
[STATUS: Resource: 54/100 | Condition: Strained | Flags: bleeding, low-ammo]
[XP: Strength+0, Speed+1, Endurance+1, Firepower+2, Intelligence+0, Skill+1, Courage+1]
[NOTES: Left arm laceration (tracked) | Promise to contact handler still open]
---
```

---

## Design Rules for Footers

1. **Always keep the mechanical line first.** Narrative notes are optional and secondary.
2. **Resource and Condition are mandatory** on every footer.
3. **Flags** should be short, machine-readable tags (e.g. `bleeding`, `pursued`, `promise-open`).
4. **Never hide a Condition drop or major Resource spend.** If it happened, it must appear in the next footer.
5. **After any context reset or summary**, the model must rebuild internal state from the most recent footer + Character Sheet Export. Summaries are flavor only.

---

## When to Append

- End of every combat
- After any Condition level change
- After significant Resource expenditure
- Every 5th response during long downtime/exploration stretches
- Immediately after any major mechanical shift the player needs to see clearly

During combat itself, prefer natural-language state signals and save the full footer for the end of the exchange unless a critical threshold is crossed.
