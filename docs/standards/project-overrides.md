# Shopfloor coding rules

These rules take precedence over the shared references.

- Shopfloor ships a TypeScript library and CLI. Skip React and UI guidance.
- Keep decisions pure and put IO in a thin shell. Follow the
  [placement rules](../../CONTEXT.md#pure-core-io-shell).
- When extracting a helper, place it directly below its caller. Name it for
  what it decides or produces, such as `parseArgs`. Split unrelated responsibilities
  by their reasons to change. Line count alone does not justify a new file.
- Document rejected alternatives and deliberate asymmetries at the declaration
  so reviewers can see why a guardrail works the way it does.
- Follow [Shopfloor's testing conventions](../testing.md). Colocate Vitest
  tests, test decisions without IO mocks, and test the shell wiring separately.
