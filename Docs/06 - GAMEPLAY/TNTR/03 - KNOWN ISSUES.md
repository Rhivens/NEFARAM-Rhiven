# TNTR 0.74 — known issues and follow-up

Status as of 12 December 2026. Findings are specific to the tested RHIVEN installation.

| Finding | Status |
| --- | --- |
| Mimic phase-3 state failure | Immediate save-state discrepancy identified; one-reference test validated |
| Remaining persisted instances | 39 not individually validated or repaired |
| Original PEX after diagnostic override removal | Final dedicated validation pending |
| Missing audio controller scripts | Open |
| Other trap-controller errors | Open |
| Origin of missing persisted values | Unknown |

## Audio controller

SSEEdit displayed a TNTRSoundController quest with VMAD references to TNTRSoundControllerManager and TNTRSoundControllerAlias. Neither corresponding PSC nor PEX was located in the inspected MO2 installation or the inspected TNTR archives (0.74, 0.73, 0.72, 0.50, 0.46, 0.45). The inspected integration mods did not supply them either.

The quest reference was present in the existing save and the fresh comparison save. This finding alone does not establish whether the scripts were omitted upstream or provided by a dependency not identified during the investigation. No replacement audio scripts were created. Audio investigation remains deferred.

## Other observed errors

The troubleshooting discussion recorded additional warnings involving QTEType, Death Worm state transitions on None, Snare AssignTrapNum calls on None, and damage() calls on None. A cast in TNTRControllerScript around lines 535–543 was identified as a possible source of one error. These are investigation leads, not verified fixes; original logs should be consulted before making source changes.

One trap test required leaving the test cell with the console. Other tests appeared functional in play, which does not establish that the logs were clean.

## Follow-up checklist

- [ ] Retain the original and experimental saves separately.
- [ ] Audit remaining instances without blanket deletion or changes.
- [ ] Confirm the original PEX is the winning MO2 file.
- [ ] Recheck normal gameplay and Papyrus logs with instrumentation disabled.
- [ ] Identify the source or dependency of missing audio scripts.
- [ ] Reproduce other controller errors individually before proposing changes.
- [ ] Document any proven root cause separately from hypotheses.

No claim of a universal TNTR fix is made. Do not remove arbitrary Papyrus instances or mass-edit saved properties based on this report.