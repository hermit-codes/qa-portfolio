# QA & Test Automation Engineering — ROADMAP

**Career targets:** Junior QA Analyst, Software Tester, Junior Selenium QA Test Engineer, Junior QA Automation Engineer\
**Primary stack:** Python, Selenium WebDriver 4, pytest, Postman, SQL, Git, GitHub Actions\
**Learning method:** Test Automation University (TAU), ISTQB CTFL, practical QA, AI-assisted development\
**Status as of 2026-12-15:** Step 01 completed; Step 02 next; TC-001 executed and passed (learner-reported); TC-002 not executed.\
**GitHub:** `hermit-codes` | **Local workspace:** `~/projects` (verify before use)

## How to use this roadmap

This file is the source of truth for our ChatGPT Project. Follow the numbered steps in order, one manageable activity at a time. Resume from the last verified checkpoint, not from the beginning. A step may take several sessions; no daily quotas or fixed deadlines. Complete course quizzes required for certificates, but do not add mandatory learning notes, syntax drills or unrelated assignments. Record professional work products, not lecture transcripts.

For each step: explain the immediate objective, give one practical action, review my actual evidence, help with mistakes, and identify the next action. Do not mark steps complete based on plans, generated code or unexecuted tests. Keep the progress record in `qa-portfolio/PROGRESS.md`; commit meaningful verified changes. When a chat ends, provide the exact next checkpoint and any relevant file paths. Keep personal information, credentials, private exam results and health details out of public repositories.

**Order:** establish portfolio → learn and test manually → automate existing tests → build the first automation framework → build and test QualityDesk → API/SQL → CI and professional workflows → certification and employment → broader projects. ISTQB study and TAU certificates run alongside practical work; job applications and appropriate open-source contributions can begin earlier. Do not wait to build every app or finish all TAU tracks.

## Progress checklist

- [x] 01 — Establish the QA portfolio and preserve TC-001
- [ ] 02 — Manual authentication testing and TAU foundations (current)
- [ ] 03 — Test design, exploratory testing and defect reporting
- [ ] 04 — QA automation environment and Python for testing
- [ ] 05 — pytest fundamentals
- [ ] 06 — Selenium browser automation
- [ ] 07 — Publish a maintainable Selenium automation framework
- [ ] 08 — QualityDesk: AI-assisted development and QA lifecycle
- [ ] 09 — API testing with Postman and Python
- [ ] 10 — SQL and database validation
- [ ] 11 — CI/CD, Jira, Agile and release validation
- [ ] 12 — ISTQB CTFL certification preparation and exam
- [ ] 13 — Open-source contributions and job applications
- [ ] 14 — Advanced testing, remaining TAU tracks and applications

## 01 — Establish the QA portfolio (start today)

**01.1 Audit existing tools and repositories.** In Bash, run the following read-only commands and share the output (redact any sensitive details):

```bash
printf '\n--- Development tools ---\n'
git --version
gh --version
gh auth status
code --version
printf '\n--- Workspace ---\n'
ls -ld "$HOME/projects" "$HOME/projects/qa-portfolio" 2>/dev/null
printf '\n--- GitHub account ---\n'
gh api user --jq .login
printf '\n--- Existing QA repository ---\n'
gh repo view hermit-codes/qa-portfolio --json name,url,visibility,defaultBranchRef
```

If a command fails, report it; do not reinstall tools or create a duplicate repository. No secrets or tokens should be printed or shared. Confirm the actual GitHub account and local path. The last command may legitimately fail if the repository does not exist. Distinguish missing repo from authentication/network errors.

**01.2 Design and establish `qa-portfolio`.** Reuse existing repository if present; inspect its status, files and remotes first. If absent, create a repository with user approval and configure the local Git/SSH workflow. Start with the following lightweight structure (create files only when needed):

