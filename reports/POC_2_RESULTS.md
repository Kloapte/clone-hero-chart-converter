# PoC 2 results

Status: planned. No conversion or playtest has been performed yet.

## Objective

Improve the playability of the generated six-fret chart using a context-aware conversion strategy, keeping the preservation properties confirmed by PoC 1.

## Experiment

- Source: *On the Road Again (Live)*.
- Baseline: the five-button fixed mapping from PoC 1.
- Proposed strategy: optimize fret shapes and transitions using the agreed [ergonomic model](../docs/ERGONOMIC_MODEL.md).
- Output: a six-fret song copy for all four difficulties and a comparison with the baseline.

## Design progress

The [PoC 2 plan](../docs/POC_2_PLAN.md) establishes the design sequence. [Step 1, single-note transitions](../docs/ERGONOMIC_MODEL.md#step-1-single-note-transitions), has been drafted and awaits player feedback. Chord shapes, chord transitions, sustain feasibility and sequence-level rules are still to be designed.

## Results to record

| Metric | PoC 1 | PoC 2 |
|---|---|---|
| Structural checks | Passed for this song | Pending |
| Easy / Medium / Hard / Expert fret notes | 220 / 327 / 525 / 685 | Pending |
| Hard playtest score | 74% | Pending |
| Timing feedback | Good | Pending |
| Difficult transitions | Reported by player | Pending |
| All six buttons available to strategy | B1 unused | Pending |

Record actual algorithm parameters, difficulty profiles, conversion output, structural results, transition statistics, playtest settings, problematic sections and player feedback here when available.

## Evaluation

Compare the converted chart directly with PoC 1 on the same guitar and song. The structural checks in the [test strategy](../docs/TEST_STRATEGY.md) should continue to pass. Use gameplay accuracy and qualitative comfort to decide whether to refine the prototype or move toward the Java implementation.
