# FHU inflation fix — TNTR / OMNOMS / RHIVEN

Date: 12 December 2026  
Status: compiled successfully and validated in-game in BakaTrapZone.

## Purpose

This patch addresses excessive inflation produced by TNTR mimic events when the script calls the FHU integration function `InflationEventcustom`.

The RHIVEN patch is based on the OMNOMS-corrected `BakaTrapMimic.psc`, not on the original TNTR source. This preserves the existing OMNOMS script fixes and changes only the inflation values.

The local MO2 override is named:

```text
TNTR FHU Fix - Rhiven
```

It is placed after OMNOMS so that its compiled `BakaTrapMimic.pex` wins the conflict without overwriting the original mods.

## Modified function call

Only the third argument passed to:

```papyrus
InflationEventcustom(actorref, <type>, <value>)
```

was changed.

No properties, states, conditions, event flow or OMNOMS logic were modified.

## Values changed

Nine calls were adjusted:

| # | Inflation type | Original OMNOMS value | RHIVEN value |
|---|---:|---:|---:|
| 1 | 2 | 10.0 | 1.5 |
| 2 | 6 | 0.5 | 1.5 |
| 3 | 6 | 0.5 | 1.5 |
| 4 | 1 | 1.0 | 0.75 |
| 5 | 1 | 2.0 | 0.75 |
| 6 | 1 | 5.0 | 0.75 |
| 7 | 7 | 15.0 | 1.125 |
| 8 | 2 | 10.0 | 1.5 |
| 9 | 1 | 15.0 | 1.5 |

Summary:

```text
10.0  -> 1.5
0.5   -> 1.5
0.5   -> 1.5
1.0   -> 0.75
2.0   -> 0.75
5.0   -> 0.75
15.0  -> 1.125
10.0  -> 1.5
15.0  -> 1.5
```

The change is therefore a normalization/rebalancing of FHU inflation values, not a simple global reduction: the two original `0.5` values are intentionally increased to `1.5`.

## Compilation

The script was compiled with the isolated Papyrus workflow documented in [02 - PAPYRUS COMPILATION.md](02%20-%20PAPYRUS%20COMPILATION.md), using the local RHIVEN compilation source library.

Compiler result:

```text
Starting assembly of BakaTrapMimic
0 error(s), 0 warning(s)
Assembly succeeded

Compilation succeeded.

Batch compile of 1 files finished. 1 succeeded, 0 failed.
```

The generated `BakaTrapMimic.pex` is installed in:

```text
TNTR FHU Fix - Rhiven\Scripts\BakaTrapMimic.pex
```

The editable source is retained separately together with an untouched OMNOMS source backup.

## MO2 priority

The intended order is:

```text
Trap Needs to be Real Trap - Rhiven
OMNOMS Not So Obvious Mimics - Rhiven
TNTR FHU Fix - Rhiven
```

MO2 conflict inspection confirmed that the RHIVEN `BakaTrapMimic.pex` is the winning file.

## Runtime validation

The modified script was tested in the TNTR test area `BakaTrapZone`.

Observed result:

- mimic behavior remained functional;
- OMNOMS behavior remained functional;
- FHU inflation remained active;
- inflation amplitude was judged balanced during the test;
- no regression was observed during this validation pass.

This is a local RHIVEN compatibility/balance patch and is not presented as an upstream TNTR or OMNOMS fix.
