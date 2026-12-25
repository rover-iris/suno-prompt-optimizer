# Iterate Prompt Workflow

This procedure supplements, and never overrides, the evidence and feedback rules in `SKILL.md`.

## 1. Preserve the evidence

Retain:

- The previous complete prompt.
- Any separate Lyrics, Exclude Styles, or settings.
- The user's original feedback.
- The known environment and generation conditions.
- Which outputs the feedback actually describes.

Do not claim to have heard outputs that were not directly available and inspected.

## 2. Diagnose before revising

Separate successful characteristics from the mismatch. Classify relevant feedback into:

- Musical identity.
- Mood and atmosphere.
- Melody or motifs.
- Harmony and color.
- Instrumentation and roles.
- Rhythm and groove.
- Arrangement and development.
- Production.
- Overall similarity to the reference.

Also check whether the reference mode was misunderstood: overall replication versus feature borrowing.

If feedback is too general to locate the problem but a useful next attempt is still possible, disclose the assumption. Ask a focused question only when a wrong guess would materially change the direction.

## 3. Select iteration mode

### Ordinary iteration

- Preserve successful elements.
- Change as few major variables as practical.
- Explain the main mismatch being addressed.
- Do not rewrite the entire prompt merely to appear thorough.

### Controlled experiment

- Declare one intended main variable before revision.
- Keep the remaining prompt and known settings as stable as practical.
- Record any additional wording changes or uncontrolled conditions.
- Treat each generated output as a separate sample when individual feedback exists.
- Do not infer a general rule from one sample.

## 4. Deliver the revision

For ordinary iteration:

```text
Preserved:
<successful characteristics>

Changed:
<main dimension and rationale>

Revised prompt:
<copy-ready prompt>
```

For a controlled experiment, also state:

```text
Intended main variable:
Additional changes or uncontrolled factors:
Current evidence state: hypothesis before generation and feedback; observation after actual generation and feedback
```

The state remains `hypothesis` until actual generation and feedback exist. Do not label a predicted outcome `observation` before generation and feedback.

## 5. Record only on request

If the user asks to record or archive the experiment:

1. Create or update one experiment record for the design and owned Sample ID list.
2. Create an independent generation-sample record for each output with feedback; preserve actual conditions, original feedback, and append-only revisions.
3. Keep untested hypotheses in the experiment plan. Record formed `observation` or `validated-in-scope` Claims only in `experiments/conclusions.md`, and reference their Claim IDs from the experiment.
4. Preserve failed results and counterexamples.
5. Update the navigation index from authoritative records without copying conclusion text or turning observations into universal rules.

Use the templates linked from `SKILL.md` and follow `references/evidence-policy.md`.
