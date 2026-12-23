# PoC 1 results

Status: converted successfully, tested in Clone Hero and structurally revalidated on 2026-12-23.

## Objective

Establish whether a five-fret MIDI chart can be converted into a working six-fret chart for all four difficulties while preserving the original song. The initial prototype used a deterministic fret mapping to isolate file compatibility from ergonomic optimization.

## Inputs and result

| Property | Five-fret source | Native six-fret reference |
|---|---|---|
| Song | On the Road Again (Live) | Cry of Achilles |
| Artist | Willie Nelson | Alter Bridge |
| Chart origin | Guitar Hero World Tour | Guitar Hero TV |
| Charter | Neversoft | FreeStyleGames |
| Resolution | 480 PPQ | 480 PPQ |
| Lead track | PART GUITAR | PART GUITAR GHL |
| Lead rating | 3 | 5 |

The output archive is `On the Road Again (Live) - 6 Fret PoC.zip`. Its target track uses Green → W1, Red → W2, Yellow → W3, Blue → B2 and Orange → B3. See [conversion rules](../docs/CONVERSION_RULES.md) for MIDI examples.

## Structural validation

The original cloud chat reported passing conversion checks. The original source, native reference and actual generated ZIP were independently inspected in the local Windows workspace using Java 21 after the chat migration.

| Difficulty | Source fret notes | Target fret notes | Onsets | Chord onsets |
|---|---:|---:|---:|---:|
| Easy | 220 | 220 | 220 | 0 |
| Medium | 327 | 327 | 274 | 53 |
| Hard | 525 | 525 | 405 | 120 |
| Expert | 685 | 685 | 513 | 168 |
| Total | 1,757 | 1,757 | 1,412 | 341 |

A fret note counts one individual button activation. A chord onset is a tick with multiple fret notes within the same difficulty.

The local inspection established the following.

- All three MIDIs parse at 480 PPQ.
- All six original tracks (timing, EVENTS, guitar, bass, drums and vocals) are present in the output with identical ordered MIDI event messages and ticks.
- Each source fret's complete note-on/off event list matches the appropriate target fret, including channel, velocity, ticks and duration.
- The source and target force markers match exactly. Eight Star Power phrases and one solo marker also match.
- The target includes exactly one added `PART GUITAR GHL` track. `song.ini` includes the added `diff_guitarghl = 3` rating.
- All seven OGG audio files and the album artwork have identical contents in the source and converted ZIP.
- The output excludes the original `ch.dat` and `ps.dat` cache sidecar files.

The source guitar track has no opens, SysEx or tap phrases. PoC 1 therefore does not validate conversion of these mechanics in general. The native reference contains open notes and its Expert track uses all six buttons.

## Gameplay findings

The player used a PS4 Guitar Hero Live six-fret guitar and dongle on Windows with GHLPokeMachine.

| Measure | Result |
|---|---|
| Clone Hero compatibility | Converted song played successfully |
| Timing | Felt good |
| Hard score | 74% |
| Usual score reported by the player | Approximately 90% |
| Difference from usual | Approximately 16 percentage points |
| Primary feedback | Some switches felt impossible |

The player's usual score is an informal benchmark. It was not measured in a controlled trial on the same chart.

## Conclusions

The first prototype demonstrates that the game recognizes and plays a generated GHL track and that the source song's musical timing can be preserved. The fixed mapping leaves B1 unused and can create awkward transitions between rows. The next experiment will test whether a context-aware mapping improves six-fret playability while preserving the verified structural properties.

## Artifact availability

The original Python converter and Java verification source remain in the previous cloud chat workspace. The three ZIP files were accessible locally when this report was prepared. See the [fixture inventory](../test-data/README.md) for exact identities and checksums.
