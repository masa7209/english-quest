# English Quest --- Product Specification

**Document:** `PRODUCT_SPEC.md`\
**Status:** Product specification baseline\
**Specification source:** Q1--Q140 product interview\
**Last updated:** 2026-08-24\
**Owner:** Product Owner\
**Implementation agent:** Codex\
**Specification / decision support:** ChatGPT

------------------------------------------------------------------------

## 1. Purpose

This is the parent specification for **English Quest**. It defines the
target product, product principles, major requirements, phased
implementation policy, and rules Codex must follow. It describes the
**long-term target**, not a requirement to implement every feature at
once.

Requirement labels: **MUST** = required; **SHOULD** = strongly
preferred; **FUTURE** = later phase; **OUT** = intentionally outside
current scope.

## 2. Product vision

English Quest is a vocabulary-learning and assessment platform designed
primarily for use in a learning-school / tutoring-school environment.
Its core loop is:

**教材 → 学習 → テスト → 採点 → 学習履歴 → 習熟度 → 復習 → 講師フォロー
→ 次の学習**

The product starts with junior-high students but MUST be architected for
future high-school expansion, multiple campuses, proprietary materials,
school-test preparation, teacher analytics, parent reporting, and
carefully staged AI assistance.

## 3. Product principles

1.  **Learning first.** Gamification supports continuity, repetition,
    improvement and mastery; it must not reward only students already
    strong at English.
2.  **Low-friction student UX.** A student should generally open the
    app, see what to do, start immediately, complete a short meaningful
    session, and understand progress.
3.  **Actionable teacher UX.** The system should surface who needs help,
    why, and what action is recommended.
4.  **Human authority over AI.** AI assists; authoritative educational
    data must remain reviewable.
5.  **Free-first, staged payment.** Phase 1 targets approximately ¥0
    recurring infrastructure where practical, without sacrificing
    security, backups or student-data protection.
6.  **Incremental development.** Implement → test → use → improve → next
    phase.

## 4. Users and roles

The baseline roles are:

-   **Student** --- studies, tests, reviews, receives
    assignments/feedback and views progress. Smartphone-first UI.
-   **Teacher** --- views students, creates/assigns tests, analyzes
    results and follows up. PC-first UI.
-   **Campus Administrator** --- manages a campus, students, teachers,
    groups, tests and permitted settings.
-   **Material Administrator** --- manages materials, vocabulary data
    and official tests.
-   **Global Administrator** --- manages all campuses, users and global
    settings.
-   **Parent** --- **FUTURE**; receives a simplified report-oriented
    view.

The authorization architecture MUST allow finer permissions later
(e.g. material editing allowed, student deletion denied). Permissions
MUST be enforced server-side, not merely by hiding UI.

## 5. Student authentication

Primary student authentication SHOULD be **QR code + PIN**, with
**Student ID + PIN** as an alternative. QR is a convenience for
identifying/prefilling the account and MUST NOT be sufficient by itself.

Personal devices may preserve an authenticated session appropriately.
Shared school tablets MUST safely log out so the next student cannot
access the prior student's data.

PINs MUST NOT be stored in readable plaintext. Teachers/admins MUST NOT
be able to view the current PIN. Phase 1 recovery is teacher/admin reset
to a new PIN; self-service recovery is FUTURE.

## 6. Student lifecycle and membership

Student status should support at least **active / leave / withdrawn /
graduated**. Withdrawal or graduation MUST NOT automatically destroy
learning history. Re-enrollment and future transfer to a high-school
version should preserve relevant history, subject to a formal
retention/deletion policy.

A student changing campus keeps the same account, learning history,
mastery and persistent progress. Campus membership history should be
retained. Multiple-campus membership may be supported. Access rights
MUST update when membership changes.

## 7. Registration and annual administration

Phase 1 SHOULD support teacher-created individual accounts and CSV/Excel
bulk creation. The system should generate Student ID and login QR.

Annual promotion should support bulk grade/status updates with:
**proposal → preview → manual correction → explicit execution → rollback
where feasible**. CSV/Excel bulk update should also be possible.

Students can have one primary teacher and multiple secondary teachers.
Assignment is primarily a workflow mechanism, not necessarily an
exclusive access boundary.

## 8. Schools, campuses and groups

Students should be classifiable by campus, school, grade, teacher and
custom groups. A student may belong to multiple custom groups.

