# Create Prompt Workflow

This is a detailed checklist for the core rules in `SKILL.md`, not a replacement for them.

## 1. Understand the request

Extract only available information:

- Desired musical identity and listening experience.
- Explicit instrumentation, vocals, structure, and production requirements.
- Unwanted characteristics.
- Reference works, versions, sections, or timestamps.
- Desired output field and language.
- Unknowns and materially important ambiguities.

Do not turn a genre or artist name into a checklist of supposedly required traits.

## 2. Analyze references

Choose the branch that matches user intent.

### Reference replication

1. Identify the specific work or version when it matters.
2. Determine which overall musical characteristics define the requested similarity.
3. Separate direct evidence from inference.
4. Build a coherent concept without promising exact reproduction.
5. Preserve any user requirements that differ from the reference.

### Feature borrowing

1. Identify the exact features the user wants to borrow.
2. State internally which associated features should be omitted.
3. Build the rest of the concept around the user's goal, not the reference's complete identity.
4. Check creative convergence risk before adding more reference-derived constraints.

If the branch is materially ambiguous, ask one focused question.

## 3. Build the concept

Use [references/music-knowledge.md](../references/music-knowledge.md) when structured analysis is helpful. Select the minimum coherent decisions needed across identity, instrumental roles, melody, arrangement, rhythm, and production.

Do not fill every category by default.

## 4. Compile the prompt

Prefer:

- Clear musical identity.
- Specific instrumental roles.
- Concrete musical behavior.
- Meaningful structural contrast.
- Distinctive melodic characteristics when relevant.

Avoid:

- Loose strings of genre labels.
- Redundant adjectives.
- Unnecessary instruments or vocals.
- Note-level micromanagement.
- Contradictions and excessive negatives.
- Unsupported version-specific syntax or limits.

## 5. Deliver

Default response:

```text
Musical direction:
<one short paragraph>

Prompt:
<copy-ready prompt>

Key decisions:
- <only the important decisions>
- <material assumption, if any>
```

Use the user's language for explanation. Default prompt text to English as a delivery preference unless the user requests otherwise. If multiple Suno fields are needed, label and separate them clearly.
