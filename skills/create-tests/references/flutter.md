# Flutter tests

`flutter test` unit and widget tests. This guide does not cover `integration_test`.

Harnesses, mocks, and fixtures are defined in the **current repository**. Follow those. Use the mock library neighboring tests already use (for example `mockito` or `mocktail`).

## Spec location

- Default to `test/`, mirroring `lib/`, with a `*_test.dart` filename (`lib/calculator.dart` → `test/calculator_test.dart`).
- If the repo already co-locates tests, follow that instead.
- Extend an existing file when the unit already has one.

## Test file structure

Match naming, nesting, and assertion style of neighboring tests in the same spec file. Neighboring tests win. Extend the existing hierarchy; do not assume every function gets its own `group`.

When neighbors are flat, stay flat. Use one inner `group` per public function, or per single interactive widget, only when the file has no hierarchy to extend.

Example for a new `calculator.dart` spec with `sum`, `difference`, `product`, `quotient`:

```dart
group('Calculator', () {
  group('sum', () { /* ... */ });
  group('product', () { /* new tests go here */ });
});
```

Cases are `test` for units and `testWidgets` for widgets:

```dart
testWidgets('shows the total', (tester) async {
  await tester.pumpWidget(/* app or widget under test */);
});
```

- **Library / type** — When nesting, the outer `group` names the library or type under test (for example `'Calculator'`).
- **Function or unit** — When neighbors already nest by function, put new tests in that function's block (for example `group('product', ...)` inside `group('Calculator', ...)`).
- **Scenarios** — Follow neighbor nesting for related cases (for example `when logged in`, validation errors, happy path).

## Run

Run `flutter test` on the spec path, or the project's test script when it wraps that command.
