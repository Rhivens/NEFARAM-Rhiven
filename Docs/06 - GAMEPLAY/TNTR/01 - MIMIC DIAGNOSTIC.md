# Mimic diagnostic — TNTR 0.74

## Symptom and isolation

The existing Eleanor save exhibited a phase-3 animation state failure. The archive inspection accounted for 515/515 files; Pandora did not report a TNTR-specific error during the investigation. The symptom persisted with the French translation, OMNOMS, O-SHIT and EET disabled for isolation tests.

An independent MO2 diagnostic override was used rather than modifying the installed original mod. Instrumented Papyrus logs reported three missing Idle values and the engine message:

    Cannot play a None idle on an actor

## Plugin versus save

SSEEdit showed populated VMAD data in the inspected TNTR.esp record and relevant overrides (TNTR-MimicsTextFix.esp and the winning O Skyrim Has Insane Traps.esp record in the full configuration).

ReSaver++ showed missing persisted Idle values on three sampled script instances in the existing save. A disposable new game with the same MO2 configuration did not reproduce the failure and contained populated Idle properties on the comparable reference.

The existing save exposed 40 BakaTrapMimic instances; the disposable test save exposed 38. The inspected instances had 82 displayed variables including inherited variables. Counts are snapshots of those particular saves, not universal expected totals.

The immediate issue was therefore a discrepancy between serialized Papyrus instance data and plugin data. The underlying origin remains unknown. The use of a preconfigured starting save is a hypothesis, not proof.

## Save inspection workflow

For future non-destructive investigations:

1. Back up the ESS and matching SKSE co-save before inspection.
2. Open the copy with ReSaver++ and configure the MO2 mods directory in Options > Settings.
3. Identify script instances and their owning references, then compare their persisted values against the winning VMAD record in SSEEdit.
4. Compare with a disposable new-game save created under the identical load order.
5. Record differences without assuming all None values are invalid. FormID prefixes depend on the load order.
6. Keep any experimental save separate from the production save; never overwrite the original.

A single-reference local experiment was reported successful, including a subsequent test with translations re-enabled. No general repair of the other 39 instances was completed in the recorded investigation. No plugin modification was made by the save editor.

## Lessons learned

A correct ESP override and a successful compilation do not demonstrate that existing serialized script instances contain valid property values. Compare runtime state, saved state and plugin records before changing behavior files or reinstalling dependencies.