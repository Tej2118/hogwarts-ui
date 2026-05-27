<!--
Sync Impact Report
Version change: template → 1.0.0
Modified principles:
- I. Framework Parity & Package Symmetry
- II. Theming Fidelity & Token-First Styling
- III. Accessibility & House Contrast Compliance
- IV. Runtime Purity & Dependency Minimalism
- V. Semantic Versioning & Breakage Transparency
Added sections:
- Additional Constraints
- Development Workflow
Templates reviewed:
- .specify/templates/plan-template.md ✅ aligned
- .specify/templates/spec-template.md ✅ aligned
- .specify/templates/tasks-template.md ✅ aligned
Follow-up TODOs:
- None
-->

# Hogwarts UI Constitution

## Core Principles

### I. Framework Parity & Package Symmetry
Every component must ship for React 18+ and Angular 17+ with identical visual output and API symmetry. Component packages may only depend on shared core styling packages, and all runtime behavior must be equivalent across frameworks.

### II. Theming Fidelity & Token-First Styling
All visual values must be defined as CSS custom properties in `@hogwarts-ui/core`; no hardcoded colors, spacing, radius, shadow, or motion tokens are permitted in component packages. The design system must evoke Hogwarts Legacy and the Harry Potter film series through stone textures, parchment, aged brass, and candle-glow atmospherics.

### III. Accessibility & House Contrast Compliance
Every component must meet WCAG 2.1 AA minimum. Each house theme must pass contrast checks independently, and theme variants must preserve readable typography, focus visibility, and scalable interaction targets.

### IV. Runtime Purity & Dependency Minimalism
Component packages must have no runtime dependencies beyond peer-required React and Angular. The library must favor CSS-only theming where possible and keep SVGs isolated in `@hogwarts-ui/icons`; components may import icons only from that package.

### V. Semantic Versioning & Breakage Transparency
The project follows semantic versioning with Changesets. Every breaking change must be documented in the changelog and clearly described in release notes before merge.

## Additional Constraints

- `@hogwarts-ui/core` is the single source of truth for visual tokens and theme CSS.
- `@hogwarts-ui/icons` is the exclusive home for SVG assets; no SVG source may be duplicated in component packages.
- Package exports must be consistent, namespaced, and documented for both React and Angular consumers.
- Build and release tooling must preserve identical packaged CSS and API contracts across frameworks.

## Development Workflow

- All PRs must include a constitution compliance check and explicit mention of affected principle(s).
- Design and implementation work must be validated against theme contrast, accessibility audits, and cross-framework parity tests.
- Breaking changes require a Changeset, a migration note, and review by at least one maintainer with front-end or accessibility expertise.
- Runtime dependency changes must be justified, documented, and approved before merge.

## Governance

This constitution is the authoritative guide for Hogwarts UI design, implementation, and release decisions. Amendments must be proposed as a PR, include a rationale and migration guidance, and receive review by the maintainers. Version updates follow semantic versioning and must reflect the scope of change:

- MAJOR for breaking API or contract changes,
- MINOR for new compatible features,
- PATCH for clarifications, wording, and non-functional refinements.

All implementation work is expected to document how it adheres to these principles. Compliance reviews must verify token-first theming, framework parity, accessibility, icon isolation, dependency minimalism, and versioning discipline.

**Version**: 1.0.0 | **Ratified**: 2026-05-28 | **Last Amended**: 2026-05-28
