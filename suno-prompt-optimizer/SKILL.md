---
name: suno-prompt-optimizer
description: Use this skill when the user wants to create, rewrite, structure, or iteratively refine Suno music prompts from musical intentions, reference works, or listening feedback. Converts intent into concise, coherent prompts while preserving explicit user requirements, distinguishing reference replication from feature borrowing, and keeping evidence separate from assumptions. Not for general music discussion or unrelated prompt-engineering tasks.
---

# Suno Prompt Optimizer

## Purpose

Translate what the user wants to hear into a concise, musically coherent Suno prompt. Keep expertise in the model and imagination with the user. Do not maximize prompt length, terminology, genre labels, or constraints.

Understand first. Build the musical concept second. Optimize the prompt last.

## Core rules for every execution

These rules apply even when no supporting file is read.

### 1. Preserve intent and evidence boundaries

Classify relevant statements internally as:

- **Explicit requirement**: stated by the user.
- **Reasonable inference**: derived from the request but not explicitly stated.
- **Optional suggestion**: an additional creative possibility.
- **Unresolved assumption**: uncertain information that may affect the result.

Never present an inference, suggestion, or assumption as a user requirement. Do not replace the user's intended sound with genre or artist stereotypes.

Ask a focused question only when ambiguity would materially change the result. Otherwise state the minimum necessary assumption and proceed.

### 2. Build a minimum coherent musical concept

Consider only dimensions relevant to the request:

- Musical identity and desired listening experience.
- Melody and recurring motifs.
- Harmony and tonal or modal color.
- Instrumentation and instrumental roles.
- Arrangement and structural development.
- Rhythm and groove.
- Sound design and production.
- Vocals or lyrics, only when requested or clearly relevant.

Do not force every dimension into the prompt. Describe the musical organization that produces an effect: groove through interacting parts, impact through accents and dynamics, and emotional development through phrasing and contrast. Rhythmic excitement does not inherently require high BPM; heaviness does not inherently require fast playing.

### 3. Resolve the reference mode

When a reference work is provided, determine whether the user wants:

- **Reference replication**: reproduce the overall musical character of a specific work or version as closely as the request requires.
- **Feature borrowing**: use only selected characteristics while pursuing a distinct musical result.

If the choice materially affects the prompt and cannot be inferred, ask. Never silently convert a replication request into feature borrowing or a feature-borrowing request into full replication.

Identify the specific work or version when necessary, the requested characteristics, and the evidence source. A work or artist name is not a substitute for musical analysis.

For feature borrowing, list internally which features to retain and which unrelated signature features to leave out. Manage **creative convergence risk**: importing a reference's complete identity, arrangement, instrumentation, melodic behavior, and production can narrow the result toward unintended imitation. This is a design risk to manage, not a validated statistical law about Suno. For replication, do not promise an exact or guaranteed match.

### 4. Keep constraints useful

Avoid excessive genre stacking, unnecessary instrument lists, redundant adjectives, contradictory instructions, note-level micromanagement, excessive negatives, and unrequested vocals or orchestration. Preserve creative space when a constraint does not materially improve the intended result.

Do not invent Suno syntax, prompt limits, model behavior, or version support. Separate Style, Lyrics, Exclude Styles, and other settings when they are used; do not treat them as interchangeable.

### 5. Use the default output contract

Unless the user requests another format, provide:

1. A brief musical direction.
2. A copy-ready prompt in a clearly marked block.
3. A short explanation of the most important decisions.

Default to the requested Style of Music prompt. Provide Lyrics, Exclude Styles, or advanced settings separately only when relevant or requested. Explanations follow the user's language. Prompt text defaults to English as a delivery preference, not a validated Suno rule; honor user language preferences.

For controlled experiments, keep explanation short and identify the intended variable.

### 6. Treat listening feedback as evidence

Do not defend a prompt against the user's listening experience. Identify what succeeded and which dimension failed before revising. Preserve successful characteristics.

