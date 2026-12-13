# Vitest

Vitest harnesses, mocks, and fixtures are defined in the **current repository** (for example `.cursor/rules/testing.mdc`). Follow those for setup, module mocks, and shared utilities.

## Spec location

Co-located `__tests__` or `*.spec.ts(x)` per project convention. Extend an existing file when the unit already has one.

## Test file structure

Match naming, nesting, and assertion style of neighboring tests in the same spec file. Neighboring tests win. Extend the existing hierarchy; do not assume every function gets its own `describe`.

When neighbors are flat, stay flat. Use one inner `describe` per exported function, or per single interactive unit, only when the file has no hierarchy to extend.

Example for a new `calculate.ts` spec with `sum`, `difference`, `product`, `quotient`:

```typescript
describe('calculate', () => {
  describe('sum', () => { /* ... */ });
  describe('product', () => { /* new tests go here */ });
});
```

- **Module / file** — When nesting, the outer `describe` names the file or module under test (for example `'calculate'`).
- **Function or unit** — When neighbors already nest by function, put new tests in that function's block (for example `describe('product', ...)` inside `describe('calculate', ...)`).
- **Scenarios** — Follow neighbor nesting for related cases (for example `when logged in`, validation errors, happy path).

## Run

Use the project's Vitest command.
