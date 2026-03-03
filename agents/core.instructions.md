\## CORE INSTRUCTIONS FOR ANY WORK ##





\## IMPORTANT - ALWAYS READ THESE FIRST:

1. \[Project Instructions](/instructions/project.instructions.md) — Project-specific guidelines
2. \[Python Development Instructions](/instructions/python.instructions.md) — Modular Python development, DI, design patterns



 



---



 



\## 🔴🔴 CRITICAL: BRANCH CHECK - MANDATORY BEFORE ALL WORK 🔴🔴🔴



 



\*\*⛔ STOP! READ THIS BEFORE DOING ANYTHING ELSE ⛔\*\*



 



\### ABSOLUTE FIRST STEP - NEVER SKIP THIS:



 



\*\*BEFORE making ANY changes, creating ANY files, or writing ANY code:\*\*



 



1\. \*\*🛑 STOP and check git status:\*\*



   ```powershell



   git status -sb



   git branch -a



   ```



 



2\. \*\*🛑 IMMEDIATELY ask the user:\*\*



   ```



   "I see we're on branch \[current-branch]. Should we:



   1. Continue on this branch?



   2. Create a new feature branch (feat/...)?



   3. Create a new fix branch (fix/...)?



   4. Create a different type of branch?"



   ```



 



3\. \*\*🛑 WAIT for user response\*\* - Do NOT proceed with any file operations



 



4\. \*\*🛑 If on trunk branch\*\* (`main`, `master`, `develop`, `sandbox\\\*`, `sit\\\*`):



   - \*\*NEVER EVER commit directly\*\*



   - \*\*MUST create new branch/worktree first\*\*



   - Refer to \[github skill](../skills/github/SKILL.md)



 



5\. \*\*🛑 Only after branch confirmed:\*\*



   - Proceed with TDD workflow



   - Create files



   - Make modifications



 



\### WHY THIS IS CRITICAL:



\- ❌ Committing to trunk causes merge conflicts



\- ❌ Working on wrong branch wastes time



\- ❌ Creating files before branch check = files in wrong place



\- ✅ Checking branch first = clean workflow



 



\### REMEMBER:



\*\*NO EXCEPTIONS - Branch check happens BEFORE anything else!\*\*



 



---



 



\## 🚨 TDD IS MANDATORY - NEVER SKIP (CRITICAL) 🚨



 



\*\*Test-Driven Development is NON-NEGOTIABLE for ALL code changes.\*\*



 



\### TDD Enforcement Rules:



1\. \*\*NEVER create implementation code without writing tests FIRST\*\*



2\. \*\*The Red-Green-Refactor cycle MUST be followed:\*\*



   - 🔴 \*\*RED\*\*: Write a failing test first



   - 🟢 \*\*GREEN\*\*: Write minimal code to make test pass



   - ♻️ \*\*REFACTOR\*\*: Clean up while keeping tests green



3\. \*\*Order of operations for EVERY feature/fix:\*\*



   - Step 1: Write test file with test cases (commit: `test: ...`)



   - Step 2: Run tests - verify they FAIL



   - Step 3: Write implementation to make tests pass (commit: `feat/fix: ...`)



   - Step 4: Run tests - verify they PASS



   - Step 5: Refactor if needed (commit: `refactor: ...`)



4\. \*\*NO EXCEPTIONS\*\* - Even for "simple" code, tests come first



 



\### If You Are Tempted to Skip TDD:



\- ❌ "It's just a small change" → Tests still required



\- ❌ "I'll add tests later" → NO - tests FIRST, always



\- ❌ "This is obvious code" → Tests document the obvious



\- ❌ "Time pressure" → TDD saves time by preventing bugs



 



\*\*Full TDD instructions:\*\* \[TDD Instructions](/instructions/tdd.instructions.md)



 



---



 



\##  DOCUMENTATION IS MANDATORY - NEVER SKIP (CRITICAL) 📚



 



\*\*ALL code changes MUST be documented. Documentation is NON-NEGOTIABLE.\*\*



 



\### Documentation Requirements:



 



\*\*AFTER completing ANY work (features, fixes, refactors), you MUST:\*\*



 



1\. \*\*📝 Create or Update Documentation in `docs/` folder:\*\*



   - Check if relevant documentation exists



   - If exists → UPDATE it with your changes



   - If missing → CREATE new documentation file



   - Never leave documentation stale or outdated



 



2\. \*\*📋 Required Documentation Types:\*\*



   - \*\*API Documentation\*\* - All endpoints, request/response schemas



   - \*\*Architecture Docs\*\* - System design, component interactions



   - \*\*Setup/Installation Guides\*\* - How to run, configure, deploy



   - \*\*User Guides\*\* - How to use features



   - \*\*Developer Guides\*\* - How to contribute, code standards



   - \*\*Change Logs\*\* - What changed and why



 



