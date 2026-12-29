# QA & Test Automation Engineering — ROADMAP

**Career targets:** Junior QA Analyst, Software Tester, Junior Playwright QA Test Engineer, Junior QA Automation Engineer\
**Primary stack:** JavaScript, TypeScript, Playwright Test, Mocha, Chai, Postman, SQL, Git, GitHub Actions\
**Learning method:** Test Automation University (TAU), practical QA, AI-assisted development\
**Status as of 2026-12-29:** Steps 01–03 and 04.1–04.3 completed; Step 04.4 pending; JavaScript certificate review pending.\
**GitHub:** `hermit-codes` | **Local workspace:** `~/Desktop` (Windows 11, Git Bash)

## How to use this roadmap

This file is the source of truth for our ChatGPT Project. Follow the numbered steps in order, one manageable activity at a time. Resume from the last verified checkpoint, not from the beginning. A step may take several sessions; no daily quotas or fixed deadlines. Complete course quizzes required for certificates, but do not add mandatory learning notes, syntax drills or unrelated assignments. Record professional work products, not lecture transcripts.

For each step: explain the immediate objective, give one practical action, review my actual evidence, help with mistakes, and identify the next action. Do not mark steps complete based on plans, generated code or unexecuted tests. Keep the progress record in `qa-portfolio/PROGRESS.md`; commit meaningful verified changes. When a chat ends, provide the exact next checkpoint and any relevant file paths. Keep personal information, credentials, private exam results and health details out of public repositories.

**Order:** establish portfolio → learn and test manually → automate existing tests → build the first automation framework → build and test QualityDesk → API/SQL → CI and professional workflows → certification and employment → broader projects. TAU certificates accompany practical work; ISTQB is deferred and optional; job applications and appropriate open-source contributions can begin earlier. Do not wait to build every app or finish all TAU tracks.

## Curriculum transition — 2026-12-28

Learner approved JavaScript/TypeScript as the primary stack based on prior frontend hobby development. Python course completion is learner-reported; certificate review pending. pytest study discontinued, not completed. Selenium is no longer mandatory. Steps 01–03 and their evidence remain unchanged. ISTQB remains deferred. Additional tools and paid services require review before adoption.

## Progress checklist

- [x] 01 — Establish the QA portfolio and preserve TC-001
- [x] 02 — Manual authentication testing and TAU foundations
- [x] 03 — Test design, exploratory testing and defect reporting
- [ ] 04 — JS/TS environment, JavaScript for testing and profile setup (04.4 pending)
- [ ] 05 — Browser JavaScript, Mocha and Chai
- [ ] 06 — Web element locators and Playwright automation
- [ ] 07 — Publish a maintainable Playwright/TypeScript automation framework
- [ ] 08 — QualityDesk: AI-assisted development and QA lifecycle
- [ ] 09 — API testing with Postman and JavaScript
- [ ] 10 — SQL and database validation
- [ ] 11 — CI/CD, Docker, Jira, Agile and release validation
- [ ] 12 — ISTQB CTFL certification (deferred; optional)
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

**02.2 ISTQB:** Deferred by learner choice. Develop fundamental testing skills through practical experience.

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

**Exit checkpoint:** authentication suite and execution report published; foundation course status and credential recorded accurately; ISTQB study deferred.

## 03 — Test design, exploratory testing and defect reporting

**03.1** Practice reviewing ambiguous requirements and designing expected results independent of implementation. Learn test design techniques through practical application.

