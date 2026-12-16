---
name: Feature
about: A unit of work from the plan
labels: feature
---

<!-- Write for a person who has not read the plan: whoever chooses what to build next, or a
     reviewer checking the pull request against this issue. Plain words and short sentences. The
     plan holds the file names, interfaces, and test names; this issue says what the work does and
     how a person can tell it is done. -->

## Objective
<!-- Two to four sentences: what a user can do or see when this is done, and where it fits
     ("the cards come in task 8"). Not "build task N as the plan describes". -->

## Why
<!-- The requirements it meets, each with a few plain words: "R1: each role sees only its units". -->

## Acceptance criteria
<!-- Behavior a person can check in the running app or in the pull request, with real values:
     "The chair sees 1 unit in the picker, the dean 8". Not test names; one closing line points to
     them. -->
- [ ] <What a user can do or see>
- [ ] <The edge or refusal case, as behavior: "any other username signs no one in">
- [ ] Each criterion has a test that was seen to fail first. The test names are in the plan.
- [ ] Documentation updated

## Not in this task
<!-- What a reader might expect here but comes later, with the task, issue, or milestone that does it. -->

## Depends on
<!-- The issues that must merge first, or "None". -->

## Links
- Requirement: <docs/requirements/... (requirement IDs)>
- Spec or plan: <docs/specs/... (section); docs/plans/..., task n>

## Definition of done
A pull request linked to this issue, reviewed as the project's `CONTRIBUTING.md` requires ("Who reviews" in projects on the AI-Assisted Software Engineering Standard), with green CI and proof that it works.