**FUTURE:** rule-based dynamic groups such as "Grade 8 mastery \<60%",
"inactive 7+ days", or "test-range mastery \<80%". Membership should
update automatically and groups should support bulk
assignments/tests/goals.

## 9. Canonical vocabulary/material model

The system MUST distinguish the underlying vocabulary/lexical item from
where it appears in a material. A student's knowledge of `environment`
must not be duplicated merely because it appears in multiple materials.

The canonical model should be capable of representing:

-   word/expression and normalized form;
-   multiple meanings;
-   part of speech;
-   inflections and irregular forms;
-   past tense / past participle;
-   phrases/idioms;
-   example sentences;
-   pronunciation/audio metadata;
-   tags;
-   grade;
-   material and unit;
-   source, version and display order.

Mastery should be able to distinguish the word itself, individual
meanings, and grammatical/inflectional forms. Example: a student may
know `go` while remaining weak on `gone`.

## 10. Materials, import and versioning

English Quest should support proprietary school materials and other
authorized materials, with future high-school materials. Source/material
placement and vocabulary knowledge MUST remain separate concepts.

Target import flow:

**source → import → automatic/AI organization → teacher review → formal
registration**

Target sources include Excel, CSV, Google Sheets, PDF and images. Phase
1 does not require the full AI pipeline, but the canonical English Quest
import format should be established early.

Materials MUST support versions. Old versions, new versions, change
history and relationships between them should be retained. Student
history MUST remain valid after revisions, and unchanged lexical items
SHOULD carry mastery across material versions.

## 11. Vocabulary study and audio

Students should be able to study vocabulary cards showing appropriate
combinations of English, Japanese meaning, part of speech, example,
inflection and pronunciation.

Target audio includes words, inflected forms and example sentences, with
normal/slower playback where practical. To preserve low cost, Phase 1
SHOULD evaluate browser/device text-to-speech or another non-metered
solution before paid AI voice services.

## 12. Test engine

The test engine MUST support at least **English → Japanese** and
**Japanese → English**, with extensible question types such as multiple
choice, written answer, assisted written answer, listening and
inflection/form questions.

Tests may be generated from material, grade, unit, range, weakness,
mastery or teacher-selected vocabulary. Teachers should also be able to
create questions manually, edit auto-generated tests, save templates,
duplicate them and reuse them.

Tests should support sharing scopes: private, campus, all campuses.
Authorized administrators can promote selected tests to **official
English Quest tests**.

## 13. Scoring, timing and integrity

Scoring MUST be deterministic where possible and should not require AI
for ordinary answers. The system must distinguish correct, incorrect and
unanswered. Answer normalization rules should be documented and tested.

Teachers may configure timed/untimed tests; free study is normally
untimed. On timeout, existing answers remain and unanswered items are
distinct from ordinary errors.

Per-test integrity controls may include no hints, no mid-test answer
checking, randomized questions/choices, optional prevention of returning
to answered items, and screen/app departure recording where technically
appropriate. Leaving the screen MUST NOT automatically be treated as
proof of cheating. Intrusive camera monitoring is OUT.

## 14. Adaptive difficulty

Target progression may include:

1.  recognition / multiple choice;
2.  assisted recall;
3.  full written recall;
4.  listening;
5.  delayed retention confirmation.

Recommended learning can adapt automatically. Students may have
permitted manual controls, while teachers can force a required format
such as spelling-only.

## 15. Session persistence and multi-device sync

Multiple active learning contexts should save progress, e.g. Today's
Quest 12/20, Unit cards 18/35, weak review 5/10. Students should resume
where they stopped.

Learning history, mastery, progress and active state should synchronize
across devices. The system MUST mitigate duplicate/conflicting
simultaneous submissions.

## 16. Offline behavior

Final target: temporary offline learning, local answer queue, safe
reconnection synchronization and conflict handling.

Phase 1 is **online-first**, but MUST protect current work during
temporary disconnection, preserve unsent data, display saved/unsent
state, and permit safe retry. A short connection failure must not erase
completed work.

## 17. Learning time and goals

Learning time should represent active study rather than an app left
open. Long inactivity should stop/exclude timing.

Goals may come from the student, teacher or system, but **content
completion takes priority over arbitrary time spent**. Preferred
presentation: "review 5 weak words + learn 10 new words; about 8
minutes."

## 18. Mastery model

A word MUST NOT become mastered after one correct answer. The target
mastery calculation considers correctness, attempts, question format,
independent written recall, elapsed time, hints, answer speed, error
history and delayed review performance.

