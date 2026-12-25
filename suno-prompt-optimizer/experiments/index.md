# Experiment Index

> Initialized: 2026-12-25  
> No real experiments or formed conclusions have been recorded.

This file provides navigation and derived status summaries only. It is not an authority for experiment facts, sample evidence, or conclusion text. Templates and hypothetical examples are not real experiments.

All record paths below are relative to this file.

## Record layout

Create records only when requested by the user:

```text
records/<experiment-id>/
├── experiment.md
└── samples/
    ├── <sample-id>.md
    └── ...

conclusions.md                 # Sole authority for all formed Claim entries
```

- One experiment may own multiple generation samples.
- Each sample preserves its actual conditions and independent feedback.
- A formed Claim may link multiple experiments and samples, but its full text exists only in `conclusions.md`.
- Untested hypotheses remain in experiment plans and never enter the formed-claims index.

## Experiments — navigation only

| Experiment ID | Lifecycle summary | Record |
|---|---|---|
| _No experiments recorded_ | — | — |

## Formed Claims — navigation only

| Claim ID | Status summary | Authority |
|---|---|---|
| _No formed Claims recorded_ | — | — |

Only `observation` and `validated-in-scope` Claims may appear here. Do not copy claim text, supporting-evidence lists, or revision history into this index.

## Reconciliation rules

- Experiment and sample facts are read from their records, not from this index.
- The experiment maintains its owned Sample ID list; each sample declares its Experiment ID.
- `conclusions.md` is authoritative for Claim text, scope, supporting IDs, confidence, counterexamples, and revisions.
- Claim ID lists in experiments and this index are navigation references only.
- Stable IDs do not change when paths or titles change.
- After adding or changing a relationship, reconcile this derived index and experiment Claim ID references against the authoritative records.
- Never infer validation from sample count alone, and never discard counterexamples or revision history.
