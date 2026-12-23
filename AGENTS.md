# Project guidance

## Purpose and current phase

Develop a standalone converter from five-fret to six-fret Clone Hero guitar charts. Read [README.md](README.md) for the roadmap and the relevant documents under [docs](docs/) before changing conversion behavior.

PoC 1 established file compatibility for one song. The current phase is documentation and ergonomic design, followed by a second Python proof of concept. Java 21 and Maven are the planned production stack. Angular is an optional later addition.

## Working principles

- Preserve original instrument tracks, tempo, timing, metadata and media when adding a six-fret track.
- Keep musical timing, note durations, chord sizes, difficulty separation and gameplay modifiers intact during conversion.
- Treat the source chart's musical intent and six-fret playability as distinct design concerns. Refer to the MIDI specification for encoding and the ergonomic model for mapping choices.
- Avoid duplicating an existing six-fret track during batch conversion. Existing six-fret charts are preferred to generated ones.
- Use the two known reference songs for local validation and small synthetic fixtures for reproducible automated tests. Keep complete song packs and their assets outside Git.
- Record prototype changes, validation results, limitations and playtest feedback in the corresponding report.
- Distinguish observed results, documented format behavior and untested design proposals. Update documentation when decisions change.

## References

- [MIDI specification](docs/MIDI_SPECIFICATION.md)
- [Conversion rules](docs/CONVERSION_RULES.md)
- [Ergonomic model](docs/ERGONOMIC_MODEL.md)
- [Test strategy](docs/TEST_STRATEGY.md)
- [PoC 1 results](reports/POC_1_RESULTS.md)
