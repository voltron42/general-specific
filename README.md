# General Specifics Hub (Source of Truth)

This folder contains the repo-wide “system-level guidance” that different model/provider-specific instruction files can *delegate to*.

## Recommended Source-of-Truth
- **`generalSpecifics.md`** is the canonical document.
- Provider/model-specific files (e.g., `claude.md`, `gemini-instructions.md`, `copilot-instructions.md`) should remain thin wrappers that reference and/or embed this file.

## Why this structure
- Prevents divergence between providers.
- Ensures consistent rules/testing policies across projects.
- Makes it easy to evolve “general AI rules” without updating many files.

## Wrapper File Pattern
A wrapper file should include:
1. A short header like: “Source of truth: general-specific/generalSpecifics.md”
2. Either:
   - a link to `./generalSpecifics.md`, or
   - a brief excerpt + instruction to consult the full file.
