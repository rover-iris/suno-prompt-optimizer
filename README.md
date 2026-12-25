# Suno Prompt Optimizer

A portable Agent Skill that translates natural-language musical intentions, reference works, and listening feedback into concise, coherent Suno prompts.

The skill prioritizes musical intent over prompt expansion. It builds a minimum coherent musical concept before writing the prompt, preserves successful elements during iteration, and keeps experimental evidence separate from assumptions.

## Features

- Converts natural-language musical intent into copy-ready Suno Style prompts.
- Distinguishes reference replication from selective feature borrowing.
- Manages creative convergence risk without overriding explicit user intent.
- Supports ordinary feedback-based iteration and controlled experiments.
- Separates hypotheses, observations, and scope-limited validated conclusions.
- Keeps environment-specific Suno details out of the portable core.
- Preserves original user feedback with append-only sample revisions.
- Uses a single authority for cross-experiment conclusions.

## Package structure

```text
suno-prompt-optimizer/
├── SKILL.md
├── references/
│   ├── music-knowledge.md
│   ├── evidence-policy.md
│   └── environment-profile.md
├── workflows/
│   ├── create-prompt.md
│   └── iterate-prompt.md
└── experiments/
    ├── index.md
    ├── conclusions.md
    ├── experiment-template.md
    ├── generation-sample-template.md
    └── conclusion-template.md
```

## Installation

Copy the `suno-prompt-optimizer` directory into the Skills location used by your Agent host. The host determines discovery, invocation, and tool permissions; no platform-specific installation path is required by this package.

The package follows the [Agent Skills specification](https://agentskills.io/specification). Its `SKILL.md` contains the core behavior required for every execution, while supporting files provide task-specific workflows and archival rules.

## Evidence status

This repository ships no real Suno experiments and no validated Suno generation rules. The experiment archive is empty. `environment-profile.md` is an optional template and does not assert platform features, character limits, or model behavior.

- `hypothesis`: untested; belongs in an experiment plan, not in formed conclusions.
- `observation`: supported by actual generated output and feedback, with limited scope or control.
- `validated-in-scope`: supported by repeated, sufficiently controlled evidence within an explicit scope.

## Source design

The original design document is preserved separately and is not overwritten by this implementation.
