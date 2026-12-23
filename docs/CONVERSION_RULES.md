# Conversion rules

## Goal

Generate a six-fret equivalent of an existing five-fret chart that feels natural on a Guitar Hero Live controller. The first implementation targets lead guitar in MIDI songs.

## Preservation requirements

1. Retain every existing MIDI track and all source audio and artwork.
2. Keep the tempo map, resolution, absolute note onset ticks and individual sustain endpoints.
3. Generate an equivalent chart for each available difficulty. PoC 1 covers Easy, Medium, Hard and Expert.
4. Preserve the number of playable notes per onset, including each chord's size, and preserve open notes as opens.
5. Preserve effective strum, HOPO and tap semantics, including explicit modifiers, Star Power and supported solo phrases.
6. Preserve song metadata and add the corresponding six-fret rating when needed.
7. Leave the input archive or song directory intact. The planned batch converter should skip songs with an existing six-fret chart and report conversion failures without overwriting their source.

## Baseline (PoC 1)

The actual first prototype used a fixed mapping verified against its output MIDI.

| Source | Target | Example Expert MIDI |
|---|---|---|
| Green | W1 | 96 → 95 |
| Red | W2 | 97 → 96 |
| Yellow | W3 | 98 → 97 |
| Blue | B2 | 99 → 99 |
| Orange | B3 | 100 → 100 |

B1 was unused. All chords were constructed by applying the same individual fret mapping to each member. For example, Red + Blue became W2 + B2, a barre on column 2. Yellow + Blue became W3 + B2, a diagonal shape.

The source contained no guitar open notes or SysEx modifiers. Their general conversion behavior is specified in the MIDI reference and still needs tests.

## Proposed context-aware conversion (PoC 2)

- Decode the source into logical note groups and phrases before choosing target frets.
- Consider multiple target shapes of the same size for each group.
- Prefer comfortable transitions, especially in closely spaced runs and repeated riffs.
- Keep recognizable pattern relationships where possible. Identical source shapes played in quick succession should generally retain the same target shape.
- Introduce barres when they fit the musical pattern and make transitions easier.
- Keep currently held sustains in the optimization state.
- Make use of all six frets over suitable passages, with difficulty-specific costs.
- Preserve timing and effective techniques even when the fret mapping changes.

See the [ergonomic model](ERGONOMIC_MODEL.md) for the proposed cost function and outstanding design choices.

## Processing stages

1. Locate and inspect input files and available guitar tracks.
2. Decode chart events, timing and metadata into a format-independent representation.
3. Apply the selected conversion strategy independently to each difficulty.
4. Encode the target guitar track and update metadata.
5. Validate the output and produce the converted song copy and summary.

The planned Java implementation will use a song scanner, MIDI reader, conversion strategy, MIDI writer and metadata writer. Later `.chart` support can reuse the logical note representation and conversion strategy.
