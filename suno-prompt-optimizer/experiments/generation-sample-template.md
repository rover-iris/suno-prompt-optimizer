# Generation Sample Record Template

> This record is the sole authority for one output's actual generation conditions, prompts, output identifiers, feedback, and sample revisions.

```text
Sample ID: SMP-<id>
Experiment ID: EXP-<id>
Generated at: YYYY-MM-DD hh:mm / unknown
Recorded at: YYYY-MM-DD

conditions:
  planned:
    source_experiment_id: EXP-<id>
    snapshot: <comparison reference or unknown; the experiment remains the design authority>

  inherited:
    - field: <field name>
      value: <inherited value or unknown>
      source_experiment_id: <EXP-id / not-applicable / unknown>
      source_sample_id: <SMP-id / not-applicable / unknown>

  actual:
    suno_version: unknown
    platform_or_interface: unknown
    environment_profile_id: unknown / not-applicable
    full_style_prompt: <exact prompt used for generation>
    lyrics_and_structure: unknown / not-applicable
    exclude_styles: unknown / not-applicable
    other_fields_and_settings: unknown
    output_id_link_or_local_reference: unknown
    relationship_to_other_outputs: unknown / not-applicable

  deviations:
    - field: <field name>
      planned: <planned value or unknown>
      inherited: <inherited value or unknown>
      actual: <actual value or unknown>
      reason: <known reason or unknown>

original_user_feedback:
  text: <initial exact feedback; unknown if unavailable>
  recorded_at: YYYY-MM-DD / unknown
  source: user / unknown
  scope: this-output / shared-across-identified-outputs / unclear
  shared_with_sample_ids: <SMP IDs / not-applicable / unknown>

additional_feedback: []
# Append later feedback as a new entry; never replace original_user_feedback.
# Entry shape:
# - feedback_id: FB-<id>
#   date: YYYY-MM-DD
#   source: user
#   text: <exact new feedback>
#   scope: this-output / shared-across-identified-outputs / unclear
#   revision_id: REV-<id>

Observed result:
<only what the evidence source supports>

Observation source:
user-report / direct-inspection / external-documentation / mixed / unknown

Dimension classification by the assistant:
- Dimension: <identity / mood / melody / harmony / instrumentation / rhythm / arrangement / production / reference similarity>
  Classification: <success / mismatch / mixed / unclear>
  Basis: <feedback or direct evidence>

Successful characteristics:
<user-reported or directly inspected; otherwise unknown>

Reported mismatches:
<user-reported or directly inspected; otherwise unknown>

Model interpretation:
<clearly labeled interpretation, not observation>

Uncontrolled factors:
Unknown information:
Counterexample relevance, if any:

Claim IDs — navigation only:
- <CLAIM-id> / none

revision_history: []
```

For the first revision, replace the empty array with an append-only entry of this shape:

```yaml
- revision_id: REV-001
  date: YYYY-MM-DD
  source: user / agent / imported-data
  changed_fields:
    - <field path>
  before: <previous content / not-present>
  after: <new content>
  reason: <reason for the change>
```

## Integrity checks

- `actual` is authoritative for this generation; never backfill it from planned or inherited values.
- Actual prompts and output identifiers are immutable. Create a new sample or experiment version for later generation attempts.
- `original_user_feedback.text` is immutable once recorded. Append later feedback and link it to a revision.
- Never fabricate output-specific feedback from group feedback.
- Every saved-content change appends `revision_id`, `date`, `source`, `changed_fields`, `before`, `after`, and `reason`; existing revisions are never deleted or rewritten.
- Model interpretation is not user feedback or direct observation.
- Claim ID references are navigation only; `conclusions.md` owns the supporting-evidence relationship.
- A sample contributes evidence but does not automatically create or validate a conclusion.
