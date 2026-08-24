# English Quest --- Phase Roadmap

**Status:** Approved planning baseline\
**Date:** 2026-08-24

## Development principle

Do not attempt the complete target product in one release. Each phase
must produce a usable, testable increment. A phase is complete only
after its acceptance criteria are met.

## Phase 0 --- Audit and architecture decision

**Goal:** Understand the current repository before rewriting anything.

Deliverables: - repository inventory; - current feature map; - reusable
/ modify / replace classification; - security and technical-debt
findings; - comparison of current HTML/CSS/JS vs React vs Next.js; -
validation of Supabase as the preferred backend/database candidate; -
hosting/deployment recommendation; - gap analysis against
`PHASE_1_SPEC.md`; - proposed Phase 1 implementation plan; - estimated
recurring cost; - risks and open decisions.

**Rule:** No large rewrite or destructive migration in Phase 0.

Exit condition: Product Owner approves the architecture and Phase 1
implementation plan.

## Phase 1 --- Core learning loop

**Goal:** Prove that English Quest works end-to-end with real students.

Core loop:

Teacher registers student/material → Student logs in → Vocabulary study
→ Test → Deterministic scoring → History saved → Basic mastery updated →
Teacher sees results.

Initial real-data scope: one proprietary material, one unit,
approximately 30--50 words.

Required: - foundational roles and permissions; - student ID + PIN and
QR + PIN-compatible authentication design; - student, school, grade,
campus basics; - canonical vocabulary/material schema; - vocabulary
cards; - English→Japanese and Japanese→English; - multiple choice and
written answers; - deterministic scoring; - answer history; - basic
mastery; - teacher result view; - temporary network interruption
protection; - critical automated tests; - development/production
separation; - audit/security baseline.

Exit condition: automated tests pass and staged trial succeeds with real
students.

## Phase 2 --- Learning engine expansion

Add: - richer question types; - improved audio; - stronger session
persistence; - multi-device continuation; - test templates and
configuration; - improved teacher test creation.

## Phase 3 --- Mastery, retention and review

Add: - advanced mastery model; - peak mastery vs current retention; -
forgetting model; - spaced review; - adaptive difficulty; - personalized
review intervals; - richer weak-word prioritization.

## Phase 4 --- Daily learning and engagement

Add: - Today's Quest; - workload adaptation; - missed-day replanning; -
goal projections; - XP, levels, streaks and badges; - cooperative
quests; - privacy-conscious rankings.

## Phase 5 --- Teacher operations

Add: - assignments; - primary/secondary teacher workflows; - follow-up
detection; - follow-up timeline; - teacher feedback; - groups and
dynamic groups; - bulk/annual student administration; - advanced
dashboards.

## Phase 6 --- Materials and school-test integration

Add: - richer import pipeline; - CSV/Excel/PDF/image workflows; -
material versioning; - QR-linked materials; - school test range and
result records; - school-specific trend data.

## Phase 7 --- Parents and AI-assisted features

Add selectively: - parent accounts and weekly/monthly reports; -
external report delivery where justified; - AI-assisted material
import; - school-test image analysis; - AI-assisted comments; - advanced
personalization / tutor functions.

AI must remain reviewable when it affects authoritative learning data.

## Cost gates

Before any paid service is introduced, document: 1. monthly/usage cost;
2. why it is needed; 3. free alternative; 4. trade-offs; 5. approval.

Security, backups and student-data safety override the zero-cost target.
