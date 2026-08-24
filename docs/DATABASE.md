# English Quest --- Database Design Constraints

**Status:** Pre-audit design constraints, not a final schema

The final schema must be proposed after Codex inspects the current
repository and approved before major migration.

## Core modeling rules

1.  Separate identity/account from student profile.
2.  Separate canonical vocabulary from material occurrence.
3.  Preserve learning events as historical records.
4.  Do not derive authoritative history only from mutable aggregate
    fields.
5.  Design mastery as derived/state data that can be recalculated.
6.  Use stable internal IDs; human-facing Student ID is not the database
    primary key.
7.  Model campus membership/history separately enough to support
    transfers.
8.  Avoid embedding one current spreadsheet's structure into the
    database.
9.  Avoid unnecessary personal data.
10. Design for later material versions, groups, assignments and school
    tests.

## Candidate conceptual entities

-   users / auth identities
-   students
-   teachers
-   roles / permissions
-   campuses
-   schools
-   student_campus_memberships
-   teacher_assignments
-   materials
-   material_versions
-   units
-   vocabulary_items
-   vocabulary_meanings
-   vocabulary_forms
-   material_vocabulary_occurrences
-   study_sessions
-   tests
-   test_questions
-   test_attempts
-   answer_events
-   mastery_state
-   corrections
-   audit_logs

Later phases may add: - groups / group_memberships - assignments -
review_schedule - quests - xp_events / badges - school_tests /
school_test_questions - parent_links / reports - issue reports

## Event integrity

Answer events should be append-oriented where practical. Corrections
should reference the original event rather than silently replacing
history.

## Multi-device safety

Submission design should consider unique attempt/item identifiers or
idempotency keys to reduce duplicate writes after retries.

## Deletion

Prefer soft deletion for important entities until retention/deletion
policy is finalized.

## Supabase

Supabase is the preferred candidate, not an irrevocable decision. Codex
must evaluate relational fit, auth requirements, Row Level Security,
cost and deployment complexity before recommending final adoption.
