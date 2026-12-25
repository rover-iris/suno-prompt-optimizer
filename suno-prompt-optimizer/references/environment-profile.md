# Optional Environment Profiles

## Purpose

This file is an optional environment-specific template. It records Suno version, actual usage platform, input fields, character limits, and platform-specific behavior separately from the portable core.

This file currently defines **no active environment and no verified Suno behavior**. The template itself is not evidence.

Create a profile only from user-provided information, directly inspected settings or behavior, or identified documentation. Keep separate profiles for materially different environments.

## Profile template

```text
Profile ID:
Status: draft / active / retired
Last verified: YYYY-MM-DD / unknown

Suno version: unknown
Actual platform or interface: unknown
Account or feature tier, if relevant: unknown
Information sources: user / direct inspection / documentation / mixed / unknown
Source references or notes: unknown

Input fields:
- Field name: unknown
  Purpose: unknown
  Character limit: unknown / not applicable
  Limit source: unknown
  Observed behavior: unknown

Other generation settings:
- Setting: unknown
  Value or supported values: unknown
  Source: unknown

Platform-specific behaviors:
- Behavior: unknown
  Evidence state: hypothesis / observation / validated-in-scope
  Source or linked sample IDs: unknown
  Scope and counterexamples: unknown

Unresolved questions:
- unknown
```

## Usage rules

- Read this file only for environment-dependent requests or record keeping.
- Use populated, sourced entries only; never treat `unknown` placeholders as values.
- Do not infer a character limit, supported field, or model behavior from another platform or version.
- Record the source and verification date for environment facts.
- Platform-specific behavior with generation evidence must link to relevant sample IDs.
- Do not copy environment-specific claims into `SKILL.md` as universal rules.
