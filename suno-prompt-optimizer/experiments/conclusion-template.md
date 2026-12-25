# Formed Conclusion Entry Template

> Use this format only inside `experiments/conclusions.md`. A Claim must be an `observation` or `validated-in-scope`; untested hypotheses remain in experiment plans.

```yaml
claim_id: CLAIM-<id>
status: observation # or validated-in-scope; hypothesis is not allowed
claim: "<scoped statement supported by actual samples>"
scope:
  suno_version: unknown
  environment: unknown
  settings: unknown
  conditions: "<applicable conditions; unknown if not established>"
supporting_experiments:
  - EXP-<id>
supporting_samples:
  - SMP-<id>
observation_source: user-report / direct-inspection / external-documentation / mixed
user_reported_evidence: "<source-separated summary; original wording remains in samples>"
directly_inspected_evidence: "<actual inspected evidence, or none>"
model_interpretation: "<interpretation, clearly separated from observation>"
counterexamples: []
limitations_and_uncontrolled_factors: []
confidence: low / medium / high
confidence_basis: "<judgment basis; does not alter status>"
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
next_validation_or_review_step: "<next step>"
revision_history: []
```

For each revision, append:

```yaml
- revision_id: REV-<id>
  date: YYYY-MM-DD
  source: user / agent / imported-data
  changed_fields:
    - <field path>
  before: <previous content / not-present>
  after: <new content>
  reason: <reason, including promotion, demotion, narrowing, or new evidence>
```

## Integrity checks

- Do not create a Claim for `hypothesis`; it has no place in `conclusions.md`.
- `observation` requires real generated output and feedback, actual supporting Experiment and Sample IDs, and an observation source.
- `validated-in-scope` additionally requires repeated, sufficiently controlled evidence, explicit version/environment/settings/scope, and review of known counterexamples.
- Supporting IDs must point to actual records, not merely to other summaries.
- This entry is the only authoritative copy of the claim and its evidence relationships. Experiments and the index reference the Claim ID only.
- Sample count alone is not proof. Confidence never substitutes for evidence.
- Revisions are append-only and never delete old evidence or prior revision entries.