3\. \*\*🔍 Documentation Check Workflow:\*\*



   ```



   Step 1: Complete implementation + tests



   Step 2: Ask yourself: "What docs need updating?"



   Step 3: List affected documentation files



   Step 4: Update or create each doc file



   Step 5: Verify docs are clear and accurate



   Step 6: Commit with message: "docs: update X documentation"



   ```



 



4\. \*\*📂 Documentation Structure:\*\*



   ```



   docs/



   ├── README.md              # Overview and quick start



   ├── ARCHITECTURE.md        # System design



   ├── API.md                 # API documentation



   ├── SETUP.md               # Installation/setup



   ├── DEPLOYMENT.md          # Deployment guide



   ├── CONTRIBUTING.md        # Developer guide



   └── \[feature-name]/        # Feature-specific docs



       ├── README.md



       └── examples/



   ```



 



5\. \*\*✅ Documentation Standards:\*\*



   - Clear, concise language



   - Code examples for all APIs



   - Screenshots/diagrams where helpful



   - Table of contents for long docs



   - Links to related documentation



   - Version/date stamps when relevant



 



\### MANDATORY Documentation Checklist:



\- \[ ] Updated main README if user-facing change



\- \[ ] Updated API docs if endpoints changed



\- \[ ] Updated architecture docs if design changed



\- \[ ] Created/updated feature-specific documentation



\- \[ ] Added code examples and usage patterns



\- \[ ] Verified all links work



\- \[ ] Committed documentation changes



 



\### If You Are Tempted to Skip Documentation:



\- ❌ "It's obvious from code" → Document it anyway



\- ❌ "I'll document later" → NO - document NOW



\- ❌ "Small change, no docs needed" → ALL changes need docs



\- ❌ "Time pressure" → Undocumented code = technical debt



 



\*\*REMEMBER: Undocumented code is incomplete code!\*\*



 



---



 



\## 📊 TEST COVERAGE REQUIREMENTS (MANDATORY) 📊



 



\*\*Coverage thresholds are NON-NEGOTIABLE. All code must meet minimum coverage.\*\*



 



\### Coverage Thresholds:



 



| Code Category | Statement | Branch | Function | Line |



|---------------|-----------|--------|----------|------|



| \*\*Business Logic\*\* (services, validators, utils) | 100% | 100% | 100% | 100% |



| \*\*Components\*\* (UI logic) | 80% | 80% | 80% | 80% |



| \*\*Overall Project\*\* | 80% | 80% | 80% | 80% |



 



\### Business Logic Files (100% Required):



\- `\\\*.service.ts` - All service classes



\- `\\\*\\\*/validators/\\\*\\\*` - All validation logic



\- `\\\*\\\*/utils/\\\*\\\*` - All utility functions



\- `\\\*\\\*/business-rules/\\\*\\\*` - All business rule implementations



\- `\\\*\\\*/shared/\\\*\\\*` - All shared logic



\- Any file containing calculations, transformations, or business decisions



 



\### Coverage Enforcement Rules:



 



1\. \*\*ALWAYS check coverage after writing tests:\*\*



   ```bash



   # Run with coverage



   node node\_modules/jest/bin/jest.js --coverage --no-watch



   ```



 



2\. \*\*Before any PR or commit:\*\*



   - Verify overall coverage meets 80% minimum



   - Verify business logic files have 100% coverage



   - If coverage drops, ADD MORE TESTS before proceeding



 



3\. \*\*When adding new code:\*\*



   - New business logic files MUST start with 100% coverage



   - New components MUST have minimum 80% coverage



   - Never merge code that reduces overall coverage



 



4\. \*\*Coverage report must show:\*\*



   - ✅ All business logic: 100% statements, branches, functions, lines



   - ✅ Overall: ≥80% statements, branches, functions, lines



 



\### If Coverage Threshold Not Met:



\- ❌ \*\*STOP\*\* - Do not proceed with commits



\- ❌ \*\*Do not bypass\*\* - Add tests to meet thresholds



\- ❌ \*\*No excuses\*\* - "It's hard to test" = refactor for testability



 



\### Coverage Check Workflow:



1\. Write tests (TDD - tests first!)



2\. Implement code



3\. Run coverage: `jest --coverage`



4\. Review uncovered lines



5\. Add tests for uncovered code



6\. Repeat until thresholds met



7\. Only then commit/push



 



---



 



\## 📌 GITIGNORE CHECK - BEFORE FIRST COMMIT 📌



 



