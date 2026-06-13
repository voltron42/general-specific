# Clojure Testing Philosophy

## Unit Tests

Test individual namespaces in isolation.

- **1:1 Namespace Mapping**: `src/<project>/domain/user.clj` ↔ `test/<project>/domain/user_test.clj`
- **Mock All Dependencies**: Mock any imports from other namespaces to isolate the unit
- **Granular Coverage**: Simple wrappers (1–2 tests); complex logic (comprehensive tests)
- **Metadata Tag**: Tag each deftest with `^:unit` for test filtering
- **Location**: `test/<project_name>/`

## Integration Tests

Test multiple namespaces and external resources working together.

**External Resource Tests** (`integration-test/<project_name>/external/`)
- Real file I/O, databases, APIs
- Smoke tests + sanity checks that mocks match reality

**End-to-End Tests** (`integration-test/<project_name>/end_to_end/`)
- Multi-namespace workflows with mocked externals
- Practical user stories and realistic application flows
- **Metadata Tag**: Tag each deftest with `^:integration` for test filtering

## Test Filtering

Via Leiningen `:test-selectors` (requires deftest metadata tags):

```bash
lein test                           # Unit tests only (default)
lein test :unit                     # Unit tests (explicit)
lein test :integration              # Integration tests only
```

## Coverage Commands

```bash
lein cloverage                      # Unit test coverage (default)
lein cloverage --selector :unit     # Unit test coverage (explicit)
lein cloverage --selector :integration  # Integration test coverage
```

## Implementation Discipline: Test ASAP (Automatic)

Every function is implemented and tested in a single, continuous action. This is not "test first"—it's **immediate** "test after" implementation.

**When implementing any Clojure function:**
1. Write the function
2. Write unit tests immediately after (same action)
3. Verify tests pass
4. Consider the work complete only when both code and tests are done

**Tests must verify:**
- Expected behavior for valid inputs
- Edge cases and error conditions
- All dependencies are mocked
- Follow 1:1 namespace mapping

**Do not separate "write code" from "write tests"**—they are one continuous step.

## Test Precision Specification (Refined)

These rules refine the original Test Precision concept using lessons from the violations report and review feedback.

Rule order is organizational only and does not indicate priority; all rules are mandatory and equally enforceable.

### Rule 1: Single Scenario, Multi-Step Allowed

- A `deftest` should cover one function/behavior family.
- Each `testing` block should cover exactly one scenario in natural language.
- Multi-step workflows are valid when they are one scenario (for example: insert -> query -> validate in integration tests).
- Related redundant `deftest` declarations should be consolidated into one `deftest` with multiple `testing` blocks.

### Rule 2: Explicit Inputs and Outputs

- Every test must make inputs explicit in the setup section.
- Expected outputs must be explicit and exact.
- Do not use implicit expectations like "contains key" when the full structure is known.

### Rule 3: No Conditional Test Flow

- No `if`/`when` branching inside tests for pass/skip behavior.
- Only `try`/`catch` for explicit exception-path assertions is allowed.
- No fake-pass patterns like `(is true "SKIPPED: ...")`.
- For integration tests, infrastructure preconditions must fail loudly instead of silently skipping.

### Rule 4: Exact Assertions by Default

- Use exact equality assertions (`=`) for values and structures.
- Partial/substring assertions (`str/includes?`) are prohibited unless output is intentionally non-deterministic and that non-determinism is explicitly documented in the test.
- Exception tests must assert exact exception class, exact message, and exact ex-data contract.

### Rule 5: Full Collection and Map Validation

- For collections: assert exact count and exact element values.
- For maps: assert exact key set and exact value per key.
- Readability pattern for larger maps is preferred:

```clojure
(let [result (fn-under-test ...)
			{:keys [a b c]} result]
	(is (= #{:a :b :c} (set (keys result))))
	(is (= expected-a a))
	(is (= expected-b b))
	(is (= expected-c c)))
```

- For list/vector tails when only first N are expected, assert no extras explicitly (for example with `drop`).

### Rule 6: Error Visibility and Log Capture

- Errors must not be swallowed after logging.
- Capture console/log output in tests when needed, then assert exact messages.
- Re-throw or propagate errors unless the test is explicitly asserting error handling.

### Rule 7: Test Documentation and Step Clarity

- Each `testing` block description should state the scenario in plain language.
- For complex tests, add brief step comments (setup, act, assert).
- Keep descriptions specific enough to diagnose failures quickly.

## Progress Review Rubric (Concept -> Implementation)

Use this checklist to evaluate precision adoption in any namespace:

1. **Concept Alignment**: Test follows Rules 1-7 above.
2. **Structural Alignment**: Unit/integration tags and file placement are correct.
3. **Assertion Alignment**: No partial assertions where exact structure is known.
4. **Flow Alignment**: No conditional pass/skip branches in tests.
5. **Fixture Behavior Alignment**: Fixture behavior does not hide failures or silently skip scenario execution.
6. **Redundancy Check**: No duplicate tests or logically redundant assertions.
7. **Coverage Quality**: Cases are explicit, deterministic, and scenario-focused.

If any item fails, the test is not precision-complete and should be refactored before closure.
