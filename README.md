# Clone Hero Chart Converter

A planned standalone converter that adds Guitar Hero Live (GHL) six-fret guitar charts to existing five-fret Clone Hero songs. The aim is to make a larger song library playable with a six-fret guitar while retaining the original music, charts, and difficulty levels.

## Status

The first proof of concept (PoC 1) successfully created a six-fret MIDI track for all four difficulties of Willie Nelson's *On the Road Again (Live)*. It loaded in Clone Hero and played in sync. The Hard playtest yielded 74% against a usual score of approximately 90%, with awkward fret transitions identified as the main problem by the player.

The next milestone is to agree on ergonomic conversion rules and make a second, context-aware proof of concept using the same song. The production application is planned for Java 21, using the standard MIDI API, with an initial command-line interface.

## Documentation

| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Development guidance and project boundaries |
| [MIDI specification](docs/MIDI_SPECIFICATION.md) | Source and target encoding, markers, and metadata |
| [Conversion rules](docs/CONVERSION_RULES.md) | Preservation requirements and baseline mapping |
| [PoC 2 plan](docs/POC_2_PLAN.md) | Ordered design, implementation and playtest steps |
| [Ergonomic model](docs/ERGONOMIC_MODEL.md) | Proposed approach to playable fret transitions |
| [Test strategy](docs/TEST_STRATEGY.md) | Structural validation and gameplay evaluation |
| [PoC 1 results](reports/POC_1_RESULTS.md) | Revalidated first conversion and player feedback |
| [PoC 2 results](reports/POC_2_RESULTS.md) | Planned experiment and pending results |
| [Test data inventory](test-data/README.md) | Reference song identities and checksums |
| [Python prototypes](prototypes/python/README.md) | Prototype status and intended location |

## Roadmap

| Phase | Objective | Status |
|---|---|---|
| 1 | Verify MIDI encoding and basic conversion | Complete for PoC 1 |
| 2 | Document specification and PoC 1 findings | Complete |
| 3 | Agree on ergonomic conversion rules | Next |
| 4 | Implement and playtest PoC 2 | Planned |
| 5 | Refine the algorithm through playtesting | Planned |
| 6 | Implement the Java 21 converter | Planned |
| 7 | Batch conversion and `.chart` support | Planned |
| 8 | Optional Angular preview interface | Optional |

## Planned repository structure

```text
clone-hero-chart-converter/
├── LICENSE
├── README.md
├── AGENTS.md
├── docs/
│   ├── MIDI_SPECIFICATION.md
│   ├── CONVERSION_RULES.md
│   ├── ERGONOMIC_MODEL.md
│   ├── POC_2_PLAN.md
│   └── TEST_STRATEGY.md
├── reports/
│   ├── POC_1_RESULTS.md
│   └── POC_2_RESULTS.md
├── prototypes/
│   └── python/
├── test-data/
├── src/                 # future Java application and tests
└── pom.xml              # future Maven build
```

The repository will contain converter code, documentation and synthetic test fixtures. Keep user-owned song packs, audio, artwork and converted song archives outside Git.
