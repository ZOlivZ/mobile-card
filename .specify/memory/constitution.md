<!--
  === Sync Impact Report ===
  Version change: N/A → 1.0.0
  Bump rationale: Initial adoption (MAJOR - first ratification)

  Modified principles: N/A (initial creation)
  Added sections:
    - Core Principles (6 principles)
    - Development Workflow
    - Quality Gates
    - Governance
  Removed sections: N/A

  Templates requiring updates:
    ✅ plan-template.md — Constitution Check section is generic;
       compatible with all 6 principles (no changes needed)
    ✅ spec-template.md — User Scenarios, Requirements, and
       Success Criteria sections align with UX, testing, and
       performance principles (no changes needed)
    ✅ tasks-template.md — Phase structure supports testing,
       security hardening, and performance tasks (no changes needed)
    ✅ No commands/ directory exists — nothing to update

  Follow-up TODOs: None
  ===========================
-->

# Mobile Card Constitution

## Core Principles

### I. Code Quality

- All production code MUST follow a consistent style enforced by
  automated linting and formatting tools (configured at project root).
- Functions and modules MUST have a single, clear responsibility.
  No function may exceed 50 lines without explicit justification.
- Dead code, unused imports, and commented-out code MUST NOT be
  committed to the main branch.
- All public APIs (functions, components, endpoints) MUST have
  clear type signatures. Implicit `any` types are prohibited.
- Code reviews MUST verify readability, naming clarity, and
  adherence to established project patterns before merge.

### II. Testing Standards

- Every user-facing feature MUST have at least one acceptance test
  verifying the primary success scenario.
- Unit tests MUST cover all business logic and utility functions.
  Test coverage for new code MUST meet or exceed 80%.
- Tests MUST be deterministic: no flaky tests, no reliance on
  external services without mocking, no time-dependent assertions
  without controlled clocks.
- Integration tests MUST validate critical data flows across
  module boundaries (e.g., API-to-storage, component-to-service).
- Test names MUST describe the scenario under test, not the
  implementation (e.g., "displays error when network unavailable"
  not "test_handleError_function").

### III. User Experience Consistency

- The app MUST follow a unified design system: consistent spacing,
  typography, color palette, and component behavior across all
  screens.
- All interactive elements MUST provide immediate visual feedback
  (loading states, press states, error states). No silent failures.
- Navigation patterns MUST be predictable. Users MUST always know
  where they are and how to go back.
- Accessibility MUST be treated as a requirement, not an
  enhancement. All interactive elements MUST be reachable via
  screen readers and support dynamic text sizing.
- Error messages MUST be user-facing, actionable, and written in
  plain language. Technical details MUST be logged, not displayed.

### IV. Performance Requirements

- App startup (cold launch to interactive) MUST complete in under
  3 seconds on target devices.
- Screen transitions and animations MUST run at 60 fps. Jank
  (dropped frames) on primary navigation flows is a blocking bug.
- Network requests MUST implement timeouts (max 10s) and provide
  graceful degradation when connectivity is poor or absent.
- Image and asset loading MUST use lazy loading and caching
  strategies. No unbounded memory growth from media resources.
- Bundle size MUST be monitored. Any dependency adding more than
  50 KB to the final bundle requires explicit justification.

### V. Technical Pragmatism

- Start with the simplest solution that meets current requirements.
  Premature abstraction and speculative generality are prohibited.
- New dependencies MUST be justified: actively maintained, minimal
  transitive dependency tree, and no viable built-in alternative.
- Architecture decisions MUST be documented when they deviate from
  the default patterns established in this project. "It felt right"
  is not a justification.
- Refactoring MUST be driven by a concrete problem (duplication,
  bug-proneness, testability), not aesthetics.
- YAGNI applies: do not build for hypothetical future requirements.
  Design for today, refactor when the need is proven.

### VI. Cyber Security Standards

- All user input MUST be validated and sanitized at system
  boundaries. No raw user input may reach storage or rendering
  layers without validation.
- Sensitive data (tokens, credentials, PII) MUST be stored using
  platform-secure storage (Keychain, Keystore, encrypted storage).
  Never in plain text, logs, or local storage.
- All network communication MUST use TLS. Certificate pinning
  SHOULD be implemented for critical API endpoints.
- Authentication tokens MUST have bounded lifetimes and MUST be
  refreshed via secure token rotation. Expired tokens MUST be
  rejected immediately.
- Dependencies MUST be audited for known vulnerabilities before
  adoption and on a regular cadence. Any CVE rated HIGH or CRITICAL
  MUST be patched or mitigated within 48 hours of disclosure.
- The app MUST NOT log sensitive data. Log output MUST be reviewed
  for accidental PII leakage before release.

## Development Workflow

- All changes MUST be developed on feature branches and merged via
  pull request. Direct commits to main are prohibited.
- Every pull request MUST pass automated linting, type checking,
  and the full test suite before merge is permitted.
- Commit messages MUST follow Conventional Commits format
  (e.g., `feat:`, `fix:`, `docs:`, `refactor:`, `test:`).
- Breaking changes MUST be documented in the commit body and
  flagged in the PR description.

## Quality Gates

- **Pre-commit**: Linting, formatting, and type checking MUST pass.
- **Pre-merge**: Full test suite, security audit
  (`npm audit` / equivalent), and bundle size check MUST pass.
- **Pre-release**: Manual QA on target devices, accessibility
  audit, and performance profiling MUST be completed.
- No known HIGH or CRITICAL severity bugs may exist in a release
  candidate. MEDIUM severity bugs MUST be documented with
  a remediation timeline.

## Governance

- This constitution supersedes all other development practices
  and guidelines in the project. In case of conflict, this
  document takes precedence.
- Amendments to this constitution require:
  1. A written proposal describing the change and its rationale.
  2. Review and approval by at least one project maintainer.
  3. A migration plan if existing code must be updated.
  4. Version increment following semantic versioning:
     - MAJOR: Principle removal or incompatible redefinition.
     - MINOR: New principle or materially expanded guidance.
     - PATCH: Clarifications, wording, or non-semantic fixes.
- Compliance with this constitution MUST be verified during code
  review. Reviewers MUST reference the relevant principle when
  requesting changes for constitutional compliance.

**Version**: 1.0.0 | **Ratified**: 2026-02-13 | **Last Amended**: 2026-02-13
