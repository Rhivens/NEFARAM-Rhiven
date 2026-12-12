# TNTR 0.74 — RHIVEN technical investigation

Date: 11–12 December 2026  
Status: partial diagnosis validated; global validation pending.

TNTR was added to the customized NEFARAM installation before the Eleanor playthrough, which was derived from the preconfigured NEFARAM_Start save. The original list did not contain TNTR.

This folder records the troubleshooting work, not a distributable patch. No original mod assets, save files or compiled scripts are included.

## Documentation

- [Mimic diagnostic](01%20-%20MIMIC%20DIAGNOSTIC.md): investigation results and scope of the save-specific issue.
- [Papyrus compilation](02%20-%20PAPYRUS%20COMPILATION.md): isolated diagnostic build workflow.
- [Known issues](03%20-%20KNOWN%20ISSUES.md): unresolved findings and validation checklist.
- [FHU inflation fix](04%20-%20FHU%20INFLATION%20FIX.md): RHIVEN rebalancing of `InflationEventcustom` values in the OMNOMS-based `BakaTrapMimic` script, compilation and in-game validation.

## Main conclusions

- A phase-3 animation state failure was reproduced on the existing save even without translation and integration patches.
- A fresh disposable game using the same mod configuration did not reproduce that failure.
- Three persisted Idle properties were None in the examined affected instances, whereas the plugin records were populated.
- A local diagnostic test on one reference established the immediate cause. This does not establish why the values were originally missing.
- The diagnostic override was subsequently disabled. Full validation with the original compiled script and inspection of all remaining instances are not documented as completed.
- A separate RHIVEN FHU balance patch based on the OMNOMS-corrected `BakaTrapMimic.psc` was compiled with 0 errors / 0 warnings and validated in `BakaTrapZone`.

The notes are reconstructed from the project troubleshooting discussion; original logs and source files should be retained locally for future verification. This is not an upstream bug report or a universal fix.