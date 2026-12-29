# Step 04 — JavaScript and TypeScript testing

Date: 2026-12-29. Local training exercise; not a production application test.

## Scope and requirements

Accept integer quantities from 1 through 10 inclusive; reject other inputs. Expected results were reviewed before execution (the initial expectation for zero was corrected).

| Input | Expected | Final JS | Final TS |
|---|---|---|---|
| 0 | false | PASS | PASS |
| 1 | true | PASS | PASS |
| 5 | true | PASS | PASS |
| 10 | true | PASS | PASS |
| 11 | false | PASS | PASS |
| 2.5 | false | PASS | PASS |
| '5' (string) | false | PASS | PASS |

## Execution history

| Cycle | Passed | Failed | Not executed |
|---|---:|---:|---:|
| JS baseline | 7 | 0 | 0 |
| Intentional boundary defect | 3 | 1 | 3 |
| JS confirmation and regression | 7 | 0 | 0 |
| Initial TS runtime | 7 | 0 | 0 |
| Combined run before module fix | 7 | 0 | 7 |
| Final combined run | 14 | 0 | 0 |
| Total | 45 | 1 | 10 |

Seven unique scenarios; 56 planned assertion executions across these six cycles. Static checks are separate from assertion counts. An earlier silent run was unverified and excluded.

## Failure investigation

- Intentional defect: changing `<= 10` to `< 10` caused quantity 10 to return false instead of true. Node reported `ERR_ASSERTION`; execution stopped at the fourth assertion. Restoring the inclusive boundary produced seven passing assertions.
- Unexpected configuration regression: npm initialization declared `type: commonjs`, while the TS file used an ES module import. Static checking and JS assertions passed, but TS runtime failed with `SyntaxError: Cannot use import statement outside a module`; exit code 1. No TS assertions ran. Setting `type: module` and changing the JS import to ESM resolved the issue.

## Environment and reproducibility

Learner-reported Windows 11, Git Bash, Node.js 26.15.1, npm 11.21.3, TypeScript 7.1.2, @types/node 26.6.12. Local workspace `~/Desktop/qa-js-ts-practice` contains both validators, package.json, package-lock.json, tsconfig.json and .gitignore. Strict checking and noEmit enabled; NodeNext module settings; package type module.

In the existing local workspace, `npm ci` installs locked dependencies and `npm test` runs type checking, JS assertions and TS assertions in sequence. Clean-install verification has not been performed. Source and lockfile are not distributed in this documentation repository.

Reviewed TypeScript implementation:

```typescript
function isValidQuantity(quantity: unknown): boolean {
  return (
    typeof quantity === 'number' && Number.isInteger(quantity) && quantity >= 1 && quantity <= 10
  );
}
```

Both scripts use `node:assert/strict` and seven `assert.equal` checks. The JS implementation uses `Number.isInteger(quantity) && quantity >= 1 && quantity <= 10`.

## Final evidence

```text
> tsc --noEmit
> node quantityValidator.js
All 7 assertions passed.
> node quantityValidator.ts
All 7 typescript assertions passed.
0
```

Final status: PASS for the tested scope. Evidence consists of learner terminal output and reviewed source/configuration; no independent rerun. Coverage is limited to seven inputs, not exhaustive validation. This exercise demonstrates foundational JS/TS testing, not advanced proficiency.

## Professional GitHub profile acceptance

Date: 2026-12-29. Target: [hermit-codes](https://github.com/hermit-codes).

| ID | Check | Result |
|---|---|---|
| PROF-001 | README displayed | PASS |
| PROF-002 | Introduction rendered | PASS |
| PROF-003 | Eight QA badges rendered | PASS |
| PROF-004 | Four language/runtime badges rendered | PASS |
| PROF-005 | Four development tool badges rendered | PASS |
| PROF-006 | Featured project displayed | PASS |
| PROF-007 | Metrics table rendered | PASS |
| PROF-008 | Portfolio hyperlinks displayed | PASS |
| PROF-009 | Professional development section rendered | PASS |
| PROF-010 | Learning roadmap rendered | PASS |
| PROF-011 | Six hyperlink destinations (learner-reported) | PASS |
| PROF-012 | QA portfolio pinned | PASS |

12/12 checks passed; no defects identified in the defined scope. Evidence: reviewed screenshots, learner-reported hyperlink results and terminal output. No independent browser execution or cross-browser testing. Profile commit `4baf8eb5253fa1ff87b2ca206029c5b7ac478748` matched remote main; working tree clean. These checks are separate from JS/TS assertion totals. Subsequent certificate link additions require separate verification.