Student-facing states may include **mastered / learning / weak /
unstudied**, while internal calculations may be more granular. The exact
algorithm belongs in `MASTERY_SYSTEM.md`.

The system should distinguish **highest achieved mastery** from
**current estimated retention**. Time decay may reduce estimated current
retention but MUST NOT erase past achievement.

## 19. Forgetting and review

The target system uses spaced-review principles. Initial timing should
be explicit/rule-based; later it may personalize intervals using
student- and word-specific history.

Student presentation should remain simple: retained / review soon /
review recommended. Recommended review should feed automatically into
Today's Quest.

## 20. Today's Quest and workload

Today's Quest is a primary student entry point and should combine weak
vocabulary, due review, new vocabulary, teacher assignments and test
preparation.

The system should distinguish **required/recommended minimum quest**
from **optional additional quest**. Daily workload should consider
target duration, student preference where permitted, teacher settings,
deadlines, test date, weaknesses and review needs.

If a student misses a day, auto-generated work should NOT accumulate as
debt. Recalculate what remains important, preserve teacher deadlines,
redistribute work and rebuild the plan.

## 21. Goal projection

The system may show current range mastery, target mastery, projected
mastery at test date and additional daily work needed. It MUST NOT
present unsupported predictions of the student's actual school-test
score. Preferred statuses include on track / slightly behind / plan
adjustment recommended.

## 22. School-test preparation and post-test review

The system should support school, test date, test range, material range,
target mastery and days remaining. Test proximity may increase priority.

After a test, English Quest should summarize learning such as mastery
change, learning days, problem count, newly mastered words, weak words
overcome and remaining review recommendations.

School-test records should support total score, school average when
available, teacher-defined section/category scores, and flexible
categories such as vocabulary, idioms, grammar, writing, reading and
listening.

Target capability includes storing the problem, student answer, correct
answer, category and linked English Quest vocabulary/expression. A real
school-test error may increase review priority.

**FUTURE:** AI-assisted photo/PDF analysis for score entry,
classification, error extraction and vocabulary linking. AI output must
be reviewed before authoritative data changes.

School-specific historical trends may adjust learning emphasis, but the
product MUST NOT claim certainty about what will appear on the next
exam.

## 23. Learning history and corrections

Appropriate learning events may include question, answer, correctness,
question type, hints, response time, timestamp, session/test and
material context.

Authorized users may correct erroneous learning records, but corrections
MUST preserve the original, corrected value, actor, reason and
timestamp, and trigger recalculation of dependent mastery/weakness/quest
data where required. Silent destructive rewriting is not acceptable.

## 24. Teacher dashboard and follow-up

Teacher dashboards should prioritize actionable information: assigned
students, follow-up needs, overdue assignments, weak categories, recent
improvement and inactivity.

Follow-up detection may consider inactivity, low mastery, many weak
words, overdue assignments, sudden decline in learning frequency,
mastery deterioration, increased "don't know", unusually slower answers
and proximity to a school test.

The system should show severity, reasons and recommended response.
Initial recommendations SHOULD be rule-based rather than AI-dependent.

Teacher intervention history should be recordable as a timeline and
shared with appropriately authorized teachers.

## 25. Teacher comments and assignments

Teachers should be able to send one-way learning feedback to students.
Initial scope includes reusable templates, bulk send and rule-based
candidate comments (e.g. improvement praise, inactivity encouragement,
assignment completion). Free-form student-teacher chat is not required
initially.

Teachers should be able to assign vocabulary ranges, tests, weak-word
review, group work and deadline-based tasks. Teacher deadlines must
survive automatic daily-plan recalculation.

## 26. Gamification

Gamification should reward effort, continuity, improvement, weakness
recovery and participation---not simply raw English ability.

Target features include XP, levels, streaks, badges and profile
customization. Formulas should be configurable where practical.

Rankings may include XP, learning days, weak words overcome, mastered
vocabulary and improvement, scoped by campus/grade/group. Students
should be able to use nicknames and opt out.

Initial social gameplay should favor **cooperative quests** over
head-to-head competition. Rewards may include XP, badges, profile
frames, backgrounds and icons. Participation itself should receive
recognition, with additional rewards for contribution. 1v1 competition
is FUTURE.

## 27. Parent experience

**FUTURE.** Parent views should be concise and report-oriented, showing
learning days/time, problem count, mastery, mastered/weak words,
improvement, weak words overcome, test preparation and teacher comments.

