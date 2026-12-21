# Step 03 — Manual Testing Summary

**Review date:** 2026-12-21
**Testing period:** 2026-12-15 through 2026-12-20
**Project:** QA & Test Automation Engineering
**Context:** Personal QA portfolio and authorized practice applications

## 1. Objective

Develop practical manual testing, test design, exploratory testing,
defect reporting and technical investigation skills as a foundation
for automated testing.

## 2. Applications and Scope

| Application | Tested scope |
|---|---|
| Sauce Demo | Authentication, session behavior, inventory sorting, shopping cart and checkout |
| The Internet | Broken image reproduction and HTTP network investigation |

Testing was performed against public practice applications.
No production release or commercial testing engagement is claimed.

## 3. Test Design and Execution Techniques

- Positive and negative functional testing
- Equivalence partitioning
- Boundary value analysis
- Decision table testing
- State transition testing
- End-to-end testing
- Smoke testing
- Selective regression testing
- Risk-based exploratory testing
- Defect reproduction and network investigation

Expected behavior was treated as an assumption where formal
requirements were unavailable.

## 4. Execution Summary

| Execution category | Passed | Failed | Blocked | Total |
|---|---:|---:|---:|---:|
| Authentication scenarios | 6 | 0 | 0 | 6 |
| Additional functional and test design scenarios | 16 | 0 | 0 | 16 |
| SMOKE-001 | 4 | 0 | 0 | 4 |
| REG-001 | 13 | 0 | 0 | 13 |
| Total planned scenario executions | 39 | 0 | 0 | 39 |

- Unique reusable test cases: 13
- Unique test scenarios: 22
- Reusable test suites: 2
- Final planned execution pass rate: 100% (39/39)

Smoke and regression executions reuse existing test scenarios.
They are not counted as additional unique test cases.

Supplementary verification, exploratory interactions, defect
reproduction attempts and hypothetical assessment exercises are
excluded from the planned execution totals.

Final verdicts reflect reviewed expected and actual results.
Some initial verdict classifications were corrected during peer review.

## 5. Exploratory Testing

EXP-001 investigated shopping cart and checkout integrity.

| Finding category | Count |
|---|---:|
| Completed exploratory sessions | 1 |
| Usability concerns / requirement questions | 2 |
| Coverage limitations | 1 |
| Confirmed defects | 0 |

The observed interface did not provide a way to select multiple
units of the same product or edit product quantities in the cart.

These observations were documented as requirement questions and
coverage limitations rather than confirmed functional defects.

## 6. Defect Reporting

| ID | Description | Reproducibility | Classification |
|---|---|---|---|
| DEF-001 | Two of three images fail to render | 3/3 refresh attempts | Intentional training defect |

Chrome DevTools network investigation identified two HTTP 404
responses associated with failed image requests.

The immediate retrieval failure was identified, but the underlying
root cause was not established.

Severity and proposed priority were classified as Low within the
hypothetical training context.

No upstream issue was submitted and no fix or confirmation test
was performed.

No unexpected production defects are claimed.

## 7. Evidence and Limitations

- Results are learner-reported and reviewed against expected behavior.
- Test definitions and execution records are version controlled.
- Screenshots and network exports were not captured.
- Exact browser versions and execution OS were not recorded.
- Smoke and regression exercises used simulated development changes.
- No actual new build or source-code modification was verified.
- Formal application requirements were limited.
- Cross-browser, accessibility, performance and comprehensive
  security testing were outside the tested scope.
- Multiple-unit product pricing could not be exercised through
  the observed interface.

Passing the selected scenarios does not establish that either
application is defect-free or production-ready.

## 8. Learning Outcomes

The learner completed practical testing and a knowledge review
covering testing fundamentals, test design, execution strategies,
defect reporting and technical investigation.

Foundational understanding was demonstrated through independent
answers, practical execution, guided exercises and retention checks.

Areas for continued development include:

- Independent test design and coverage analysis
- Accurate expected-result calculations
- Smoke, confirmation and regression testing distinctions
- Ambiguous requirements and test assumptions
- Evidence-based severity and priority classification
- Root cause investigation

AI assistance was used for test design guidance, peer review,
documentation and learning support. Actual test execution and
reported observations were supplied by the learner.

The assessment supports progression toward Python-based test
automation with continued reinforcement of manual QA concepts.
It does not establish mastery, formal certification or professional
employment experience.

## 9. Related Portfolio Artifacts

- [Reusable test cases](sauce-demo/test-cases.md)
- [Authentication summary](sauce-demo/test-summary.md)
- [Execution records](sauce-demo/executions/)
- [Smoke suite](sauce-demo/suites/smoke-suite.md)
- [Regression suite](sauce-demo/suites/regression-suite.md)
- [Exploratory charter](sauce-demo/exploratory/EXP-001-charter.md)
- [Exploratory observations](sauce-demo/exploratory/observations.md)
- [DEF-001 defect report](the-internet/defects/DEF-001-broken-images.md)
- [Credentials](../certifications.md)

## 10. Conclusion

The planned manual testing exercises and knowledge review have
been completed.

The portfolio demonstrates foundational manual QA skills through
documented practice, reviewed execution evidence and technical
investigation.

The next technical learning phase is the QA automation environment
and Python for testing, following formal Step 03 checkpoint closure.

## 11. Preliminary Career Alignment

A preliminary junior QA job requirements review was conducted
on 2026-12-21 during the learning session.

The discussion considered manual QA, software testing and junior
Selenium automation roles.

Relevant skill areas include:

| Skill area | Roadmap alignment |
|---|---|
| Manual testing and defect reporting | Steps 02–03 |
| Python programming | Step 04 |
| pytest | Step 05 |
| Selenium WebDriver | Step 06 |
| Maintainable automation frameworks | Step 07 |
| REST API testing and Postman | Step 09 |
| SQL and database validation | Step 10 |
| CI/CD, Jira and Agile | Step 11 |

No curriculum changes are proposed at this checkpoint.
ISTQB remains deferred.

This is a preliminary learning alignment record, not a verified
vacancy register, comprehensive labor-market analysis or claim
of employment eligibility. Specific advertisements should be
independently verified during the job application phase.
