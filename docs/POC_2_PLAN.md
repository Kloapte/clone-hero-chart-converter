# PoC 2 design and implementation plan

Status: ergonomic design in progress. Step 1 is ready for discussion.

## Objective

Use the same five-fret source song and preservation requirements as PoC 1. Improve the six-fret chart by optimizing sequences of fret shapes in the context of neighboring notes, available time and difficulty.

For example, the fixed mapping of a repeating Yellow–Blue riff can be replaced by a same-row alternation when the surrounding notes make that shape appropriate.

| Five-fret source | Yellow | Blue | Yellow | Blue |
|---|---|---|---|---|
| PoC 1 | W3 | B2 | W3 | B2 |
| Possible PoC 2 | W2 | W3 | W2 | W3 |

This is an illustrative sequence. The actual choice will depend on the complete passage and agreed ergonomic rules.

## Design sequence

| Step | Topic | Expected outcome | Status |
|---|---|---|---|
| 1 | Individual notes and finger movements | A classification of single-note transitions and their relative effort | Drafted for player review |
| 2 | Chord shapes | Identify comfortable, demanding and infeasible fret combinations, including barres | Planned |
| 3 | Chord transitions | Determine the effort of holding, releasing and changing fingers between chords and single notes | Planned |
| 4 | Sustains and hand state | Model held notes, release timing, compatible fingering and overlapping notes | Planned |
| 5 | Sequences and musical patterns | Define consistent mappings for repeated riffs, ascending and descending runs, and chord progressions | Planned |
| 6 | Difficulty and optimization | Agree on relative cost weights, timing sensitivity, candidate search and deterministic tie-breaking | Planned |
| 7 | Prototype and validation | Implement the strategy in Python, generate the song and verify preservation | Planned |
| 8 | Playtest and refine | Compare playability against PoC 1, record feedback and revise the model | Planned |

Work through the movement and shape decisions with the player before settling numerical weights. Each step should record the proposed rules, any exceptions and the decisions made during review. If an earlier assumption proves unsuitable, revise the model before implementing it.

## Implementation outline

1. Decode each difficulty into logical note groups with their onset, duration, source shape and playing technique.
2. Generate possible target fret shapes for each group, preserving note counts and musical information.
3. Assign costs to each shape and transition using the agreed movement, timing, pattern and difficulty rules.
4. Search the sequence for a low-cost combination, using dynamic programming as the initial candidate algorithm. Include the relevant hand and sustain state.
5. Encode the target MIDI track and verify the preservation requirements from PoC 1.
6. Play the generated chart under comparable settings and record the results.

## Design deliverables

- [Ergonomic model](ERGONOMIC_MODEL.md) contains the detailed movement and optimization rules, including [Step 1](ERGONOMIC_MODEL.md#step-1-single-note-transitions).
- [Conversion rules](CONVERSION_RULES.md) defines what every conversion must preserve.
- [Test strategy](TEST_STRATEGY.md) defines structural and gameplay evaluation.
- [PoC 2 report](../reports/POC_2_RESULTS.md) will record the implemented strategy, validation and playtest results.

PoC 2 begins with Hard as the primary playability comparison because the player already has a baseline score of 74%. The generated track will cover the other three difficulties as well.
