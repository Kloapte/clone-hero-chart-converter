# Test strategy

The converter needs both structural validation and gameplay evaluation. PoC 1 demonstrated the former for a particular song, and the player identified an opportunity to improve ergonomics.

## Reference data

- *On the Road Again (Live)* by Willie Nelson is the five-fret source and the baseline song for repeatable PoC comparisons.
- *Cry of Achilles* by Alter Bridge is a native six-fret reference with all six buttons and open-note encoding observed in its harder difficulties.
- The generated PoC 1 archive is the existing fixed-mapping baseline.

See the [fixture inventory](../test-data/README.md) for identifying information and the [PoC 1 report](../reports/POC_1_RESULTS.md) for measured values.

## Structural checks

| Check | Expected outcome |
|---|---|
| MIDI parser | Source and output open successfully |
| Track identity | Exactly one new `PART GUITAR GHL` track when none existed |
| Existing tracks | Same ordered events and absolute ticks |
| Global timing | Same PPQ, tempo changes and timing events |
| Playable notes | Same per-difficulty counts, onset ticks and chord cardinalities |
| Sustains | Same multiset of individual lengths for each onset, including disjoint chords |
| Open notes | Same onset and duration with correct open encoding |
| Gameplay technique | Effective strum, HOPO and tap types preserved |
| Phrases | Same Star Power and supported solo boundaries |
| Metadata | Existing tags preserved and six-fret rating populated |
| Audio and artwork | Identical file contents |
| Output | Valid readable archive or directory, source input preserved |

Decode the output independently of the mapping decision where practical. Note counts alone can hide lost sustains, malformed events or changed techniques. For the fixed mapping, compare each source fret's complete note-on/off stream against its known target fret. For context-dependent mappings, compare decoded note groups and effective techniques.

## Synthetic fixtures for future automated tests

Create small, original MIDI files that isolate one behavior at a time:

- Every source fret and target fret across all four difficulties.
- Note-off events and velocity-zero note-ons, including coincident starts and ends.
- Open-note encoding with enhanced opens and SysEx markers.
- Forced HOPOs, forced strums, tap phrases and naturally classified notes.
- Star Power and solos, including legacy metadata using note 103 for Star Power.
- Barres, dense chords and repeated source patterns.
- Independently timed chord sustains and overlapping extended sustains.
- Tempo changes and resolutions other than 480 PPQ.
- Existing six-fret tracks, source tracks with missing difficulties and malformed input.
- Repeat conversion and failure handling, with no duplicate tracks or partial source changes.

## Ergonomic checks

Compare PoC 2 to PoC 1 on the same input:

- Count rapid row changes, diagonal transitions, chord-shape changes and repeated-pattern inconsistencies.
- Record candidate sequences that could not satisfy sustain or finger constraints.
- Compare average and worst transition costs using the agreed cost model.
- Inspect difficult riffs visually or through Clone Hero practice mode.

These measurements are diagnostic indicators. The actual playtest determines whether a lower modeled cost corresponds to improved comfort.

## Clone Hero playtest

1. Import an output copy into Clone Hero and rescan the song library.
2. Select the six-fret controller profile and verify that the generated chart appears at each available difficulty.
3. Use the same guitar, calibration, difficulty and gameplay settings for baseline and new runs.
4. Play Hard first, compare against PoC 1's 74% result, and record accuracy along with particular sections that feel difficult.
5. Test other available difficulties for timing, playability, Star Power and sustain behavior.
6. If practical, repeat runs to reduce variation due to familiarity with the song.

Record the version, settings, score, qualitative feedback and proposed changes in [POC_2_RESULTS.md](../reports/POC_2_RESULTS.md). The player's usual 90% is a useful context figure, but its comparability across songs is unmeasured.
