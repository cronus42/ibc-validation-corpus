# Published-Data Validation Outputs for the Interior Ballistics Calculator (IBC)

Derived analysis outputs accompanying "Published-Data Validation of a Consumer Interior-Ballistics Engine" (reloadingcalc.com/paper.pdf).

## Contents
- `accuracy.json`, `corpus-accuracy.json` - the served artifacts of record at dataset publication time (regenerated live at reloadingcalc.com): graded statistics, quarantine disclosures, per-powder measured-accuracy summaries.
- `revision-results/` - preregistered analysis outputs: fair-fight lookup-vs-engine partition, anchor-policy variants (incl. leave-one-out), component ablations, bootstrap confidence intervals, quarantine sweep, row-accounting counts, no-exit rescan.

## Scope note
This record contains DERIVED statistics only. The row-level master table (30,348 published loads with per-row simulation outputs and error percentages, transcribed from print editions of Hodgdon/IMR AM17-AM25, Accurate, Western, Ramshot, MagPro) is planned as a future version of this record. Published load data remains the property of the respective publishers; engine simulation outputs are original work.

## Grading rule
Engine runs flagged no-exit (projectile never exits the barrel; 3 rows) are excluded from graded statistics and disclosed, per the engine's documented contract. Quarantined rows (fail the |error|>60% screen) are excluded from headline statistics and listed in corpus-accuracy.json.

## Provenance
All accuracy figures derive from the served artifacts via source_sha. Engine: v1.1.14 lineage, C implementation. Transcription double-entry rules and preregistered gate history: see the paper's sections 2-3 and the falsification ledger.

## License
CC-BY-4.0.
