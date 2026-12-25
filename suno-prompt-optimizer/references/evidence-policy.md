# Evidence and Experiment Policy

## 1. Evidence categories

Keep these categories distinct in analysis and records:

- **Explicit user requirement**: directly stated by the user.
- **User-reported result**: feedback supplied by the user; preserve the original wording.
- **Directly inspected evidence**: audio, text, settings, or documentation actually accessible and inspected.
- **External documentation**: a referenced source, not equivalent to direct listening or generation.
- **Model interpretation**: an explanation or inference, not an observed result.
- **Optional suggestion**: a creative choice, not a requirement or finding.
- **Unresolved assumption**: uncertain information that must remain explicit.

Never rewrite one category into another.

## 2. Record types and boundaries

### Experiment

An experiment records the research question, prior hypothesis, planned and inherited conditions, intended variable, design revisions, and its list of generation Sample IDs. It may reference formed conclusions by Claim ID, but must not duplicate their text.

A prior hypothesis remains the historical prediction made during design. Later evidence does not rewrite it into a conclusion. An experiment is not a generated output.

### Generation sample

A generation sample represents one generated output. Its `actual` conditions, actual prompts, output identifiers, original feedback, subsequent feedback, and revision history are the authoritative record of that output's execution and evidence.

If one action returns multiple outputs, give each output a stable Sample ID when output-specific feedback is available. Shared feedback must identify its scope and must not be rewritten as invented output-specific feedback.

### Formed conclusion / Claim

A formed conclusion is an `observation` or `validated-in-scope` interpretation traceable to actual experiments and generation samples. Every formed conclusion has a stable Claim ID and its only authoritative full entry lives in `experiments/conclusions.md`.

Experiments and the index may reference Claim IDs. They must not maintain a second authoritative copy of the claim text, evidence assessment, or revision history. A conclusion never replaces or erases its supporting samples.

## 3. Hypothesis is not a conclusion

| Type / status | Definition | May appear in `conclusions.md`? |
|---|---|---|
| `hypothesis` | An untested claim without real generation evidence and feedback | **No**; keep it in an experiment plan or pending-claim area |
| `observation` | A preliminary finding supported by real generated output and feedback, with limited sample scope or control | Yes, with actual Experiment and Sample IDs and observation source |
| `validated-in-scope` | A bounded conclusion supported by repeated, sufficiently controlled evidence | Yes, with version, environment, settings, scope, evidence, and known counterexamples |

`confidence` is independent of `status`. High confidence cannot turn a hypothesis into an observation or a validated conclusion.

Do not promote claims by wording or mechanical sample count. Promotion to `validated-in-scope` requires repeated relevant samples, practical control of important variables, explicit environment and scope, and review of contradictory results. Contradictory evidence may narrow or demote a claim; preserve the evidence and revision history.

## 4. Planned, inherited, and actual conditions

| Field | Meaning | Authority and use |
|---|---|---|
| `planned` | Conditions intended before execution | Experiment design only; never proof of execution |
| `inherited` | Conditions expected to carry over from an earlier experiment or sample | Records provenance; never overrides actual conditions |
| `actual` | Conditions actually used for a specific generation | The sample record is the sole authority for that generation's execution facts |

Rules:

1. `actual` has highest priority for describing what really happened.
2. `inherited` must include a source Experiment ID or Sample ID, or `unknown` when the source cannot be established.
3. Never fill an unknown actual value from planned or inherited values.
4. When actual differs from planned or inherited, record a `deviation` with the field, compared values, and known reason or `unknown`.
5. The experiment's `actual` section is only a derived execution summary linked to Sample IDs. Sample records remain authoritative for generation-specific actual values.
6. Planned or inherited snapshots inside a sample are comparison references, not alternative authorities for the experiment design.

## 5. Original feedback and append-only revisions

Each sample has a stable Sample ID and `revision_history`.

- Preserve the initial user listening feedback in `original_user_feedback`; never overwrite it in place.
- Put later user additions, clarifications, or corrections in `additional_feedback`, linked to a revision entry.
- Preserve original actual prompts and output identifiers. Later prompt rewrites belong in new experiment versions or samples, not in place of the original.
- Model analysis may change, but remains separate from user feedback and retains its source.
- Every saved-content change appends a revision containing `revision_id`, `date`, `source`, `changed_fields`, `before`, `after`, and `reason`.
- Never delete or silently rewrite existing revision entries. Use `revision_history: []` when no revisions have occurred.
- Revision history is an append-only audit trail, not a second authority for current record state.

## 6. Single-authority links and index

| Data object | Authoritative source | Other files may do |
|---|---|---|
| Experiment design, lifecycle, and Sample ID membership | The experiment record | Reference Experiment ID and link |
| Actual generation conditions, prompts, outputs, feedback, and sample revisions | The generation sample record | Experiment lists owned Sample IDs; index links |
| Formed cross-experiment conclusions | `experiments/conclusions.md` | Experiments and index reference Claim IDs only |
| Navigation and derived status summaries | `experiments/index.md` | No independent facts or full claim text |

The sample's Experiment ID declares membership; the experiment must maintain the corresponding Sample ID list. A claim's `supporting_experiments` and `supporting_samples` in `conclusions.md` are authoritative for its evidence relationships. Claim ID lists elsewhere are navigation only.

Stable IDs do not change when files are renamed. Update navigation links when paths or titles change, and reconcile derived lists against the authoritative records.

## 7. Environment claims and persistence

Suno version, host platform, input fields, character limits, and platform-specific behavior belong in `references/environment-profile.md` or condition fields. Environment observations do not become portable core rules. Unknown values remain `unknown`.

Write records only when the user requests recording or archiving, or explicitly invokes an archival workflow. Preserve failed results and counterexamples. Keep the index concise and read detailed records only when relevant. Do not pre-populate findings that have not occurred.
