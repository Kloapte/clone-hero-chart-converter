# Ergonomic model

Status: design proposal for PoC 2. Costs, allowed shapes and difficulty profiles still require agreement and playtesting.

See the [PoC 2 plan](POC_2_PLAN.md) for the order in which the model will be designed, implemented and evaluated.

## Physical layout

The six-fret controller has three columns and two rows. A natural starting hand position uses the index, middle and ring fingers on columns 1, 2 and 3. Each finger can press a white or black button, or both for a barre. Different hand techniques and player preferences should be considered when evaluating difficult shapes.

```text
Black:  B1  B2  B3
White:  W1  W2  W3
```

In PoC 1, the fixed five-fret mapping split the single row of original colors across both rows of the GHL controller. For example, a Yellow–Blue run became W3–B2, requiring movement between both columns and rows. Rapid transitions of this kind are a plausible source of the difficulties encountered in gameplay. The player has yet to identify specific troublesome ticks or riffs.

## Step 1: Single-note transitions

Status: initial classification for player review. Relative difficulty, directionality and timing sensitivity are provisional.

### Hand position

Begin with a three-finger model for the six physical buttons. Each finger is positioned at one column and can press either button in that column.

| Finger | Column | Buttons |
|---|---|---|
| Index | 1 | B1, W1 |
| Middle | 2 | B2, W2 |
| Ring | 3 | B3, W3 |

This is an assumed starting position. A movement between two columns can involve different fingers already positioned at their respective columns. Its cost should reflect the actual effort of switching fingers and the surrounding pattern. Hand shifts and other fingering techniques can be added if needed after reviewing the player's approach.

### Movement categories

The six buttons produce 36 ordered fret-to-fret pairs, including a fret followed by itself. Group them into the following categories for an initial review.

| Category | Examples | Ordered pairs | Initial effort hypothesis |
|---|---|---:|---|
| Same button | W1 → W1 | 6 | Minimal fret movement |
| Adjacent columns, same row | W1 → W2, B3 → B2 | 8 | Low |
| Nonadjacent columns, same row | W1 → W3, B3 → B1 | 4 | Low to medium |
| Same column, opposite row | W1 → B1, B3 → W3 | 6 | Medium |
| Adjacent columns, opposite row | W2 → B3, B1 → W2 | 8 | Medium to high |
| Nonadjacent columns, opposite row | W1 → B3, B3 → W1 | 4 | Medium to high |

A same-column row change makes one finger switch between its two buttons. An opposite-row transition between columns can be performed by separate fingers. Which is easier is an important question for player review, especially during fast repeated transitions. The model should support different costs for white-to-black and black-to-white if these feel different.

A repeat of the same fret has little finger movement, although a repeated strum or forced HOPO may still be demanding. Preserve the original playing technique and pattern identity.

Open notes add transitions from a fretted note to an open, from an open to a fret and between consecutive opens. Treat releases and subsequent presses as their own movement categories, especially when an open interrupts a fast run.

### Timing and short sequences

Evaluate each transition in the context of the elapsed time between onsets. As an initial practice comparison, try each pattern at slow, medium and fast speeds, or use approximately 400, 200 and 100 milliseconds between consecutive notes. These intervals are illustrative testing points.

| Pattern | What it evaluates |
|---|---|
| W1 W2 W1 W2 | Adjacent finger alternation on a single row |
| B1 B2 B3 B2 B1 | Same-row ascending and descending movement |
| W1 W3 W1 W3 | Alternation between outer fingers |
| W1 B1 W1 B1 | Quick row changes using one finger |
| W1 B2 W1 B2 | Row changes using two adjacent fingers |
| W1 B3 W1 B3 | Row changes between outer fingers |
| W1 W2 W3 B3 B2 B1 | Row change at a direction reversal |
| W1 Open B1 Open | Releasing and reapplying a fret across rows |

The relative difficulty of an isolated transition can differ from a repeated alternation. Record both where they feel different. Longer sequences will be considered explicitly during Step 5.

### Initial decisions to make with the player

1. Does the index–middle–ring hand position reflect how you normally play?
2. Are same-row transitions generally comfortable, including W1 ↔ W3?
3. Which feels easier at speed, alternating rows within one column (W1 ↔ B1) or using fingers on different columns (W1 ↔ B2)?
4. Do white-to-black movements feel different from black-to-white movements?
5. Are diagonal transitions especially awkward when alternating repeatedly, and does the distance between columns affect that?
6. Are open notes usually relaxing for the hand, or can releasing and reapplying a fret make a fast passage more difficult?

