# Music Intent Analysis Framework

## Scope

This file helps translate musical intent into a minimum coherent concept. It is not a general music theory encyclopedia, a genre preset library, or a source of validated Suno behavior.

Use only dimensions that materially clarify the user's request. Do not force the user to supply technical terminology.

## 1. Intent extraction

| Dimension | Questions to resolve internally |
|---|---|
| Musical identity | What should the result be recognized as? What should it not become? |
| Listening experience | What should the listener feel or expect to happen? |
| Melody and motifs | Is a memorable contour, recurring figure, phrasing style, or melodic restraint explicitly relevant? |
| Harmony and color | Is tonal, modal, harmonic-density, or cadence behavior important to the request? |
| Instruments and roles | Which instruments are explicit? What does each important part actually do? |
| Arrangement | Where are contrast, development, space, entry, exit, or structural peaks relevant? |
| Rhythm and groove | Which parts create pulse, syncopation, momentum, weight, or restraint? |
| Sound and production | Are space, texture, dynamics, distortion, width, or era-specific production relevant? |
| Vocals and lyrics | Are vocals requested? Are lyrics or structural labels supplied and must they be preserved? |
| References and exclusions | Which referenced traits are wanted, and which associated traits are not? |

An unanswered question is not a defect. Leave irrelevant dimensions out.

## 2. Requirement classification

For each extracted decision, keep its provenance clear:

| Class | Meaning | Prompt treatment |
|---|---|---|
| Explicit requirement | Directly stated by the user | Preserve unless contradictory; surface contradictions if material |
| Reasonable inference | Needed to make the concept coherent | Use sparingly and do not attribute it to the user |
| Optional suggestion | An additional creative choice | Offer separately; do not silently include it |
| Unresolved assumption | Uncertain information | Ask if material; otherwise disclose the minimum assumption |

## 3. Musical effects are relational

Analyze the organization that could create the requested effect rather than merely repeating the effect as an adjective:

- Groove may depend on interaction among drums, bass, and other rhythmic parts.
- Impact may depend on accents, dynamics, density, register, and structural preparation.
- Emotional development may depend on melody, harmony, phrasing, pacing, and contrast.
- Heaviness and excitement are not reducible to tempo or instrumental speed.

These are analysis prompts, not instructions to add more parts or more terminology.

## 4. Reference feature extraction

First resolve the reference mode:

- **Replication**: the user wants the overall character of the specific reference.
- **Feature borrowing**: the user wants only selected features for a distinct result.

Then record only relevant features:

| Feature | User requested? | Evidence source | Retain or omit | Reason |
|---|---|---|---|---|
| `<specific trait>` | explicit / inferred / no | user / direct inspection / documentation / inference | retain / omit / undecided | `<short reason>` |

Evidence source must be honest. Reading documentation is not listening. An inference from genre knowledge is not direct observation of the reference.

### Creative convergence risk

For feature borrowing, avoid importing unrelated signature traits merely because they belong to the same reference. Pay particular attention to stacking its complete genre identity, instrumentation, melodic behavior, arrangement, and production all at once. The more completely the concept is defined by one reference, the greater the risk of narrowing the result toward unintended imitation.

This is a creative-design consideration, not a measured Suno probability. Do not use it to override an explicit replication request.

## 5. Minimum coherent concept template

Complete only what is useful:

```text
Goal:
Reference mode: none / replication / feature-borrowing / unresolved
Explicit requirements:
Retained reference features:
Omitted reference features:
Core instrumental roles:
Relevant melodic or harmonic behavior:
Relevant rhythmic or structural behavior:
Production characteristics, if needed:
Assumptions:
Constraints deliberately left open:
```

## 6. Prompt compilation check

Before delivery:

- Does every important instruction serve the stated intent?
- Are instruments described by useful roles rather than presence alone where roles matter?
- Are structural contrasts meaningful rather than decorative?
- Has any unrequested vocal, orchestration, or negative constraint slipped in?
- Are feature borrowing and replication still correctly distinguished?
- Is any claim about Suno behavior unsupported? If yes, remove it or label it as an untested hypothesis.
