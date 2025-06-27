# S02: Add Anthropic token patterns to outgoing secret scan

**Goal:** Add an `anthropic-api-key` pattern to `scanOutgoingForSecrets` so that `sk-ant-oat01-*` (Claude Code OAuth) and `sk-ant-api03-*` (Anthropic API key) tokens are blocked before leaving the system.
**Demo:** After this: bun test ./src/lib/sanitizer.test.ts passes with new pattern assertions.

## Tasks
- [x] **T01: Added anthropic-api-key as 7th pattern in scanOutgoingForSecrets, blocking sk-ant-oat01-* and sk-ant-api03-* tokens from leaving the system** — Add one new pattern entry to `scanOutgoingForSecrets` in `src/lib/sanitizer.ts`, update the JSDoc comment count (6 → 7) and list, then add three test cases to the `scanOutgoingForSecrets` describe block in `src/lib/sanitizer.test.ts`.

### Steps

1. Open `src/lib/sanitizer.ts`. In `scanOutgoingForSecrets`, append a new entry after the `github-x-access-token-url` entry:
```ts
{
  name: "anthropic-api-key",
  regex: /sk-ant-[a-z0-9]+-[A-Za-z0-9_\-]{20,}/,
},
```
Pattern breakdown: `sk-ant-` (fixed prefix) + `[a-z0-9]+-` (type slug + version, e.g. `oat01-`, `api03-`) + `[A-Za-z0-9_\-]{20,}` (base64url token body, ≥20 chars to avoid false positives).

2. Update the JSDoc count comment from `Patterns included (6 total)` to `Patterns included (7 total)` and append `- anthropic-api-key: Anthropic API keys and OAuth tokens (sk-ant- prefix)` to the list.

3. Open `src/lib/sanitizer.test.ts`. Locate the `scanOutgoingForSecrets` describe block. Add three new test cases after the last existing test case:
  - Case 1: a realistic `sk-ant-oat01-` token → `blocked:true, matchedPattern:"anthropic-api-key"`
  - Case 2: a realistic `sk-ant-api03-` token → `blocked:true, matchedPattern:"anthropic-api-key"`
  - Case 3: token embedded in prose (e.g. `"Here is my token: sk-ant-api03-..."`)→ `blocked:true, matchedPattern:"anthropic-api-key"`

Use realistic token lengths (≥30 chars body) to match real tokens.

4. Run `bun test ./src/lib/sanitizer.test.ts` and confirm all tests pass.
  - Estimate: 20m
  - Files: src/lib/sanitizer.ts, src/lib/sanitizer.test.ts
  - Verify: bun test ./src/lib/sanitizer.test.ts