### Proposed output of Step 1

After review, document relative transition costs, any direction-specific differences and the effect of repetition or faster tempos. These can be represented as a six-by-six cost matrix with additional open-note entries once preferences are established. Numerical weights remain to be set in Step 6.

The initial hypotheses above have yet to be confirmed through player feedback.

## Candidate shapes

Model each playable onset as a target fret set. Single notes have six candidate buttons, two-note chords have up to 15 distinct button pairs, and larger chords use combinations of the same size. Open notes have one candidate. A shape is valid only if it can be held by the chosen finger model and is compatible with active sustains. Explore native GHL charting constraints and distinguish physically attainable shapes from shapes appropriate at a particular difficulty.

Examples to evaluate:

| Shape or movement | Initial hypothesis |
|---|---|
| W1 → W2 → W3 | Comfortable same-row run |
| B1 → B2 → B3 | Comfortable same-row run |
| W1 → B1 | Finger moves between rows in the same column |
| W2 → B3 | Diagonal transition with row and column changes |
| W2 + B2 | Single-column barre |
| W1 + B3 | Mixed-row chord across two columns |
| W1 + W2 → B1 + B2 | Simultaneous row changes |

These are qualitative starting points. Measure the actual player experience before treating them as established rankings.

## Proposed cost model

For each note group, generate valid candidate target shapes. Score them in the context of the previous shapes, original fret patterns, time available and active sustains. A candidate sequence with lower total cost is preferred.

```text
total cost = shape cost
           + transition cost
           + pattern consistency cost
           + difficulty cost
```

| Cost component | Proposed behavior |
|---|---|
| Shape | Penalize uncomfortable finger configurations and overly demanding chords |
| Row change | Penalize rapid white-to-black or black-to-white movement, particularly for the same finger |
| Column movement | Account for finger movement and changes in chord span |
| Diagonal transition | Penalize simultaneous changes in row and column when time is limited |
| Barre transition | Account for the effort of forming and releasing barres |
| Timing | Scale movement cost using real elapsed time from the tempo map |
| Pattern consistency | Prefer equivalent shapes and motions for recurring riffs, trills and chord patterns |
| Difficulty | Adjust the strength of ergonomic penalties and the acceptable complexity |

Timing should account for tempo. Two events separated by the same MIDI tick interval can allow different movement times during different tempo sections.

Sustain feasibility and preservation requirements are hard constraints. Keep source onset and end ticks and reject any candidate sequence that cannot represent them without ambiguous overlapping target note events or incompatible finger positions. If no valid solution exists, report the conflict for review.

## Pattern preservation

The target chart should retain a recognizable relationship to the original music. A repetitive original sequence should generally produce a repetitive target sequence. When mapping a rising or falling run, prefer a coherent directional motion when achievable. Avoid collapsing genuinely different source notes into identical repeated target shapes without considering the impact on musical intent and HOPO mechanics.

Repeated patterns may be detected by the relative source fret intervals, onset spacing, chord membership and technique. Long recurring sections may need a broader phrase-level comparison than a local transition scorer can provide.

## Difficulty profiles (proposed)

| Difficulty | Intended conversion emphasis |
|---|---|
| Easy | Stable hand position, few disruptive transitions |
| Medium | Introduce controlled row changes and straightforward chord shapes |
| Hard | Allow more mixed-row variation and barres where comfortable |
| Expert | Greater shape variety and technical transitions while retaining playable timing |

All source difficulty tracks retain their original notes and durations. Difficulty profiles affect shape choice and movement cost.

## Optimization approach

Dynamic programming is a candidate for finding a minimum-cost sequence when costs depend on adjacent target shapes and a bounded state. Include active sustains and sufficient local history in the state. If long-range riff consistency creates additional dependencies, consider phrase-level constraints or a bounded search.

Use deterministic tie-breaking so identical input and settings produce identical output. Keep the fixed baseline available for comparison. Record the chosen algorithm, weights, validation results and player feedback in the PoC 2 report.

## Decisions to review before PoC 2

- Which single-note and chord transitions are comfortable on the player's actual guitar?
- Which mixed-row and barre shapes belong at each difficulty?
- How strongly should the cost of movement increase as the available time decreases?
- When should repeated riffs use the same mapping across separate song sections?
- What should happen when a source pattern cannot fit a physically comfortable six-fret sequence without changing the original note structure?
- What practical improvement in playtest accuracy and reported comfort is sufficient to move toward the Java application?