**03.2** Extend Sauce Demo coverage: inventory, sorting, cart and checkout. Use equivalence partitioning, boundary values, decision tables, state transitions, smoke/regression testing and a risk-based exploratory charter. Where no documented requirement exists, label your expected behavior as an assumption or question. Test another authorized practice app such as [The Internet](https://the-internet.herokuapp.com/) to gain experience with unfamiliar interfaces.

**03.3** Create concise defect reports for verified findings only: title, environment, preconditions, steps, expected, actual, reproducibility, evidence, severity and suggested priority. If no defects are found, report that honestly; use a clearly labeled intentionally broken local fixture later to practice reporting. Learn severity vs priority, triage, retesting and regression. Track real defects in an appropriate issue tracker; avoid spamming public demo maintainers.

**03.4** Write a small test summary with scope, run counts, failures, blockers, limitations and residual risks. Begin reviewing actual junior QA job requirements. Apply to appropriate manual QA/UAT roles when able to demonstrate relevant skills; no need to wait for certification or automation.

**Exit checkpoint:** independently design and execute a small suite, explain its coverage and write a useful defect report (real or clearly labeled practice).

## 04 — JS/TS environment and JavaScript for testing

**04.1 — Completed:** Windows 11, Node.js MSI, npm, Git Bash and dedicated `QA & Test Automation - JS/TS` VS Code profile verified. Preserve Python tooling and existing profiles. Use project-local npm dependencies and verify runtime compatibility before installing packages.

**04.2 TAU:** Introduction to JavaScript (select from the [TAU catalog](https://testautomationu.applitools.com/learningpaths.html)). Treat as a refresher given prior frontend experience. Complete required course quizzes; reinforce concepts through practical work rather than separate mandatory drills.

**04.3** Create a small local JavaScript practice workspace when needed. Establish package.json, package-lock.json, .gitignore and reproducible instructions when dependencies are introduced. Use ESLint and Prettier project configuration when appropriate.

**04.4 — Professional GitHub profile.** Audit `hermit-codes/hermit-codes` before creating or editing the public profile repository. Publish a concise README linking verified portfolio work and accurately labeled credentials. Add Shields.io technology badges only after practical evidence supports foundational proficiency; badges are not certifications. Update skills, credentials and pinned projects at meaningful milestones. Keep private information out of public repositories.

**Exit checkpoint:** verified environment, reported course completion with certificate review status recorded, ability to read, adapt and execute small JS/TS testing scripts, and verified profile publication. Continue to Step 05 after profile setup; unresolved certificate review remains explicitly tracked.

## 05 — Browser JavaScript, Mocha and Chai

TAU courses: Automating in the Browser Using JavaScript; Mocha JavaScript Test Framework; Introduction to Chai Assertions. Interleave practical work after each course. Use current official documentation for older examples.

Write local tests for meaningful functions and test data; practice assertions, hooks, asynchronous tests, data-driven scenarios and failure investigation. Deliberately reproduce a local failure, distinguish test defects from implementation defects, fix and rerun. Keep expected results independent of implementation. Record issued credentials. Publish a compact practice project when useful; repository name to be agreed.

**Exit checkpoint:** repeatable tests, actual passing and failing evidence, and ability to explain assertions and setup.

## 06 — Web element locators and Playwright automation

TAU: Web Element Locator Strategies, then Introduction to Playwright. Use [official Playwright documentation](https://playwright.dev/docs/intro) and introduce TypeScript incrementally. Playwright Test is the primary browser test runner; Mocha is not required inside it.

Create `playwright-test-automation` when ready to automate TC-001 and TC-002. Extend to suitable existing manual cases. Learn DOM, role and test-ID locators, auto-waiting, web-first assertions, browser contexts, independent setup, screenshots and traces. Avoid arbitrary sleeps and brittle selectors. Use authorized practice targets; avoid high-volume runs on shared sites.

**Exit checkpoint:** reliable authentication tests with actual execution evidence and ability to explain and troubleshoot critical code.

## 07 — Publish a maintainable Playwright/TypeScript automation framework

Build on the existing automation repository, adding structure only as needed:

```text
playwright-test-automation/
├── README.md
├── package.json
├── package-lock.json
├── playwright.config.ts
├── tests/
├── pages/
├── test-data/
└── .github/workflows/
```

Add fixtures, data-driven tests, smoke/regression tags, test case IDs, useful page objects, browser projects, HTML reports and failure diagnostics. Verify Chromium, Firefox and WebKit where supported; distinguish browser engines from branded browsers. Consider BrowserStack only after reviewing access and cost. Keep secrets and sensitive artifacts out of Git. Prefer controlled local targets for frequent CI; live demo tests may be opt-in. Publish actual results and reproducible npm instructions.

**Exit checkpoint:** reviewer can clone, install and run tests; learner can explain design and modify a test with documentation/AI assistance.

## 08 — QualityDesk: AI-assisted development and QA lifecycle

Create `qualitydesk` only now (or after Step 03 if a small local test target is needed, without delaying automation). Proposed stack: React, Node.js, Express, SQLite and Playwright; confirm the minimal architecture before implementation. No separate framework course required. Verify versions and compatibility before setup. Keep local-first and minimal; use production-appropriate serving/security only when distribution warrants it.

For each feature follow this loop:

1. Learner decides the user need and expected behavior; clarify acceptance criteria together.
2. Learner proposes positive, negative and edge cases before implementation; AI helps refine them.
3. AI proposes a small implementation/diff and explains key files, tradeoffs and risks. Learner approves and runs it; no opaque code dumps or unrelated rewrites.
4. Learner manually tests against requirements, records results and reports actual defects. AI reviews independent test design, not just the implementation it generated.
5. Reproduce and diagnose failures, fix narrowly, add a regression test and rerun. Include unit/integration tests as appropriate, not only browser tests.
6. Review diffs, tests, safety and docs; commit a verified improvement. Release only when installation, core behavior and known risks have been assessed.

Initial release scope: create/list test cases, validate required fields, record status and actual result, persist data, search/filter, export reports. Add defect management and REST API when the need is clear. Use temporary test databases and synthetic data; keep user data safe. Use the QA portfolio's conventions and apply ISTQB static review, traceability and risk concepts. Do not claim production readiness without evidence. AI assistance is a workflow, not a replacement for ownership.

**Exit checkpoint:** small usable release with actual manual and automated tests, README, known limitations and versioned changes. No need for v1.0 before starting API testing.

## 09 — API testing with Postman and JavaScript

TAU courses in order:

1. [Exploring Service APIs through Test Automation](https://testautomationu.applitools.com/exploring-service-apis-through-test-automation/)
2. [API Test Automation with Postman](https://testautomationu.applitools.com/postman-tutorial/)
3. API Testing in JavaScript (TAU catalog)
4. Contract Tests with Pact (after REST fundamentals; advanced extension, not a job-readiness blocker)

Practice HTTP methods, status codes, JSON, headers, authentication, validation, positive/negative requests, schema/business rules, test isolation and data cleanup. Use authorized demo [Restful Booker](https://restful-booker.herokuapp.com/) or a local equivalent, plus QualityDesk API when available. Avoid destructive/high-volume requests on shared services. Establish `api-test-automation` with sanitized Postman collections, example environment variables, JavaScript/TypeScript API tests and README; no tokens or secrets. Record issued TAU certificates after each course.

**Exit checkpoint:** manually execute, automate and explain API tests including negative scenarios; publish reproducible evidence.

## 10 — SQL and database validation

Resource: [SQLBolt](https://sqlbolt.com/) plus SQLite documentation. Learn SELECT, WHERE, ORDER BY, JOIN, aggregation, constraints, transactions and basic CRUD in disposable test databases. Validate that API and UI operations produce correct database records, and invalid operations do not corrupt state. Use seeded SQLite fixtures and safe cleanup. Add SQL samples and validation tests to the relevant existing repositories. Do not touch real user data. HTTPInspector and SQLiteExplorer are later application opportunities, not prerequisites.

**Exit checkpoint:** demonstrate independent read queries, integrity checks and UI/API/database consistency tests.

## 11 — CI/CD, Docker, Jira, Agile and release validation

Learn test management and test tools through practical workflows. TAU: [Test Automation in DevOps](https://testautomationu.applitools.com/test-automation-in-devops/index.html) when ready. Add GitHub Actions to run deterministic tests on push/PR, publish reports/screenshots on failures, and document actual pipeline results. Practice Docker through Scaling Tests with Docker (TAU) when a controlled project is ready. Learn Jenkins concepts later; no requirement to run a large server. Practice issue lifecycle, acceptance criteria, risk/priority, backlog and simple sprint/review/retrospective workflow. Use GitHub Issues and optionally a Jira practice workspace; distinguish personal simulated workflow from commercial experience. Review security, reliability, accessibility and basic performance risks before release. Use branches and PRs for meaningful changes and Conventional Commits.

**Exit checkpoint:** green repeatable CI on controlled tests, one investigated failure, a documented release assessment and a practical issue lifecycle example.

## 12 — ISTQB Foundation certification (optional and deferred)

Resume only when the learner chooses. This step does not block progression or job applications. Official [CTFL v4.0 page](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) provides syllabus (v4.0.1 at review), sample questions and exam information. Study all six chapters, including techniques/learning objectives not covered by practical projects. Use official sample exams, explain missed answers and revisit weak topics. Avoid exam dumps or assistance on a live exam. Standard exam: 40 questions, 26 correct to pass (65%), 60 minutes; verify current rules/provider before booking. Personal readiness target: consistent 80%+ on fresh practice sets, not an official requirement. Confirm fees, provider, identity requirements and any accommodations before payment. Self-study is valid preparation. Register when ready; certification is earned only after passing the official exam. If unsuccessful, review gaps without restarting the whole roadmap.

**Exit checkpoint:** actual exam result recorded privately, and only if passed add the official ISTQB credential to LinkedIn. Continue applications regardless of exam scheduling.

## 13 — Open-source contributions and job applications

Start earlier when practical. Find a project with clear contribution guidelines and an issue you can reproduce locally. Verify versions and permissions, search duplicates, report genuine findings with minimal repro, confirm a fix, or contribute a regression test/documentation improvement. Ask maintainers before major changes. Avoid unsolicited bulk AI-generated reports or PRs. Track actual issue/PR links and outcomes; an open PR is not a merged contribution. Use local, authorized targets only.

Maintain a compact job-skill matrix based on actual ads (Playwright, JavaScript/TypeScript, selectors, synchronization, API, SQL, Git, CI, Jira, Agile). Apply to suitable junior/manual roles when Step 03 skills are demonstrable and browser automation roles when Steps 06–07 skills are demonstrable; strengthen API/SQL/CI for listings requiring them. Review geography, education, experience and employment eligibility. Verify recruiters and never pay for a promised job. Use truthful résumé bullets distinguishing personal projects, open-source work and employment. Practice interviews by explaining an actual test, a failure investigation and a design decision without relying on AI during assessments that prohibit it.

**Exit checkpoint:** polished GitHub README and pinned work, LinkedIn credentials and skills grounded in evidence, actual applications submitted when appropriate, and at least one genuine contribution attempted or completed with status recorded. Employment is not guaranteed; continue improving in response to feedback.

## 14 — Advanced QA and application backlog

Expand one specialty at a time. Explore the [TAU learning paths](https://testautomationu.applitools.com/learningpaths.html) and choose relevant current courses in Cucumber with JavaScript, Test Automation for Accessibility, Acceptance Test Driven Development for the Front End, visual testing, Tools and Techniques for Performance and Load Testing, and Mobile Automation with Appium in JavaScript. Shared TAU courses need not be repeated. WebdriverIO, NightwatchJS and TestCafe are optional alternatives, not prerequisites. Later explore other languages if useful. Completing all tracks is an optional long-term ambition; the live catalog may change. The path page's complete list was not accessible during this roadmap review, so use the live dashboard to confirm exact track memberships and progress. Do not treat the sequence here as an official TAU track.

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

## TAU certificates and optional LinkedIn publication

TAU offers course completion certificates through its course requirements. Verify the actual issued certificate in your account; do not assume that watching videos or completing a checklist earns it. Complete required quizzes and claim/download the credential when available. Record in `qa-portfolio/certifications.md`:

| Course / credential | Issuer (as shown) | Status | Date issued | Public verification URL | LinkedIn added | Related work |
|---|---|---|---|---|---|---|
| Setting a Foundation for Successful Test Automation | Verify on certificate | Not confirmed | — | — | No | Authentication test suite (planned link) |

On LinkedIn: Profile → Add profile section → Recommended → Add licenses & certifications (labels may vary). Enter the exact certificate title and issuing organization, issue date, expiration only if applicable, credential ID only if provided and public verification URL only if available. Use TAU's sharing option if offered. Do not expose private dashboard URLs or fabricate IDs. Course completion certificates are not the same as independently examined ISTQB certification or work experience. Add relevant skills when you can demonstrate them; link your strongest GitHub work in Featured if available.

Official resources: [TAU](https://testautomationu.applitools.com/), [LinkedIn profile sections](https://www.linkedin.com/help/linkedin/answer/a540837/add-sections-to-your-profile), [ISTQB CTFL](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/), [Playwright](https://playwright.dev/docs/intro), [GitHub Actions](https://docs.github.com/en/actions).

## Reusable QA templates

**Test case:** ID | title | feature/requirement | type/priority | preconditions | data | steps | expected result.

**Test execution:** Run date | case ID | build/environment | actual result | status | evidence | linked defect (if any). Never overwrite historical runs; add a new run for retest.

**Defect:** ID/title | environment/build | preconditions | reproduction steps | expected/actual | reproducibility | severity | suggested priority | evidence | status. Clearly distinguish observations from hypotheses.

**Release summary:** Scope | tested build | execution counts | defects and blockers | risks/limitations | release recommendation.

## Historical initial PROGRESS.md example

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
