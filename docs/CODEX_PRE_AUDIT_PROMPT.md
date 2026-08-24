# Codex Prompt --- English Quest Phase 0 Repository Audit

Copy the prompt below into Codex from the root of the English Quest
repository.

------------------------------------------------------------------------

You are performing **Phase 0: repository audit and implementation
planning** for the English Quest project.

## Critical instruction

**Do not begin a large rewrite. Do not perform a destructive migration.
Do not implement Phase 1 yet.**

Your task in this step is to inspect the repository, compare it with the
approved documentation, and produce an evidence-based implementation
plan for approval.

## Read first

Before making recommendations, read:

-   `README.md`
-   `docs/PRODUCT_SPEC.md`
-   `docs/PHASE_ROADMAP.md`
-   `docs/PHASE_1_SPEC.md`
-   `docs/DATABASE.md`
-   `docs/MASTERY_SYSTEM.md`
-   `docs/DESIGN_SYSTEM.md`
-   `docs/SECURITY.md`
-   `docs/DECISIONS.md`
-   `docs/CHANGELOG.md`

If one or more files are missing from the repository, report that
clearly before proceeding. Do not silently invent their contents.

## Product constraints you must preserve

1.  English Quest is being developed incrementally.
2.  Phase 1 must prove the core loop: teacher registers student/material
    → student studies → test → deterministic scoring → answer history →
    basic mastery → teacher result view.
3.  Phase 1 should target approximately ¥0 recurring infrastructure cost
    where practical.
4.  Security, backups and student-data safety take priority over zero
    cost.
5.  Supabase is a **preferred candidate**, not an approved final
    backend.
6.  Next.js is a **strong candidate**, not an approved final frontend.
7.  Do not introduce a paid service without explicit approval.
8.  Do not use AI for deterministic scoring/mastery where ordinary code
    is sufficient.
9.  Do not expose plaintext PINs.
10. Do not silently alter approved product behavior.
11. Major architecture/auth/database/security/personal-data changes
    require Product Owner approval.
12. `main` should remain stable; future implementation should use
    feature branches/PRs/tests.

## Audit tasks

### 1. Repository inventory

Inspect the full repository and report: - directory structure; -
languages/frameworks; - package manager; - build tooling; - runtime
requirements; - deployment configuration; - environment-variable
usage; - important dependencies; - current test setup; - current
PWA/service-worker setup, if any.

### 2. Current feature map

Identify what is actually implemented today.

At minimum inspect: - student-facing screens; - teacher/admin screens; -
authentication; - student data; - vocabulary/material data; -
tests/questions; - scoring; - learning history; - mastery/progress; -
persistence/database; - responsive/mobile behavior; - offline
behavior; - deployment.

For each item, cite the relevant files/components/routes.

### 3. Reuse classification

Classify meaningful parts of the current codebase as:

-   🟢 **Reuse as-is**
-   🟡 **Modify and reuse**
-   🔴 **Replace / redesign**

For every 🟡 or 🔴 item, explain why.

Do not recommend a rewrite merely because a newer framework exists.

### 4. Gap analysis against Phase 1

Create a table with:

  --------------------------------------------------------------------------
  Phase 1        Current status Evidence       Gap            Proposed
  requirement                                                 action
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

Use `docs/PHASE_1_SPEC.md` as the authority.

### 5. Frontend architecture comparison

Compare these options against the actual repository:

A. Keep current HTML/CSS/JavaScript architecture\
B. Migrate to React\
C. Migrate to Next.js

Evaluate: - amount of reusable current code; - complexity; -
maintainability; - student mobile UX; - teacher dashboard needs; -
Supabase integration if selected; - PWA/offline path; - testing; -
deployment; - migration risk; - likely recurring cost.

Recommend one option, but **do not perform the migration**.

### 6. Backend/database evaluation

Evaluate the current persistence approach.

Then assess Supabase as the preferred candidate for: - relational data
model; - authentication requirements; - student/teacher/admin
authorization; - Row Level Security; - answer-event history; - mastery
state; - campus separation; - future scalability; - backup/recovery; -
free-tier suitability; - migration complexity.

If you recommend something other than Supabase, provide: - concrete
technical reason; - benefits; - disadvantages; - recurring cost; -
migration impact; - why Supabase is insufficient.

Do not change backend technology during this audit.

### 7. Data-model proposal

Based on `docs/DATABASE.md`, propose a Phase 1 schema at a conceptual
level.

Show: - entities/tables; - key relationships; - which records are
immutable/append-oriented; - how student IDs differ from internal IDs; -
how vocabulary differs from material occurrence; - how answer events
feed mastery; - how campus authorization would work.

Do not run destructive migrations.

### 8. Security review

Inspect for: - plaintext credentials/PINs; - secrets in
repository/client code; - missing authorization; - client-only
permission checks; - cross-user data exposure; - unsafe database
rules; - injection/XSS risks relevant to the stack; - unsafe dependency
patterns; - destructive admin operations; - sensitive logging; -
environment separation.

Prioritize findings as: - Critical - High - Medium - Low

For each finding, cite evidence and propose remediation.

Do not expose real secret values in your report.

### 9. Testing assessment

Report: - existing automated tests; - missing critical tests; -
recommended Phase 1 test pyramid.

At minimum plan coverage for: - authentication; - authorization; -
deterministic scoring; - answer persistence; - mastery update; -
retry/idempotency behavior.

### 10. Deployment and cost

Identify current hosting/deployment if present.

Propose a Phase 1 deployment approach that prioritizes: - free/low
cost; - commercial-use suitability; - secure secret handling; -
preview/development environment; - stable production; - rollback; -
simple GitHub workflow.

Provide a cost table:

  --------------------------------------------------------------------------
  Service        Purpose        Free tier?     Expected Phase When paid
                                               1 cost         upgrade
                                                              becomes
                                                              necessary
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

Do not sign up for or enable a paid service.

### 11. Documentation inconsistencies

If the current code or docs conflict with the approved product
documents: - identify the conflict; - do not silently choose one; -
recommend a resolution.

### 12. Proposed Phase 1 implementation plan

Break implementation into small, reviewable work packages.

For each package include: - objective; - files/areas likely affected; -
dependencies; - tests; - risk; - whether it is Codex Level 1, Level 2 or
Level 3; - acceptance criteria.

Prefer a sequence that reaches a vertical end-to-end slice early.

## Required final report structure

Return the audit in this exact high-level order:

1.  Executive summary
2.  Current repository architecture
3.  Current feature map
4.  Reuse / modify / replace table
5.  Phase 1 gap analysis
6.  Frontend comparison and recommendation
7.  Backend/database evaluation and recommendation
8.  Proposed Phase 1 data model
9.  Security findings
10. Testing assessment
11. Deployment and cost estimate
12. Documentation conflicts/open questions
13. Proposed Phase 1 implementation sequence
14. Level 3 decisions requiring Product Owner approval
15. Clear recommendation: what to do next

## Stop condition

After producing the report, **stop and wait for approval**.

Do not: - rewrite the application; - migrate the database; - add paid
services; - change authentication; - merge to `main`; - deploy to
production; - delete existing data.

The next step will be decided only after the audit report is reviewed by
the Product Owner.
