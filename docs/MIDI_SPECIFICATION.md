# MIDI specification

## Scope and evidence

The initial converter reads `notes.mid` and adds GHL lead guitar. This reference combines community chart-format documentation with direct inspection of the original five-fret song, a working native six-fret song and the generated PoC 1 song. All three parse successfully using Java 21's `javax.sound.midi` API and have 480 ticks per quarter note (PPQ).

Other chart resolutions should be supported by retaining the source resolution and tempo map.

## Track and song structure

| Instrument | Source MIDI track | Target MIDI track |
|---|---|---|
| Lead guitar | `PART GUITAR` | `PART GUITAR GHL` |
| Bass (future) | `PART BASS` | `PART BASS GHL` |
| Rhythm (future) | `PART RHYTHM` | `PART RHYTHM GHL` |
| Co-op (future) | `PART GUITAR COOP` | `PART GUITAR COOP GHL` |

The target track is identified by its MIDI track-name meta event. Preserve global timing and event tracks, all source instrument tracks and their event ordering. Touchscreen GHL tracks are separate instruments and outside the initial scope.

## Five-fret encoding

The five colored frets run along a single row from the headstock toward the guitar body.

| Meaning | Easy | Medium | Hard | Expert |
|---|---:|---:|---:|---:|
| Open (when enabled) | 59 | 71 | 83 | 95 |
| Green | 60 | 72 | 84 | 96 |
| Red | 61 | 73 | 85 | 97 |
| Yellow | 62 | 74 | 86 | 98 |
| Blue | 63 | 75 | 87 | 99 |
| Orange | 64 | 76 | 88 | 100 |
| Force HOPO | 65 | 77 | 89 | 101 |
| Force strum | 66 | 78 | 90 | 102 |

The base identifiers for the four difficulties are 60, 72, 84 and 96. A five-fret open may be encoded using the open ID with the `[ENHANCED_OPENS]` track text event or an open-note SysEx phrase. Decode these forms before remapping, since the ID alone can be ambiguous in older charts.

## Six-fret encoding

The controller uses two rows of three buttons. Columns 1 through 3 are ordered from the headstock toward the guitar body.

```text
         Index    Middle   Ring (typical fingers)
Black      B1       B2       B3
White      W1       W2       W3
```

| Meaning | Easy | Medium | Hard | Expert |
|---|---:|---:|---:|---:|
| Open | 58 | 70 | 82 | 94 |
| White 1 | 59 | 71 | 83 | 95 |
| White 2 | 60 | 72 | 84 | 96 |
| White 3 | 61 | 73 | 85 | 97 |
| Black 1 | 62 | 74 | 86 | 98 |
| Black 2 | 63 | 75 | 87 | 99 |
| Black 3 | 64 | 76 | 88 | 100 |
| Force HOPO | 65 | 77 | 89 | 101 |
| Force strum | 66 | 78 | 90 | 102 |

Each difficulty is separated by 12 MIDI note numbers. The target open ID is two below the corresponding five-fret base. Native target open IDs apply without the enhanced-opens text event. A barre combines white and black on a single column at the same tick.

## Modifiers and phrases

| Encoding | Meaning | Conversion handling |
|---|---|---|
| Difficulty-specific IDs in tables | Explicit HOPO or strum override | Preserve timing and difficulty |
| Note 103 | Solo (legacy five-fret charts may use it for Star Power) | Interpret source metadata before writing target |
| Note 104 | Tap phrase marker | Preserve tap semantics, consider SysEx for compatibility |
| Note 116 | Star Power | Preserve phrase boundaries |
| SysEx modifier 0x01 | Open notes | Decode into logical open notes |
| SysEx modifier 0x04 | Tap phrase | Preserve musical meaning and boundaries |

Five-fret notes 103 and 116 require care in legacy sources. In PoC 1, `multiplier_note = 116` establishes Star Power on 116, and the 103 solo was retained. A source using 103 for Star Power needs explicit translation.

Additional legacy, animation and special gameplay events require classification before conversion. Preserve them on the original track, and emit target events only when their semantics are understood.

## Timing and event model

- Record MIDI ticks as absolute positions and retain PPQ, tempo changes and time signatures.
- Pair note-on and note-off events by track, channel and note identifier. A note-on with velocity zero ends a note.
- Group playable notes by difficulty and equal onset tick. Retain the independent end tick for every chord member, including overlapping and staggered sustains.
- Determine the effective playing technique from a source chart before changing its lane shapes. Automatic HOPO classification depends on preceding fret patterns and spacing. A context-aware mapping may therefore require corresponding target forcing markers to preserve the intended technique.
- Retain metadata that affects engine interpretation, including HOPO and sustain settings when present.

## Song metadata and files

Copy the original `diff_guitar` rating into `diff_guitarghl` when generating a new six-fret lead track. PoC 1 used `diff_guitarghl = 3`. Preserve the source rating, other metadata and all original media. Account for stale chart cache files in a converted output copy.

## References

- [Five-fret MIDI format](https://solamint.github.io/GuitarGame_ChartFormats/Chart-File-Formats/mid-format/Tracks/5-Fret-Guitar/)
- [Six-fret MIDI format](https://solamint.github.io/GuitarGame_ChartFormats/Chart-File-Formats/mid-format/Tracks/6-Fret-Guitar/)
- [MIDI format overview and SysEx format](https://solamint.github.io/GuitarGame_ChartFormats/Chart-File-Formats/mid-format/Format-Overview/)
- [Standard song.ini tags](https://solamint.github.io/GuitarGame_ChartFormats/Chart-File-Formats/song-ini/Standard-Tags/)
- [PoC 1 inspection results](../reports/POC_1_RESULTS.md)
