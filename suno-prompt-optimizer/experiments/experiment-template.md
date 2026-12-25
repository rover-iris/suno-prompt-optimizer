# Experiment Record Template

> An experiment records design and Sample ID membership. Actual generation conditions belong to sample records. Formed conclusion text belongs only in `experiments/conclusions.md`.

```text
Experiment ID: EXP-<id>
Title:
Created: YYYY-MM-DD
Updated: YYYY-MM-DD
Lifecycle: planned / active / completed / archived

Research question:
Prior hypothesis:
  status: hypothesis
  statement: <untested prediction; never rewrite as a later observed result>
  rationale:

Intended main variable:
Fixed conditions:
Additional wording changes:
Uncontrolled factors:
Other unknowns:

conditions:
  planned:
    suno_version: unknown
    platform_or_interface: unknown
    settings: unknown
    baseline_prompt: <full planned prompt or unknown>
    variant_prompts: <full planned prompt versions or unknown>

  inherited:
    - field: <field name>
      value: <inherited value or unknown>
      source_experiment_id: <EXP-id or unknown>
      source_sample_id: <SMP-id / not-applicable / unknown>

  actual:
    execution_summary: <derived from linked samples; unknown before generation>
    derived_from_sample_ids:
      - <SMP-id>

  deviations:
    - field: <field name>
      planned: <planned value or unknown>
      inherited: <inherited value or unknown>
      actual_sample_id: <SMP-id containing the authoritative actual value>
      reason: <known reason or unknown>

Generation sample IDs:
- <SMP-id>

Claim IDs — navigation only:
- <CLAIM-id> / none

Original user feedback location:
<linked Sample IDs; never copy or replace independent sample feedback here>

Next step:
Design revision history:
- YYYY-MM-DD — <change and reason>
```

## Integrity checks

- `hypothesis` is not a formed conclusion and must not be added to `conclusions.md` or the formed-claims index.
- Preserve the prior hypothesis as the design-time prediction even after evidence arrives.
- `planned` and `inherited` values never substitute for unknown actual values.
- The experiment's `actual` section is a derived summary; linked samples are authoritative for actual generation conditions and prompts.
- Record every actual-versus-planned/inherited difference as a deviation.
- Claim IDs are references only; do not copy claim text or evidence assessments into this record.
- Sample count alone does not justify validation.
- Missing values are `unknown`, not inferred facts.