```text
qa-portfolio/
├── README.md
├── ROADMAP.md
├── PROGRESS.md
├── certifications.md
├── manual-testing/
│   └── sauce-demo/
│       ├── test-plan.md
│       ├── test-cases.md
│       ├── executions/
│       │   └── 2026-12-15-authentication.md
│       └── defects/
└── templates/
    ├── test-case.md
    ├── test-execution.md
    └── defect-report.md
```

`certifications.md` records professional course certificates and qualifications only, never login credentials. README describes purpose, scope, how to navigate the portfolio, practice environments, and honest AI assistance. Add a suitable license for original work if desired; do not redistribute TAU course material or proprietary test artifacts. Keep private or sensitive screenshots out of Git history. Empty directories can wait until they contain files.

**01.3 Record the existing test.** Separate the reusable test definition from its execution record. Use the following verified conversation details (not an independently reproduced result):

| Field | TC-001 definition |
|---|---|
| ID | TC-001 |
| Application | Sauce Demo, https://www.saucedemo.com/ |
| Feature | Authentication |
| Title | Successful login with valid credentials |
| Type | Positive functional, manual |
| Precondition | Logged out; login page accessible |
| Data | `standard_user` / `secret_sauce` (public demo credentials) |
| Steps | Enter username and password; click Login |
| Expected | User is authenticated and redirected to the inventory page |

| Field | Execution record |
|---|---|
| Date | 2026-12-15 (conversation date) |
| Browser | Chrome; exact version not recorded |
| OS | Not recorded for this execution; confirm if needed |
| Actual | After entering the username and password, the user was directed to the inventory page |
| Status | PASS — learner-reported |
| Observations | No unexpected behavior or visual issues reported |
| Evidence | Learner's written report; no screenshot captured/provided |

No defects found in this particular execution does not mean the whole application is defect-free. Do not invent screenshots or browser versions. Link future automated tests to these case IDs.

**01.4 Commit and push.** Review `git status`, diffs, paths and content; commit with a message such as `docs: establish QA portfolio and record first test`. Verify the remote push. Create no other repositories yet.

**Exit checkpoint:** README and progress tracker exist, TC-001 is recorded and pushed, and TC-002 is explicitly pending. Then start Step 02.

## 02 — Manual authentication testing and TAU foundations

