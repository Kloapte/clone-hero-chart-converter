# Reference and test data

The three real song archives used to establish the project baseline were located and inspected on 2026-12-23. Keep the full archives outside the repository. The checksums identify the exact inputs used for the documented measurements.

| File | Role | SHA-256 |
|---|---|---|
| 24 - On the Road Again (Live).zip | Five-fret source | `4dc04965497e26400032294165eebbdedcb89603b7d4c2c2f08159395b84094d` |
| Alter Bridge - Cry of Achilles.zip | Native GHL reference | `4135a415703e2826032046a38da9cecbae8952e45c8fbc3dc10dccc6517855fa` |
| On the Road Again (Live) - 6 Fret PoC.zip | Converted baseline | `1ac89d5cc8d640355cac8e899c4aae6032a021fe4d3fedae20daa391de2395b2` |

The source and native reference were available as attachments from the previous chat. The converted archive was present in the user's Downloads folder. These locations may change.

Future automated tests will use small synthetic MIDI and chart fixtures in this directory or the Java test resources. Reference data is summarized in the [PoC 1 report](../reports/POC_1_RESULTS.md).
