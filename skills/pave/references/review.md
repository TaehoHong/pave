# Review

## Purpose

Check requirement compliance and code quality with evidence before completion.

## Self-Review

1. Re-read the approved scope and inspect the actual diff.
2. Check for missing requirements and unrequested behavior first.
3. Check correctness, security, data integrity, compatibility, error handling,
   maintainability, and test quality.
4. Check whether the patch fixes the shared cause at its existing owner,
   duplicates a rule, adds a parallel path, creates a shotgun change, or
   introduces an abstraction without current use. Confirm the Existing Owner
   Check outcome recorded before implementation still holds against the actual
   diff. When no outcome was recorded and the diff adds a rule, validation, or
   transformation, run the search now and treat an unexplained duplicate as a
   major finding.
5. Apply the Test Value Gate to every new or modified test. Flag tests that
   duplicate existing coverage, assert implementation details, or cannot catch
   a realistic defect.
6. For a diff that changes a user-visible surface, check design-system
   compliance: reused components and tokens, no hardcoded value that an existing
   token covers, no parallel variant vocabulary, required states, accessibility
   baseline, system breakpoints, and recorded deviations.
7. Cite file and line evidence for actionable findings and rank them by impact.
8. Fix critical and major issues, rerun the covering tests, and review the
   resulting diff again.

## Completion Review

Before completion:

- compare the actual changed-file list and diff with the approved
  Implementation Contract;
- confirm that contract-external changes are absent or were reapproved;
- require fresh evidence for every acceptance criterion and declared
  verification command;
- report failed, skipped, or unavailable verification without converting it
  into a success claim; and
- require a human-review notice before merge for security, data-model,
  shared-abstraction, or architecture changes.

## Receiving Feedback

1. Read all feedback before editing so related items stay coherent.
2. Verify each suggestion against the current code, tests, project constraints,
   and prior user decisions.
3. Clarify feedback that can be interpreted in materially different ways.
4. Push back with technical evidence when a suggestion is incorrect, breaks
   compatibility, conflicts with an approved decision, or adds unused scope.
5. Apply accepted items one at a time and run the narrow covering test after
   each coherent change.

## Delegated Review

- In one brief, give the reviewer the original request, approved scope,
  relevant constraints, exact diff boundary, and where to find the diff and
  verification evidence.
- Have the reviewer use the request and approved scope to identify any
  plausible failure condition before reading the implementer's rationale or
  test results. The reviewer then checks that condition against the diff and
  verification evidence. If they already saw the implementer's conclusions,
  report it as a regular review.
- Treat a reviewer report as input, not proof. The main agent inspects the diff
  and reruns verification before making a completion claim.