Parents should generally NOT receive raw detailed error logs, every
answer-time metric or teacher-level diagnostic screens. Weekly/monthly
reports and appropriate external delivery may be added later.

## 28. Personal-data minimization and privacy

Phase 1 should store only information required for the learning
workflow, such as name, Student ID, school, grade, campus, enrollment
status and assigned teachers. English Quest should generally NOT
duplicate home address, phone number or unrelated parent contact data
unless a justified future feature requires it.

Privacy/terms are staged: internal rules during development; clear data
explanation for alpha participants; formal privacy policy and terms
before broad student deployment. AI/parent/cross-campus features require
review when they materially change data handling. Appropriate
professional/legal review should be considered before full production.

## 29. Audit logs, destructive operations and backups

Important administrative actions MUST be auditable, including student
deletion, mastery correction, material changes, test deletion, PIN
reset, permission changes and bulk updates. Logs should capture actor,
time, action, target and before/after values where appropriate.

High-impact operations should require stronger confirmation or
re-authentication. Important data should generally use logical deletion
before permanent destruction.

Phase 1 uses free/low-cost backup mechanisms, logical deletion and
exports where appropriate. Later, scheduled exports, pre-change backups
and paid managed backup should be added when justified. Data safety
outranks the zero-cost target.

## 30. Error logging and issue management

The system should automatically record actionable technical errors and
offer simple user issue reporting. Useful metadata includes device,
browser, page, timestamp, app version and error category. Sensitive
information such as PINs MUST NOT be logged.

A fuller administrator issue dashboard is a later capability; Phase 1
may start with simpler logging/feedback rather than a large paid
monitoring platform.

## 31. UI/UX and design system

Student interface: smartphone-first, fast, obvious next action, short
sessions, minimal cognitive overhead. Teacher interface: PC-first, with
lists, filters, tables, dashboards and actionable analytics. Tablet
layouts should be supported.

UI should use reusable components and shared design tokens rather than
one-off styling. Examples: `QuestCard`, `WordCard`, `ProgressBar`,
`AnswerButton`. Shared rules cover typography, spacing, radius, icons,
component states and theme variables.

**FUTURE:** junior-high theme, high-school theme and possible campus
branding. Phase 1 does not need a user-facing theme editor.

## 32. Supported environments and PWA

Highest priority: iPhone/Safari and Android/Chrome. Secondary student
device: iPad/Safari. Teacher: macOS Chrome/Safari and Windows
Chrome/Edge. Other/old browsers may work but are not formal support
targets.

English Quest SHOULD remain suitable for PWA delivery unless repository
audit finds a strong reason otherwise. Native App Store distribution is
not required initially.

## 33. Backend/database technology

**Preferred candidate, not final:** Supabase. It is a strong candidate
because the product has relational concepts such as student, teacher,
campus, material, unit, vocabulary, answers, tests, assignments, mastery
and groups.

Before implementation, Codex MUST assess whether Supabase remains
appropriate. A technology change is a significant decision and cannot be
made silently.

## 34. Frontend technology

Current code is primarily HTML/CSS/JavaScript. Candidate approaches are
preserving the current architecture, React, or Next.js. Next.js is a
strong candidate but NOT yet final.

Codex must audit the repository and compare reuse, future complexity,
Supabase integration, PWA needs, student/teacher interfaces,
maintainability and deployment cost. No large rewrite before that
analysis is approved.

## 35. Cost policy

1.  Phase 1 uses free services wherever adequate.
2.  Do not pay for a capability that can be reliably implemented without
    a paid service.
3.  Before introducing a paid service, document price, reason, free
    alternative and tradeoffs.
4.  Prefer deterministic code over AI where AI is unnecessary.
5.  Upgrade when usage/reliability justify it.
6.  Never trade away student-data safety merely to remain free.
7.  Avoid unnecessary vendor lock-in.

## 36. AI policy

AI is a later enhancement, not a dependency for the core loop. Phase 1
should avoid per-answer AI calls. Deterministic code should handle
scoring, mastery updates, weakness rules, review rules and basic comment
suggestions.

Potential FUTURE AI: material import assistance, school-test image
analysis, teacher comment assistance, trend analysis, AI tutor, advanced
personalization and example generation. AI outputs affecting
authoritative educational data should be reviewable.

## 37. Development phases

The complete specification is preserved while implementation is staged.

### Phase 1 --- Usable core

Goal: prove the end-to-end loop: **teacher registers student/material →
student studies → test → scoring → history → basic mastery → teacher
sees result**.

