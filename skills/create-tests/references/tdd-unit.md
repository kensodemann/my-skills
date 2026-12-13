# TDD-style unit tests

Jasmine, Jest, Mocha, Karma, and similar `describe` / `it` unit runners. Follow the runner the spec and package already use. Do not introduce Vitest or Flutter APIs.

Use that runner's existing imports and globals. Match neighboring setup (for example Angular `TestBed`) instead of prescribing one.

## Spec location

Use the repo's spec filename and folder (`*.spec.ts`, `*.test.js`, or whatever neighboring tests use). Extend an existing file when the unit already has one.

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

Run that package's unit-test script (for example `ng test`, `jest`, or `npm test`).
