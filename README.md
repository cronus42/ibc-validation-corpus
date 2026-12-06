# Published-Data Validation Corpus for the Interior Ballistics Calculator (IBC)

Artifact accompanying "Published-Data Validation of a Consumer Interior-Ballistics Engine" (reloadingcalc.com/paper.pdf).

## Contents
- `ibc_graded_corpus_2026-11-16.csv` - the full 30,348-row master table: published loads transcribed from print editions (Hodgdon/IMR Annual Manual AM17-AM25, Accurate, Western, Ramshot, MagPro) with per-row engine simulation outputs, signed velocity/pressure error percentages, quarantine flags (q_vel/q_pres/q_either), and no-exit status. Column definitions in the header; `lane` is the publisher stratum; `corpus_batch` the transcription batch.
- `accuracy.json`, `corpus-accuracy.json` - the served artifacts of record at dataset publication time (regenerated live at reloadingcalc.com).
- `revision-results/` - preregistered analysis outputs: fair-fight lookup-vs-engine partition, anchor-policy variants (incl. leave-one-out), component ablations, bootstrap confidence intervals, quarantine sweep, row-accounting counts, no-exit rescan.

## Grading rule
Runs the engine flags as no-exit (projectile never exits the barrel; 3 rows) are excluded from graded statistics and disclosed, per the engine's documented contract. Quarantined rows (fail the |error|>60% screen) are excluded from headline statistics and listed in corpus-accuracy.json.

## Provenance
All accuracy figures derive from the served artifacts via source_sha. Engine: v1.1.14 lineage, C implementation at cronus42/ibc-web (engine/). Transcription double-entry rules and preregistered gate history: see the paper's sections 2-3 and the falsification ledger.

## License
CC-BY-4.0. Published load data remains the property of the respective publishers and is reproduced here for scientific verification under citation; engine simulation outputs are original work.