Includes foundational accounts/roles, student/teacher access,
campus/school/grade basics, canonical vocabulary/material model,
vocabulary cards, basic audio approach, English→Japanese,
Japanese→English, multiple choice, written answers, scoring, learning
history, basic mastery states, teacher result visibility, online-first
resilience, core security and tests for critical behavior.

### Phase 2 --- Learning core expansion

Richer test modes, improved audio, session improvements and deeper
history.

### Phase 3 --- Mastery and review

Advanced mastery, forgetting, spaced review, adaptive difficulty and
personalized retention.

### Phase 4 --- Engagement

Today's Quest, XP, levels, streaks, badges, cooperative quests and
rankings.

### Phase 5 --- Teacher operations

Assignments, advanced analytics, groups/dynamic groups, test templates,
follow-up workflow and teacher comments.

### Phase 6 --- Material integration

Printed-material QR, CSV/Excel/PDF import, AI-assisted import and
version management.

### Phase 7 --- Advanced analysis and AI

AI comments, school-test image analysis, advanced school trends, AI
tutor and advanced personalization.

Exact allocation may be refined after audit, but requirements must not
be silently discarded.

## 38. Phase 1 material scope

Begin with **one real proprietary material → one unit → approximately
30--50 words**. Validate the complete workflow with real data before
large-scale import. Define the canonical material format first rather
than forcing the database to mirror one existing spreadsheet/PDF.

## 39. Phase 1 completion criteria

Phase 1 is NOT complete merely because implementation compiles.
Completion requires intended core functions, passing critical automated
tests, no unresolved critical defects, manual/teacher verification, real
student trial, a working end-to-end loop, supported mobile layout,
correct persistence, correct basic mastery updates and teacher result
visibility.

Minor improvements may be deferred so Phase 1 can close.

## 40. Trial rollout and feedback

Rollout: **Product Owner + teachers → 3--5 students → 10--20 students →
one grade/group → whole campus → additional campuses**.

At each stage review login success, test completion, scoring errors,
save failures, mobile usability, confusion points and feedback.

Collect simple in-app feedback and basic usage events. Combine
qualitative feedback with behavior where useful and record resulting
improvement decisions.

## 41. Development/production separation and testing

Development/testing and production MUST be separate before real
deployment. Critical automated tests should cover authentication,
scoring, answer persistence, mastery updates, permissions and high-risk
data operations, expanding as features grow.

## 42. Git workflow and releases

`main` should represent a stable branch. Preferred flow:

**feature branch → implementation → automated tests → Pull Request →
review → main → deployment**

Important work should not normally be performed directly on `main`.
Production must be able to roll back to a known stable release.

Use Semantic Versioning `MAJOR.MINOR.PATCH`, connected to
`CHANGELOG.md`, Git tags, GitHub Releases, error metadata and rollback
procedures.

## 43. Documentation

Repository documentation should include:

``` text
english-quest/
├── README.md
└── docs/
    ├── PRODUCT_SPEC.md
    ├── PHASE_ROADMAP.md
    ├── PHASE_1_SPEC.md
    ├── DATABASE.md
    ├── MASTERY_SYSTEM.md
    ├── DESIGN_SYSTEM.md
    ├── SECURITY.md
    ├── DECISIONS.md
    └── CHANGELOG.md
```

Codex MUST read relevant `/docs` before significant implementation.
Important decisions should record decision, reason, alternatives and
consequences---not merely `Q91 = E`.

## 44. Codex authority levels

### Level 1 --- may proceed

Code cleanup, obvious bug fixes, tests, and small UI corrections that do
not change product meaning.

### Level 2 --- report before implementation

New dependency, minor database change, meaningful internal logic change.

### Level 3 --- explicit approval required

Product-spec changes, paid services, authentication changes, major
database changes, personal-data changes, security changes, external data
sharing, destructive operations, or material data-loss risk.

For Level 3 Codex should provide reason, benefits, disadvantages/risks,
cost and alternatives.

## 45. Decision authority

-   **Product Owner:** final decision on educational policy, UX, school
    operations and important product changes.
-   **ChatGPT:** specification organization, comparison, design
    reasoning and Codex instruction support.
-   **Codex:** repository analysis, technical proposals, implementation,
    tests and technical-risk identification.

Important change flow: **proposal → comparison → Product Owner approval
→ implementation**.

## 46. Required pre-implementation audit

