# CSB-EWMA post-signal stream identification (SEBT)

This repository preserves the original June 2026 Monte Carlo study and distinguishes it from the December extension of the binomial reference tests.

| Stage | Content |
|---|---|
| [01-original-june-2026-analysis](01-original-june-2026-analysis/) | Original script and archived focused diagnostic outputs |
| [02-december-2026-tail-extension](02-december-2026-tail-extension/) | Later implementation supporting upper, lower, two-sided and crossing-matched tails |
| [documentation](documentation/) | Version history and interpretation |

The historical study compares raw, Bonferroni, Holm and Benjamini–Hochberg reference p-values on signalling replications. The aggregate stopping rule can affect the distribution of individual stream counts; the empirical error rates therefore should not be read as universal formal post-selection error-control guarantees.

The June script uses upper-tail decisions. The December extension defaults to the upper-tail rule; its other modes are implemented, but the archived June results do not evaluate those other modes. The original files and results at their pre-existing paths are preserved.

Sources: [June script commit](https://github.com/fmurital/Sequential-Exact-Binomial-Tests-SEBT-/commit/8e2910460c00a17841c4e0fe830fc928e100f4ab), [June output commit](https://github.com/fmurital/Sequential-Exact-Binomial-Tests-SEBT-/commit/7d448d408f0fddd357a2ee8c766792ac2e7aeeb6), [package](https://github.com/fmurital/csbewma_R_package), [application](https://github.com/fmurital/Development-of-a-Real-Time-Multi-Stream-Water-Quality-Monitoring-System).