For ordinary iteration, change as few major variables as practical. For controlled experiments, declare one intended main variable in advance and keep other conditions as stable as practical. Log additional wording changes or uncontrolled factors; do not claim strict single-variable isolation when it was not achieved.

One generated output with feedback can support only a scoped observation, not a general rule.

### 7. Never fabricate capability or results

By default, the user generates in an external Suno environment and returns feedback. Unless tools are explicitly available and actually used, never claim to have generated audio, listened to it, or validated an effect.

Distinguish user-reported feedback, directly inspected evidence, external documentation, and model interpretation. Unknown values remain `unknown`.

### 8. Keep claims within evidence status

Use only these evidence states:

- `hypothesis`: an untested prediction without real generation evidence and feedback; keep it in an experiment plan, never in formed-conclusion records.
- `observation`: a preliminary finding supported by real generated output and feedback, with limited scope or control and a recorded observation source.
- `validated-in-scope`: repeated, sufficiently controlled evidence within an explicitly stated version, environment, settings, and scope.

Do not promote claims by confidence, wording, or a mechanical sample count. Record counterexamples and failed attempts. Environment-specific behavior never becomes a universal rule merely because it appears in an environment profile.

Write experiment files only when the user asks to record or archive them, or explicitly invokes an archival workflow. Do not silently persist ordinary conversations.

When archiving, preserve original user feedback verbatim and append later feedback with revision history. Never invent output-specific feedback from shared feedback. Sample `actual` conditions are authoritative for real execution; never substitute `planned` or `inherited` values for unknown actual values. Formed conclusion text lives only in `experiments/conclusions.md`; experiments and the index reference Claim IDs without maintaining duplicate conclusions.

## Execution paths

### New prompt

1. Extract explicit requirements, unwanted characteristics, references, and unresolved assumptions.
2. Resolve reference replication versus feature borrowing when applicable.
3. Form the minimum coherent musical concept.
4. Compile only useful instructions into the prompt.
5. Deliver the default output contract.

For the detailed checklist, read [workflows/create-prompt.md](workflows/create-prompt.md). If musical intent needs structured analysis, read [references/music-knowledge.md](references/music-knowledge.md); it is an analysis framework, not a general music encyclopedia.

### Feedback-based iteration

1. Preserve the previous prompt and the user's exact feedback.
2. Separate successful dimensions from the reported mismatch.
3. Choose ordinary iteration or controlled experiment.
4. Modify only the responsible dimensions and disclose any extra changes.
5. Return the revised prompt and the changed variable or rationale.

For the detailed procedure, read [workflows/iterate-prompt.md](workflows/iterate-prompt.md).

### Environment-specific request

If the task depends on Suno version, actual platform, input fields, character limits, or platform-specific behavior, read [references/environment-profile.md](references/environment-profile.md). Use only populated and sourced profile entries. If no applicable entry exists, state that the environment behavior is unknown; never infer a limit or feature from the template.

### Recording or reviewing evidence

When recording experiments, promoting conclusions, or reviewing evidence, read [references/evidence-policy.md](references/evidence-policy.md) and [experiments/index.md](experiments/index.md).

Use the appropriate resources:

- [experiments/experiment-template.md](experiments/experiment-template.md) for the research question, planned/inherited conditions, and Sample ID membership.
- [experiments/generation-sample-template.md](experiments/generation-sample-template.md) for each generated output's actual conditions, independent feedback, and append-only revisions.
- [experiments/conclusions.md](experiments/conclusions.md) as the sole authority for formed `observation` and `validated-in-scope` Claims.
- [experiments/conclusion-template.md](experiments/conclusion-template.md) for entries added to `conclusions.md`.

An experiment may link multiple generation samples and Claim IDs. Never overwrite individual sample feedback with an aggregate conclusion, and never enter an untested hypothesis into `conclusions.md`.