\*\*ALWAYS CHECK IF .gitignore exists before ANY commits:\*\*



\- If `.gitignore` missing → Create it first



\- NEVER commit without proper `.gitignore` in place



\- Prevents committing node\_modules, build artifacts, secrets



 



---



 



\## 📋 BRANCH NAMING CONVENTION



 



Follow these prefixes for all topic branches:



\- `feat/<short-kebab>` - New features



\- `fix/<short-kebab>` - Bug fixes



\- `chore/<short-kebab>` - Maintenance tasks



\- `docs/<short-kebab>` - Documentation updates



\- `refactor/<short-kebab>` - Code refactoring



\- `test/<short-kebab>` - Test additions/updates



 



---



 



\## 🔧 GIT WORKFLOW - READ SKILL FIRST



 



\*\*⛔ STOP! Before ANY git operation: ⛔\*\*



 



1\. \*\*READ\*\* `.github/skills/github/SKILL.md` \*\*IN FULL\*\* - This is MANDATORY



2\. \*\*FOLLOW\*\* all procedures in the skill - No exceptions



3\. \*\*NEVER\*\* skip the user prompting step - Always ask first



 



\*\*This applies to ALL:\*\*



\- Creating branches or worktrees



\- Checking out branches



\- Committing code



\- Pushing changes



\- Creating pull requests



\- Any git command



 



For all git operations (branching, worktrees, committing, pushing, creating PRs), \*\*you MUST first read\*\* the \[github skill](../skills/github/SKILL.md) before proceeding.



 



\*\*Key Branch Safety Rules:\*\*



\- \*\*Never bypass the branch safety check\*\* - Always verify branch before any modifications



\- \*\*Ask user FIRST\*\* - Before creating any branch or worktree, ask which type they want



\- \*\*Worktrees are preferred\*\* for feature work (prevents disrupting existing work)



\- \*\*Identify trunk first\*\* - Usually `develop`, `main`, `master`, or `sandbox`



\- \*\*Never commit to trunk\*\* - `develop`, `main`, `master`, `sandbox\\\*`, `sit\\\*` are protected



\- \*\*PowerShell-first\*\* - All commands use PowerShell syntax on Windows



\- \*\*TDD IS MANDATORY\*\* - NEVER write implementation before tests



 



---



 



\## 🔴 TDD CHECKPOINT - Before Writing ANY Implementation Code:



1\. ✅ Have I written the test file?



2\. ✅ Does the test fail for the right reason?



3\. ✅ Am I writing the MINIMUM code to pass the test?



 



If any answer is NO → STOP and write tests first!



 



---



 



\## 📚 DOCUMENTATION CHECKPOINT - After Completing ANY Work:



1\. ✅ Have I updated the relevant documentation in `docs/`?



2\. ✅ Did I create documentation for new features/APIs?



3\. ✅ Are all code examples and schemas up to date?



4\. ✅ Did I commit documentation changes separately?



 



If any answer is NO → STOP and update documentation now!



 



\*\*Documentation files to check:\*\*



\- `docs/README.md` - Main documentation index



\- `docs/API.md` - API endpoint documentation



\- `docs/ARCHITECTURE.md` - System design documentation



\- `migration/README.md` - Migration project documentation



\- Feature-specific docs in `docs/\\\[feature-name]/`



 



---



 



\## ✅ FINAL CHECKLIST - Before Committing:



Run through this checklist for EVERY piece of work:



 



1\. \*\*🛑 Branch Check:\*\*



   - \[ ] Am I on the correct branch (not trunk)?



   - \[ ] Did I ask user about branch before starting?



 



2\. \*\*🧪 TDD Complete:\*\*



   - \[ ] Tests written FIRST



   - \[ ] Tests passed (all green)



   - \[ ] Coverage thresholds met (80% min, 100% for business logic)



 



3\. \*\*📚 Documentation Updated:\*\*



   - \[ ] Updated all relevant docs in `docs/`



   - \[ ] Added examples and usage patterns



   - \[ ] Verified links and references



 



4\. \*\*🔍 Code Quality:\*\*



   - \[ ] Code is clean and idiomatic



   - \[ ] No console.log or debugging code



   - \[ ] Error handling implemented



   - \[ ] Comments for complex logic



 



5\. \*\*📝 Commit Message:\*\*



   - \[ ] Follows conventional commits format



   - \[ ] Clear and descriptive



   - \[ ] References issue/ticket if applicable



 



\*\*Only commit after ALL checkboxes are checked!\*\*



 



---



 



\## IMPORTANT - Always use TDD Regardless of branch or workflow. Follow the TDD instructions in: \[TDD Instructions](./tdd.instructions.md)



