# Failure analysis

## EXP-09 transfer, adaptation, and retention

EXP-09 completed its full five-seed run with a **FAIL** verdict. Correctness, deterministic replay, checkpoint restoration, and latency passed. The main frozen competency gates failed on all three task families.

| Task family | Frozen mean | Mean target | Lowest seed |
| --- | ---: | ---: | ---: |
| Navigation | 69.9% | 80% | 62.5% |
| Pattern classification | 80.7% | 85% | 48.5% |
| Delayed recall | 59.0% | 80% | 50.0% |

Each family also had a 70% minimum seed requirement. Variant transfer passed on the learning-curve criterion, with navigation and pattern meeting the required gain. In the separate leave-one-family-out comparison, inherited training averaged **−0.019 normalized area** relative to scratch training, below the required **+0.05**. Navigation gained slightly, while pattern and recall lost ground.

| Adapted variant | Zero-shot target success | Final target success | Change | Largest average loss on an original task |
| --- | ---: | ---: | ---: | --- |
| Navigation | 48.6% | 42.8% | −5.8 pp | Recall, 30.4 pp |
| Pattern | 76.4% | 77.8% | +1.4 pp | Navigation, 28.8 pp |
| Recall | 27.8% | 24.4% | −3.4 pp | Recall, 33.0 pp |

Pattern finished above the 70% target but missed the required 10-point gain. None of the variants qualified for the 85% zero-shot exemption. The worst individual loss was **44 points on original navigation after adaptation to a pattern variant**, against a maximum allowed loss of 10 points. These scores show that target learning and retention both need to be checked. The aggregate record gives the size and location of the losses.

[Full gate report and adaptation table](experiments/exp-09/full/report.md) · [Full run data](experiments/exp-09/full/summary.json)

## EXP-12B full-run reporting

The three-seed diagnostic was **DIAGNOSTIC_READY**. The main arm scored 91.67% on source and target primitive accuracy and 87.5% on source two-step composition. That verdict applied to the development gates.

The five-seed full retry reached reporting and stopped after 3,324.9 seconds with `KeyError: 'full_gates'`. The recorded failure was a missing field during gate reporting. The published run summary has phase timings and an **INCOMPLETE** status. A completed full-run gate table is still missing, so the diagnostic remains the only gate result for EXP-12B in this archive.

[Diagnostic thresholds and results](experiments/exp-12b/diagnose/report.md) · [Full retry report](experiments/exp-12b/full-retry/report.md) · [Full retry record](experiments/exp-12b/full-retry/summary.json)
