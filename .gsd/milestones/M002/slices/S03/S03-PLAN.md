# S03: the-forgotten-polymath Cutover

**Goal:** Cut over the-forgotten-polymath/the-forgotten-polymath from @claude GitHub Actions to Kodiai GitHub App with immediate usability: install, webhook wire-up, and smoke tests.
**Demo:** Cut over the-forgotten-polymath/the-forgotten-polymath from @claude GitHub Actions to Kodiai GitHub App with immediate usability: install, webhook wire-up, and smoke tests.

## Must-Haves


## Tasks

- [x] **T01: 13-the-forgotten-polymath-cutover 01** `est:1min`
  - Cut over the-forgotten-polymath/the-forgotten-polymath from @claude GitHub Actions to Kodiai GitHub App with immediate usability: install, webhook wire-up, and smoke tests.

Purpose: Ensure devs can keep using @claude (alias) and get inline-thread replies and contextual answers.
Output: A cutover runbook and verified installation/webhook delivery.
- [x] **T02: 13-the-forgotten-polymath-cutover 02** `est:10 min`
  - Turn off the old @claude GitHub Actions workflows and validate Kodiai provides at least equivalent developer experience.

Purpose: Eliminate sandbox-posting failures and consolidate to a single system.
Output: Old workflows removed and smoke-tested parity.
- [x] **T03: 13-the-forgotten-polymath-cutover 03** `est:8 min`
  - Create a concise the-forgotten-polymath-specific ops runbook covering the new Kodiai behavior, common failure modes, and how to gather evidence.

Purpose: Keep maintainers self-sufficient after cutover.
Output: Runbook for the-forgotten-polymath operators.

## Files Likely Touched

- `docs/runbooks/the-forgotten-polymath-cutover.md`
- `docs/runbooks/the-forgotten-polymath-ops.md`
