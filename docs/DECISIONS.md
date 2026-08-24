# English Quest --- Decision Record

This file summarizes the major decisions established during the Q1--Q140
product interview. It is intentionally thematic rather than a raw answer
list.

## ADR-001 --- Staged implementation

**Decision:** Preserve the complete target specification but implement
in phases.\
**Reason:** Avoid a large, expensive, difficult-to-test first release.

## ADR-002 --- Free-first cost policy

**Decision:** Target approximately ¥0 recurring infrastructure cost in
Phase 1 where practical. Paid services require justification and
approval.\
**Exception:** Security, backup and student-data safety take priority
over zero cost.

## ADR-003 --- Student authentication

**Decision:** QR + PIN is the preferred UX, with Student ID + PIN
supported. QR alone is not authentication. PINs are not viewable and are
reset rather than recovered.

## ADR-004 --- Account lifecycle

**Decision:** Withdrawal/graduation disables normal use without
automatically destroying learning history. Design for re-enrollment and
future high-school migration.

## ADR-005 --- Campus transfer

**Decision:** Keep one student account and preserve learning history
across campus changes. Retain membership history and update access
permissions.

## ADR-006 --- Teacher assignment

**Decision:** Support a primary teacher plus multiple secondary
teachers. Assignment prioritizes workflow and does not automatically
define the entire permission boundary.

## ADR-007 --- Follow-up system

**Decision:** Detect follow-up needs using explicit learning rules
first; show reasons and recommended actions; preserve intervention
history.

## ADR-008 --- Parent feature timing

**Decision:** Parent reporting is a target feature but not Phase 1.
Parent views are concise reports, not raw teacher analytics.

## ADR-009 --- Goal prediction

**Decision:** Predict vocabulary-range mastery/progress, not unsupported
school-test scores. Replan missed work rather than accumulating endless
debt.

## ADR-010 --- Backup and logical deletion

**Decision:** Use logical deletion and staged backup strategy. Add paid
managed backup when scale/importance justifies it.

## ADR-011 --- Safe releases

**Decision:** Separate development and production, automate critical
tests, test with small groups, and roll out gradually.

## ADR-012 --- Error observability

**Decision:** Record actionable technical errors and simple user
reports, while excluding secrets.

## ADR-013 --- Data minimization

**Decision:** Store only data needed for English Quest. Do not duplicate
address/phone/parent contact data without a justified feature.

## ADR-014 --- Audit log

**Decision:** Important admin operations must be traceable, including
actor, time and before/after where appropriate. High-risk actions
require stronger confirmation.

## ADR-015 --- Corrections

**Decision:** Do not silently overwrite learning history. Preserve
original data and correction metadata, then recalculate dependent state.

## ADR-016 --- Trial rollout

**Decision:** Product Owner/teachers → 3--5 students → 10--20 students →
group/grade → campus → additional campuses.

## ADR-017 --- Phase completion

**Decision:** "Code complete" is not "Phase complete." Real-user trial
and acceptance criteria are required.

## ADR-018 --- Supported clients

**Decision:** Student UI smartphone-first; teacher UI PC-first.
Prioritize iPhone/Safari and Android/Chrome, then iPad and major desktop
browsers.

## ADR-019 --- Offline strategy

**Decision:** Long-term full offline/sync; Phase 1 online-first with
protection of unsent answers and safe retry.

## ADR-020 --- Design architecture

**Decision:** Reusable components and design tokens from Phase 1; future
theme support without building a theme editor now.

## ADR-021 --- Documentation

**Decision:** Keep product, phase, database, mastery, design, security,
decisions and changelog documents in `/docs`. Codex reads docs before
major work.

## ADR-022 --- Codex authority

**Decision:** Three change levels. Important
specification/cost/auth/security/data changes require explicit approval.

## ADR-023 --- Git workflow

**Decision:** Feature branches + automated tests + Pull Request + stable
`main` + rollback.

## ADR-024 --- Versioning

**Decision:** Semantic Versioning + CHANGELOG + Git tags/Releases.

## ADR-025 --- Admin configuration

**Decision:** Educational/operational values that may change should be
configurable globally and, later, per campus. Security/database
fundamentals are not casual toggles.

## ADR-026 --- Repository audit first

**Decision:** Before major Phase 1 implementation, Codex audits the
existing repository and classifies code as reuse / modify / replace. No
major rewrite before approval.

## ADR-027 --- Technology choices are provisional

**Decision:** Supabase is the preferred backend candidate; Next.js is a
strong frontend candidate. Neither becomes final until the repository
audit and Product Owner approval.

## ADR-028 --- Final authority

**Decision:** Product Owner makes final product decisions. ChatGPT
supports specification/comparison. Codex analyzes, implements and tests.
Level 3 flow is proposal → comparison → approval → implementation.
