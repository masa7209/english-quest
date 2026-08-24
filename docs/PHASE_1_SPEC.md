# English Quest --- Phase 1 Specification

**Status:** Implementation baseline, subject to Phase 0 repository
audit\
**Date:** 2026-08-24

## 1. Objective

Build the smallest production-shaped English Quest that proves the full
learning loop with real material and real students.

Phase 1 is intentionally narrower than `PRODUCT_SPEC.md`.

## 2. Required end-to-end journey

### Teacher

1.  Sign in with an authorized role.
2.  Register or import a small material dataset.
3.  Register a student.
4.  View the student's learning/test results.

### Student

1.  Authenticate using Student ID + PIN. Architecture must support QR +
    PIN.
2.  Open the assigned/available vocabulary unit.
3.  Study vocabulary cards.
4.  Take a test.
5.  Receive deterministic scoring.
6.  Have answers saved.
7.  See basic progress/mastery.

### System

1.  Enforce permissions server-side.
2.  Save learning events reliably.
3.  Update basic mastery.
4.  Preserve unsent answers during temporary connectivity failure.
5.  Expose results to the correct teacher/admin.

## 3. Initial data scope

Use one real proprietary material: - one unit; - approximately 30--50
vocabulary items.

Do not bulk-import the complete curriculum until the canonical data
model and end-to-end flow are validated.

## 4. Authentication

MUST: - support Student ID + PIN; - store PIN securely as a one-way
hash; - never display the current PIN to teachers; - allow authorized
PIN reset; - prevent cross-student access; - provide safe logout on
shared devices.

SHOULD: - structure login so QR can pre-identify the student and PIN
completes authentication; - allow appropriate session persistence on
personal devices.

Not required: - Google login; - email-based student recovery; - student
self-service recovery.

## 5. Roles

Minimum: - Student; - Teacher; - Campus Administrator / equivalent
elevated admin.

The data/permission design must not block later Material Administrator
and Global Administrator roles.

## 6. Student profile

Store only necessary data: - internal ID; - Student ID; - display/name
field; - school; - grade; - campus; - enrollment status; - teacher
assignment where implemented.

Do not require address, phone number or unrelated parent data.

## 7. Material and vocabulary model

MUST separate: - canonical vocabulary item; - meaning/form
information; - material occurrence.

Minimum material concepts: - material; - unit; - vocabulary item; -
material vocabulary occurrence/order.

Minimum vocabulary data: - English expression; - Japanese meaning; -
optional part of speech; - optional forms; - source/material linkage; -
display order.

Schema must permit future multiple meanings, inflections, examples,
audio metadata, tags and material versions.

## 8. Study UI

Student UI MUST be smartphone-first.

Vocabulary cards should minimally provide: - English; - Japanese; -
simple next/previous or efficient study progression.

Audio: - evaluate browser/device TTS first; - no paid voice API without
approval.

## 9. Test engine

Phase 1 MUST support: - English → Japanese; - Japanese → English; -
multiple choice; - written answer.

Tests may be based on the selected unit/range.

Scoring MUST be deterministic.

Written-answer normalization rules must be documented and tested.

## 10. Answer events

For each submitted item, save enough information to reconstruct the
learning event, including: - student; - vocabulary/question; -
direction/type; - submitted answer; - correct/incorrect/unanswered; -
timestamp; - test/session context.

Do not log secrets.

## 11. Basic mastery

Phase 1 uses a deliberately simple, deterministic mastery
implementation.

MUST: - distinguish at least unstudied / learning / weak / mastered or
an equivalent internal model; - update after scored attempts; - be
reproducible and tested.

The advanced forgetting/personalization model belongs to later phases.

Do not design Phase 1 in a way that prevents future separation of peak
mastery and current retention.

## 12. Teacher results

Teacher/admin must be able to: - locate a student within their permitted
scope; - view recent test/learning results; - view basic
mastery/progress.

Advanced follow-up automation is not required in Phase 1.

## 13. Connectivity

Phase 1 is online-first.

MUST: - preserve current answers during a temporary connection
failure; - distinguish unsent vs successfully saved state; - allow safe
retry; - avoid duplicate submissions where practical.

Full offline study and background synchronization are later-phase
features.

## 14. Security

MUST: - enforce authorization on the backend; - hash PINs; - validate
input; - avoid secrets in client code/logs; - separate environments
before real student rollout; - protect sensitive configuration using
environment variables; - record important admin actions where Phase 1
includes them; - avoid destructive silent data correction.

## 15. Data correction

If Phase 1 exposes manual correction: - original event must remain; -
correction must record actor/time/reason; - dependent mastery must be
recalculated.

If not needed for the first trial, the UI may be deferred, but the data
design should avoid destructive assumptions.

## 16. UI architecture

Use reusable components/tokens.

Student: smartphone-first.\
Teacher: PC-first.

Do not create a theme editor in Phase 1.

## 17. Supported priority environments

Test at minimum: - iPhone / Safari; - Android / Chrome; - iPad / Safari
where available; - teacher: macOS Chrome/Safari; - teacher: Windows
Chrome/Edge where available.

## 18. Testing

Critical automated coverage: - student authentication; -
authorization; - scoring; - answer persistence; - mastery update; -
retry/idempotency behavior where implemented.

Also perform manual responsive testing.

## 19. Deployment workflow

Preferred: feature branch → tests → Pull Request → review → main →
deployment.

`main` is stable. Production must have a rollback path.

Use Semantic Versioning and maintain `CHANGELOG.md`.

## 20. Phase 1 exclusions

Do NOT make these prerequisites for Phase 1 completion: - parent
portal; - AI tutor; - AI school-test OCR/analysis; - advanced forgetting
model; - full offline mode; - complex rankings; - cooperative quests; -
complete curriculum import; - high-school version; - free-form
student/teacher chat.

## 21. Acceptance criteria

Phase 1 is accepted only when: - core requirements are implemented; -
critical automated tests pass; - no unresolved critical defect blocks
the learning loop; - real material works; - Product Owner/teachers can
complete the teacher flow; - 3--5 students can complete the student
flow; - then 10--20 students can complete a broader beta; - scoring and
saved history are correct; - mastery updates correctly; - priority
mobile UI is usable; - temporary connection failure does not silently
erase current work.

Implementation completion alone is not acceptance.
