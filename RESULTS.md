# EFMW-EXP-001-v1.0 Confirmatory Result

> **EP-005 reporting correction (2026-11-30):** The statistics below describe historical transcribed-specification execution, not a second independent frozen replication. For current evidence, cite the [frozen reconciliation](https://github.com/enuminous/EFMW-EXP-001/blob/main/CONFIRMATORY_RECONCILIATION.md): +16.5 median paired steps, 6.1506% raw pre-onset EFMW FPR, and a separate environment-specific 1.129× timing observation. The historical 1.117× below is not a universal runtime claim. The old 6.05% and 1.002× figures and RMS-EWMA/CUSUM comparisons are noncanonical. [Network corrigendum](https://github.com/enuminous/EFMW/blob/main/review/ERROR_PROPAGATION_CORRIGENDUM_2026-11-30.md).

<!-- ENUMINOUS-LIFECYCLE:START -->
**Lifecycle review — 2026-10-16: historical EXP-001 result entry point; duplicated layouts.**

Use [the current frozen-run reconciliation](https://github.com/enuminous/EFMW-EXP-001/blob/65134993069c2dc0c46a60fccd8bcdb2d951cdd3/CONFIRMATORY_RECONCILIATION.md) for the reproducible EXP-001 protocol, per-seed data and qualified conclusions. The result preserved here records execution of a transcribed specification when the original frozen ZIP was unavailable; it is not another independent frozen-artifact replication. The reproduction to-do below predates the published frozen-run reproduction; external independent replication remains a separate evidentiary claim. Four substantive Python files also occur in both flat and package/test paths (`metrics.py`, `monitors.py`, `simulator.py`, `test_core.py`); these are copies of the same implementation. The synthetic benchmark result does not establish general EFMW physics or deployment efficacy.

[Portfolio review and evidence](https://github.com/enuminous/EFMW_Post156_Zoo_Audit/blob/main/portfolio/REPOSITORY_LIFECYCLE_2026-10-16.md).
<!-- ENUMINOUS-LIFECYCLE:END -->

Primary frozen criterion: `median paired lead-time gain >= 10 timesteps`

Observed: **16.5 timesteps**

Outcome: **PASS**

P002–P006: PASS.

Statistics: baseline median lead 59.0; EFMW median lead 78.0; bootstrap 95% CI for median gain [3.5, 18.5]; Wilcoxon p=0.003923; baseline raw FPR=0.051311; EFMW raw FPR=0.061506; win rate=0.75; median compute ratio=1.117.

The result supports only the bounded EXP-001 synthetic benchmark claim.