**02.1 TAU:** [Setting a Foundation for Successful Test Automation](https://testautomationu.applitools.com/setting-a-foundation-for-successful-test-automation/). Continue from actual course progress; it is an automation strategy course, not a complete manual QA course. Complete its required quizzes and obtain the issued certificate if available. Apply one concept at a time. See the certificate workflow below.

**02.2 ISTQB:** [Official CTFL v4.0 syllabus and sample exams](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/). Study Chapter 1 (Fundamentals of Testing) in small sections alongside the tests. Learn test objectives, testing vs debugging, QA vs testing, errors/defects/failures, testing principles and traceability.

**02.3 Execute one test at a time** on Sauce Demo. Define expected behavior before execution. Reset to a known state between cases. Record actual results, browser and version where practical, date and status (Pass/Fail/Blocked/Not run). Only mark cases passed from actual observations.

| ID | Scenario | Expected outcome | Initial status |
|---|---|---|---|
| TC-001 | Valid login | Inventory page | Passed, reported |
| TC-002 | Incorrect password | Access denied, error, remain on login page | Not run |
| TC-003 | Empty username | Required-field feedback, no login | Not run |
| TC-004 | Empty password | Required-field feedback, no login | Not run |
| TC-005 | Locked-out demo user | Access denied, appropriate feedback | Not run |
| TC-006 | Logout | Return to login page, session no longer grants access | Not run |

Next activity after Step 01: TC-002 using `standard_user` and `wrong_password`; copy exact error if shown. Discuss why a negative test can pass. Test the rest sequentially; do not prefill outcomes.

**Exit checkpoint:** authentication suite and execution report published; foundation course status and credential recorded accurately; ISTQB Chapter 1 applied in practice.

## 03 — Test design, exploratory testing and defect reporting

**03.1** Read CTFL Chapter 2 (testing in the SDLC), Chapter 3 (static testing), and relevant Chapter 4 sections (test analysis/design). Practice reviewing ambiguous requirements and designing expected results independent of implementation.

**03.2** Extend Sauce Demo coverage: inventory, sorting, cart and checkout. Use equivalence partitioning, boundary values, decision tables, state transitions, smoke/regression testing and a risk-based exploratory charter. Where no documented requirement exists, label your expected behavior as an assumption or question. Test another authorized practice app such as [The Internet](https://the-internet.herokuapp.com/) to gain experience with unfamiliar interfaces.

**03.3** Create concise defect reports for verified findings only: title, environment, preconditions, steps, expected, actual, reproducibility, evidence, severity and suggested priority. If no defects are found, report that honestly; use a clearly labeled intentionally broken local fixture later to practice reporting. Learn severity vs priority, triage, retesting and regression. Track real defects in an appropriate issue tracker; avoid spamming public demo maintainers.

**03.4** Write a small test summary with scope, run counts, failures, blockers, limitations and residual risks. Begin reviewing actual junior QA job requirements. Apply to appropriate manual QA/UAT roles when able to demonstrate relevant skills; no need to wait for certification or automation.

**Exit checkpoint:** independently design and execute a small suite, explain its coverage and write a useful defect report (real or clearly labeled practice).

## 04 — QA automation environment and Python for testing

**04.1** Audit Python, pip, virtual environment support, browsers, VS Code profiles/extensions, Git and existing repositories. Use a supported Python version compatible with the selected dependencies; do not replace Ubuntu's system Python or globally install project packages. Create a separate `QA & Test Automation` VS Code profile, reuse preferred editor appearance, and install only necessary extensions (Python, Pylance, Python Debugger, optionally Ruff, Markdown and EditorConfig). Inspect settings before editing. Use profile-specific user `settings.json` and repository-local configuration; preserve other profiles.

**04.2 TAU:** [Python Programming](https://testautomationu.applitools.com/python-tutorial/index.html) (Python for test automation). Learn variables, strings, collections, conditions, loops, functions, modules, exceptions and file/data handling through test data and assertions. Do not start a separate Python bootcamp. Complete course requirements for a certificate; use docs and AI help as needed.

**04.3** Create `selenium-pytest-automation` only when ready to write tests (may occur in Step 05); establish `.venv`, `.gitignore`, README and reproducible dependency configuration. Confirm interpreter selection. Record actual tool versions.

**Exit checkpoint:** a working isolated test environment and ability to read, adapt and run small Python testing scripts.

## 05 — pytest fundamentals

**TAU:** [Introduction to pytest](https://testautomationu.applitools.com/pytest-tutorial/).

Create and run meaningful assertions against small local testable functions/data; learn collection, fixtures, parametrization, markers and failure output. Practice predicting expected results before running. Deliberately break a local assertion/fixture, distinguish code defect from test defect, fix and rerun. Use `python -m pytest` from the project environment. Record the earned certificate when issued.

**Exit checkpoint:** a runnable repository with repeatable tests, a passing and deliberately failing example investigated, and an explanation of assertions/fixtures.

## 06 — Selenium browser automation

**TAU:** [Selenium WebDriver with Python](https://testautomationu.applitools.com/selenium-webdriver-python-tutorial/).

Use current [Selenium documentation](https://www.selenium.dev/documentation/) for installation and API differences; older TAU examples may need updating. Use Selenium Manager where supported. Begin with TC-001, then TC-002, then other suitable manual cases. Learn DOM, IDs, CSS selectors, XPath, explicit waits, alerts, frames, windows, screenshots, Chrome/Firefox/Edge compatibility and browser cleanup. Use independent test setup and meaningful assertions; avoid arbitrary sleeps and brittle locators. Practice complex interactions on designated demo pages. Do not run high-volume automation against shared public sites.

**Exit checkpoint:** reliable automated authentication tests, actual execution evidence, and ability to explain and troubleshoot the critical code. Record TAU certificate if earned.

## 07 — Publish a maintainable Selenium automation framework

Build on `selenium-pytest-automation`; no additional framework from scratch unless justified.

```text
selenium-pytest-automation/
├── README.md
├── pyproject.toml
├── requirements.txt           # or a consistent dependency/lock strategy
├── conftest.py
├── pages/                     # page objects only where useful
├── tests/
│   ├── test_login.py
│   ├── test_inventory.py
│   └── test_checkout.py
├── test_data/
├── docs/
└── .github/workflows/         # add in Step 11 or earlier if ready
```

Keep dependency configuration consistent, not duplicate manually maintained lists. Add configurable browser, headless mode, fixtures, parameterization, failure diagnostics, smoke/regression markers, test IDs and reproducible instructions. Ensure no passwords/tokens are committed; demo public data is clearly labeled. Distinguish application bugs, test bugs and environmental failures. Run Chrome and Firefox where available; document unsupported browsers honestly. Prefer local controlled fixtures for frequent CI; live demo tests may be opt-in. Publish actual results rather than claiming coverage without execution.

**Exit checkpoint:** a reviewer can clone, install and execute the tests using the README; learner can explain the design and independently modify at least one test with documentation/AI assistance.

## 08 — QualityDesk: AI-assisted development and QA lifecycle

Create `qualitydesk` only now (or after Step 03 if a small local test target is needed, without delaying automation). Proposed stack: Python, Flask, Jinja templates, HTML/CSS, SQLite, pytest, Selenium. No React or framework course required. Verify versions and compatibility before setup. Keep local-first and minimal; use production-appropriate serving/security only when distribution warrants it.

For each feature follow this loop:

1. Learner decides the user need and expected behavior; clarify acceptance criteria together.
2. Learner proposes positive, negative and edge cases before implementation; AI helps refine them.
3. AI proposes a small implementation/diff and explains key files, tradeoffs and risks. Learner approves and runs it; no opaque code dumps or unrelated rewrites.
4. Learner manually tests against requirements, records results and reports actual defects. AI reviews independent test design, not just the implementation it generated.
5. Reproduce and diagnose failures, fix narrowly, add a regression test and rerun. Include unit/integration tests as appropriate, not only Selenium.
6. Review diffs, tests, safety and docs; commit a verified improvement. Release only when installation, core behavior and known risks have been assessed.

Initial release scope: create/list test cases, validate required fields, record status and actual result, persist data, search/filter, export reports. Add defect management and REST API when the need is clear. Use temporary test databases and synthetic data; keep user data safe. Use the QA portfolio's conventions and apply ISTQB static review, traceability and risk concepts. Do not claim production readiness without evidence. AI assistance is a workflow, not a replacement for ownership.

**Exit checkpoint:** small usable release with actual manual and automated tests, README, known limitations and versioned changes. No need for v1.0 before starting API testing.

## 09 — API testing with Postman and Python

TAU courses in order:

1. [Exploring Service APIs through Test Automation](https://testautomationu.applitools.com/exploring-service-apis-through-test-automation/)
2. [API Test Automation with Postman](https://testautomationu.applitools.com/postman-tutorial/)
3. [API Testing in Python](https://testautomationu.applitools.com/python-api-testing/)

Practice HTTP methods, status codes, JSON, headers, authentication, validation, positive/negative requests, schema/business rules, test isolation and data cleanup. Use authorized demo [Restful Booker](https://restful-booker.herokuapp.com/) or a local equivalent, plus QualityDesk API when available. Avoid destructive/high-volume requests on shared services. Establish `api-test-automation` with sanitized Postman collections, example environment variables, Python API tests and README; no tokens or secrets. Record issued TAU certificates after each course.

**Exit checkpoint:** manually execute, automate and explain API tests including negative scenarios; publish reproducible evidence.

## 10 — SQL and database validation

Resource: [SQLBolt](https://sqlbolt.com/) plus SQLite documentation. Learn SELECT, WHERE, ORDER BY, JOIN, aggregation, constraints, transactions and basic CRUD in disposable test databases. Validate that API and UI operations produce correct database records, and invalid operations do not corrupt state. Use seeded SQLite fixtures and safe cleanup. Add SQL samples and validation tests to the relevant existing repositories. Do not touch real user data. HTTPInspector and SQLiteExplorer are later application opportunities, not prerequisites.

**Exit checkpoint:** demonstrate independent read queries, integrity checks and UI/API/database consistency tests.

## 11 — CI/CD, Jira, Agile and release validation

Study CTFL Chapters 5 (managing test activities) and 6 (test tools). TAU: [Test Automation in DevOps](https://testautomationu.applitools.com/test-automation-in-devops/index.html) when ready. Add GitHub Actions to run deterministic tests on push/PR, publish reports/screenshots on failures, and document actual pipeline results. Learn Jenkins concepts later; no requirement to run a large server. Practice issue lifecycle, acceptance criteria, risk/priority, backlog and simple sprint/review/retrospective workflow. Use GitHub Issues and optionally a Jira practice workspace; distinguish personal simulated workflow from commercial experience. Review security, reliability, accessibility and basic performance risks before release. Use branches and PRs for meaningful changes and Conventional Commits.

**Exit checkpoint:** green repeatable CI on controlled tests, one investigated failure, a documented release assessment and a practical issue lifecycle example.

## 12 — ISTQB Foundation certification

Prepare throughout Steps 02–11. Official [CTFL v4.0 page](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) provides syllabus (v4.0.1 at review), sample questions and exam information. Study all six chapters, including techniques/learning objectives not covered by practical projects. Use official sample exams, explain missed answers and revisit weak topics. Avoid exam dumps or assistance on a live exam. Standard exam: 40 questions, 26 correct to pass (65%), 60 minutes; verify current rules/provider before booking. Personal readiness target: consistent 80%+ on fresh practice sets, not an official requirement. Confirm fees, provider, identity requirements and any accommodations before payment. Self-study is valid preparation. Register when ready; certification is earned only after passing the official exam. If unsuccessful, review gaps without restarting the whole roadmap.

**Exit checkpoint:** actual exam result recorded privately, and only if passed add the official ISTQB credential to LinkedIn. Continue applications regardless of exam scheduling.

## 13 — Open-source contributions and job applications

Start earlier when practical. Find a project with clear contribution guidelines and an issue you can reproduce locally. Verify versions and permissions, search duplicates, report genuine findings with minimal repro, confirm a fix, or contribute a regression test/documentation improvement. Ask maintainers before major changes. Avoid unsolicited bulk AI-generated reports or PRs. Track actual issue/PR links and outcomes; an open PR is not a merged contribution. Use local, authorized targets only.

Maintain a compact job-skill matrix based on actual ads (Selenium, Python/Java, pytest, selectors, waits, API, SQL, Git, CI, Jira, Agile). Apply to suitable junior/manual roles when Step 03 skills are demonstrable and Selenium roles when Steps 06–07 skills are demonstrable; strengthen API/SQL/CI for listings requiring them. Review geography, education, experience and employment eligibility. Verify recruiters and never pay for a promised job. Use truthful résumé bullets distinguishing personal projects, open-source work and employment. Practice interviews by explaining an actual test, a failure investigation and a design decision without relying on AI during assessments that prohibit it.

**Exit checkpoint:** polished GitHub README and pinned work, LinkedIn credentials and skills grounded in evidence, actual applications submitted when appropriate, and at least one genuine contribution attempted or completed with status recorded. Employment is not guaranteed; continue improving in response to feedback.

## 14 — Advanced QA and application backlog

Expand one specialty at a time. Explore the [TAU learning paths](https://testautomationu.applitools.com/learningpaths.html) and choose relevant current courses in Playwright, accessibility, visual testing, performance, mobile, advanced Selenium/Grid, and AI-assisted testing. Later explore Java, JavaScript, C#, Ruby and other tracks if useful. Completing all tracks is an optional long-term ambition; the live catalog may change. The path page's complete list was not accessible during this roadmap review, so use the live dashboard to confirm exact track memberships and progress. Do not treat the sequence here as an official TAU track.

| Application | QA focus |
|---|---|
| QualityDesk | Full QA lifecycle; first active product |
| HTTPInspector | REST API behavior |
| TestRunner | Test execution, reporting, CI |
| SQLiteExplorer | Database validation |
| RestorePoint | Backup integrity and safe recovery |
| FileVault | Filesystem boundaries and safety |
| DevDesk | Git integration and compatibility |
| DataWorkbench | Data validation and transformation |
| NetworkScope | Network reliability, authorized lab targets |
| PolyBridge | Differential testing, limited language subsets; no untrusted code execution |

Other retained ideas: ArchiveManager, DocumentIndexer, FolderSync, ReadingJournal, Ledger, MarkdownDesk, PersonalWiki, LogExplorer, TaskScheduler, PackageInspector, StaticSiteGenerator, RuleEngine, WorkflowStudio. All are optional; QualityDesk plus these and the table retain the original 22 ideas and one new project. Build one product at a time; prefer useful, tested releases over many incomplete repos.

## TAU certificates and LinkedIn — repeat after every completed course

TAU offers course completion certificates through its course requirements. Verify the actual issued certificate in your account; do not assume that watching videos or completing a checklist earns it. Complete required quizzes and claim/download the credential when available. Record in `qa-portfolio/certifications.md`:

| Course / credential | Issuer (as shown) | Status | Date issued | Public verification URL | LinkedIn added | Related work |
|---|---|---|---|---|---|---|
| Setting a Foundation for Successful Test Automation | Verify on certificate | Not confirmed | — | — | No | Authentication test suite (planned link) |

On LinkedIn: Profile → Add profile section → Recommended → Add licenses & certifications (labels may vary). Enter the exact certificate title and issuing organization, issue date, expiration only if applicable, credential ID only if provided and public verification URL only if available. Use TAU's sharing option if offered. Do not expose private dashboard URLs or fabricate IDs. Course completion certificates are not the same as independently examined ISTQB certification or work experience. Add relevant skills when you can demonstrate them; link your strongest GitHub work in Featured if available.

Official resources: [TAU](https://testautomationu.applitools.com/), [LinkedIn profile sections](https://www.linkedin.com/help/linkedin/answer/a540837/add-sections-to-your-profile), [ISTQB CTFL](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/), [pytest](https://docs.pytest.org/), [GitHub Actions](https://docs.github.com/en/actions).

## Reusable QA templates

**Test case:** ID | title | feature/requirement | type/priority | preconditions | data | steps | expected result.

**Test execution:** Run date | case ID | build/environment | actual result | status | evidence | linked defect (if any). Never overwrite historical runs; add a new run for retest.

**Defect:** ID/title | environment/build | preconditions | reproduction steps | expected/actual | reproducibility | severity | suggested priority | evidence | status. Clearly distinguish observations from hypotheses.

**Release summary:** Scope | tested build | execution counts | defects and blockers | risks/limitations | release recommendation.

## Initial PROGRESS.md content

```markdown
# QA progress

Updated: 2026-12-15
Current step: 01.1 — Read-only environment/repository audit
Last completed practical activity: Phase 01 Activity 001 / TC-001 (Pass, learner-reported)
Pending: TC-002 — Incorrect password (do not execute until portfolio setup is verified)
Repository: qa-portfolio (existence and setup not yet verified)
TAU foundation course: progress/certificate not confirmed; resume from actual account status
ISTQB: not yet certified; study progress not confirmed
Next action: Run audit commands in ROADMAP.md Step 01.1 and review output
Evidence: prior written TC-001 report; no screenshot or exact browser version recorded
```

Update this small checkpoint as we work. A completed step needs evidence, not a lengthy note. Roadmap changes should be explicit and version controlled; never silently restart or expand the curriculum.
