# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`772b012`](https://github.com/JinnZ2/earth-systems-physics/commit/772b012273e5f1837795d0c24d2ed05fa7fae8f2), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

Both hold relations that act on each other at the same time. This repo has the planet's: fields, air, water, rock and life, each changing the others. Rosetta has the kinds of relation those are made of, so that a loop found in the ocean can be compared with one found in a cell.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| the equations and their coupling | the `layer_*` files and `CASCADE_MAP` in `cascade_engine.py` | `bridges/thermodynamic-validation-bridge.json` and `bridges/taf-wiring-bridge.json` | one way, by copied file (`atlas/remote/esp/`). OBSERVED |
| feedback loops | `KNOWN_LOOPS` in `cascade_engine.py` | used as the reference list of which loops exist | one way, by description. OBSERVED |
| where an equation stops being valid | `assumption_validator/` | `scope`, in `src/rosetta_shape_core/entry.py` | no. PROPOSED |

## EXPLANATION GAP?

Rosetta's bridge calls this repo a "7-layer constraint pyramid" and gives each layer one shape. A pyramid runs one way, from the bottom up. The code here also runs downward and in loops: of 26 coupled layer pairs in `CASCADE_MAP`, 7 run from a higher layer to a lower one (4 to 2, 4 to 3, 5 to 0, 5 to 1, 5 to 3, 6 to 3, 6 to 4). The switches also read small: a coupling is on or off (`active` in `cascade_engine.py`, line 777 on).

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `README.md:10` | [`6a46a755`](https://github.com/JinnZ2/earth-systems-physics/commit/6a46a755), 2026-03-21 | `A coupled differential equation framework mapping all known Earth physics` |
| `CLAUDE.md:76` | [`558b51a1`](https://github.com/JinnZ2/earth-systems-physics/commit/558b51a1), 2026-03-27 | `Layer 0 ←→ Layer 0b ←→ Layer 5  (bidirectional magnomechanical coupling)` |
| `cascade_engine.py:1678` | [`6c1170f3`](https://github.com/JinnZ2/earth-systems-physics/commit/6c1170f3), 2026-05-02 | `Time-series cascade. Loops over t_years to build a Δω(t) history,` |

## What does not line up today

- Rosetta's bridge counts 7 layers and 8 loops. This repo now has more layers, and 10 entries in `KNOWN_LOOPS`. OBSERVED.
- Only one channel here steps through time (the last trace above). The rest work out one pass. OBSERVED.

Nothing above was corrected in either repo.

## Open (VOID)

- All layers stepped through time together, so that a loop can change its own strength.
- How Rosetta would hold a coupling whose direction changes.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.