Before large Phase 1 changes, Codex MUST audit rather than rewrite.
Inspect repository structure, HTML/CSS/JS, current features, storage,
authentication, dependencies, reusable code, technical debt, security,
maintainability, PWA readiness and migration complexity.

Classify existing code as: - 🟢 reuse; - 🟡 modify and reuse; - 🔴
replace.

Compare frontend options (current stack / React / Next.js), validate
Supabase as the primary backend candidate, and compare low-cost
commercially suitable hosting. Produce a gap analysis: already
implemented / partial / missing / conflicting / obsolete / reusable.

## 47. Security baseline

Before production use, address authentication, authorization, PIN
hashing, server-side access control, sensitive-log avoidance, safe bulk
operations, auditability, backup/recovery, dependency/security review
and protection against accidental cross-student access. Security
decisions are Level 3.

## 48. Configuration strategy

Educational/operational values likely to change should not be
unnecessarily hard-coded. Examples: weak threshold, default test length,
pass threshold, review limit, XP multiplier and standard study target.

Target architecture supports global defaults and campus overrides.
Security/authentication/database fundamentals should NOT become casual
admin toggles.

## 49. QR strategy

QR codes may support student login assistance and printed-material deep
links. QR should be treated as convenience/navigation rather than
automatically becoming a security credential.

## 50. High-school expansion

The architecture MUST avoid assumptions that make the core account,
vocabulary, material, mastery, test and history models junior-high-only.

## 51. Product success principle

English Quest should reduce two kinds of friction:

**Student:** "I don't know what to study or review." → **"Do Today's
Quest."**

**Teacher:** "I don't know who needs help or what to assign." → **"These
students need attention, for these reasons, and these are the
recommended next actions."**

The product should become more intelligent as data accumulates without
requiring AI for every interaction.

## 52. Immediate next steps

1.  Create `PHASE_ROADMAP.md`.
2.  Create `PHASE_1_SPEC.md`.
3.  Create supporting architecture docs as needed.
4.  Prepare the Codex pre-audit prompt.
5.  Ask Codex to inspect the existing English Quest repository.
6.  Do **not** authorize a large rewrite during the first audit.
7.  Review findings and confirm frontend/backend/hosting choices.
8.  Approve the Phase 1 implementation plan.
9.  Begin implementation in feature branches.

## 53. Non-negotiable implementation rules

1.  Do not silently change approved product behavior.
2.  Do not introduce a paid service without review.
3.  Do not use AI where deterministic logic is adequate without a clear
    reason.
4.  Do not expose plaintext PINs.
5.  Do not erase important learning history through ordinary
    corrections.
6.  Do not merge major untested work directly into stable production.
7.  Do not treat a successful build as proof that Phase 1 is complete.
8.  Do not force the entire long-term specification into Phase 1.
9.  Do not make unsupported school-test score predictions.
10. Do not sacrifice student-data safety for the zero-cost target.
11. Do not perform a major frontend/backend rewrite before repository
    audit and approval.
12. Read project documentation before significant changes.

------------------------------------------------------------------------

## Appendix A --- Phase 1 core loop

``` text
Teacher
  ↓
Register student
  ↓
Register/import small real material dataset
  ↓
Student logs in
  ↓
Vocabulary study
  ↓
Test
  ↓
Deterministic scoring
  ↓
Answer history saved
  ↓
Basic mastery updated
  ↓
Teacher views results
  ↓
Repeat
```

## Appendix B --- Long-term learning loop

``` text
Material / school test range
          ↓
      Learning
          ↓
        Test
          ↓
   Answer history
          ↓
 Mastery / retention
          ↓
 Weakness / due review
          ↓
    Today's Quest
          ↓
 Teacher follow-up
          ↓
 School test result
          ↓
 Real-world errors
          ↓
 Reprioritized review
          └──────────────→ Learning
```

## Appendix C --- Major technology decision status

  Decision                           Status
  ---------------------------------- ----------------------------------------------
  Supabase                           Preferred candidate; validate in Codex audit
  Current HTML/CSS/JS                Existing implementation; audit for reuse
  React                              Candidate
  Next.js                            Strong candidate; not final
  PWA                                Preferred product direction
  Paid AI APIs in Phase 1            Avoid unless explicitly approved
  Full offline learning in Phase 1   Not required
  Online-first answer protection     Required
  Native mobile app                  Not required initially
  Phase 1 recurring infrastructure   Target approximately ¥0
  Major rewrite                      Requires audit + approval

**End of PRODUCT_SPEC.md**
