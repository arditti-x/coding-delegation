# Build brief

Add a required field **Proof expected** to the `build-handoff-brief` skill and its checker in this repository.

No clarifying questions. Implement from this brief as written. Stay on branch `fix/brief-proof-expected`. Delete this file (`AGENT-BRIEF.md`) before opening the PR. Do not merge the PR.

## Goal

Make **Proof expected** a required field of a build handoff brief, meaning the screenshots, video, or test output the builder must attach to the PR. `check_brief.py` and the brief-guard fixtures / CI job must reject a brief where that field is missing or empty, exactly the way they already handle Assumptions, Who runs it, and Deliverables. Update `SKILL.md` (required-fields list + markdown template, frontmatter, and the “do not send a brief that is missing …” rule) to match.

## Repo

- Remote: https://github.com/arditti-x/coding-delegation
- Default branch: main
- Working branch: `fix/brief-proof-expected` (already pushed with this brief; stay on it)

## Constraints

- Small, focused change. Do not refactor the checker beyond adding this field.
- Keep the existing heading-and-stub rules: HTML comments, bare dashes, and empty checkboxes do not count as content.
- `--template` mode still checks only that the headings exist (the template stays intentionally blank under the new heading).
- Paths in this repo: `skills/build-handoff-brief/` and the `brief-guard` job in `.github/workflows/test.yml`. Update the workflow only if a new fixture or step is actually needed.
- Keep this copy's coding-delegation-specific frontmatter and “After writing” path (`skills/build-handoff-brief/check_brief.py`). Do not replace the frontmatter with the founder-kit wording.
- No secrets, tokens, or cookies in the PR, logs, or commit messages.
- Do not invent unrelated README or routing-doc rewrites.

## Assumptions

- The existing required-field mechanism in `check_brief.py` (`REQUIRED` list + `STUB` lines) is the right place to add this. Treat `## Proof expected` like `## Assumptions` and `## Who runs it`.
- The `brief-guard` job in `.github/workflows/test.yml` is the CI for this skill (template headings, complete fixture must pass, missing-fields fixture must fail).
- The README skills table / usage text that lists Assumptions, Who runs it, and Deliverables should mention Proof expected the same way.
- This change matches the same field being added in arditti/arditti-founder-kit; the guard script and fixtures should stay identical to that copy aside from paths.

## Who runs it

- The Builder reviews the PR and reports it. This repository is under `arditti-x/`, not `arditti/` or `arditti-home/`, so this session must not merge. Leave the PR open once CI is green.

## Deliverables

### Builder ships

- Updated skill, checker, fixtures, README mention, and CI job only if a new fixture/step is needed.
- A PR against `main` on this branch, with `AGENT-BRIEF.md` already deleted from the branch.
- The complete fixture includes a filled **Proof expected** section (e.g. attach test output or a screenshot of the guard run).
- The missing-fields fixture leaves **Proof expected** missing or empty so the guard reports it, in addition to the existing empty/missing fields already in that fixture.

### Requester runs

- Builder reviews the diff, runs `check_brief.py` locally against the fixtures and against a brief whose only defect is an empty **Proof expected**, and leaves the PR unmerged for the repo owner.

## Proof expected

- Paste the exact local `check_brief.py` output (template check, complete fixture pass, missing-fields fail) in the PR body.
- The `brief-guard` CI job (and the model-routing tests job, which should be unchanged) must be green on the PR.

## Success criteria

- `python3 skills/build-handoff-brief/check_brief.py --template skills/build-handoff-brief/SKILL.md` exits 0.
- `python3 skills/build-handoff-brief/check_brief.py skills/build-handoff-brief/fixtures/complete.md` exits 0, and that fixture has a non-empty `## Proof expected` section.
- `python3 skills/build-handoff-brief/check_brief.py skills/build-handoff-brief/fixtures/missing-fields.md` exits 1 and mentions Proof expected (missing or empty).
- A brief that has Assumptions, Who runs it, and both Deliverables sides filled, but an empty `## Proof expected`, exits 1 with `empty section: ## Proof expected`.
- PR is open against `main`. Brief file is gone. Session does not merge.

## Out of scope

- Do not change model-routing tests, other skills, or docs/agents except if a sentence already lists these required brief fields and would otherwise be wrong.
- Do not update arditti/arditti-founder-kit or any box-local skill directory; those are handled separately.
- Do not merge, tag, or change GitHub settings.

## Merge policy

- PR target: `main`
- Merger: do not merge. Leave the PR green and open.
- Do not merge if CI is red or the brief file is still in the PR. Do not merge in any case from this session.

## Who to notify

- No mid-job chatter. The Builder watches the PR on GitHub.

## Notes for executor

- Stay on `fix/brief-proof-expected`. Do not switch to main or create a different branch.
- Delete `AGENT-BRIEF.md` in a commit on this branch before opening the PR.
- Keep the checker standard-library Python.
- Place the new template heading after Deliverables and before Success criteria, unless a tighter fit is obvious; be consistent in the table and the template.
- Update the module docstring of `check_brief.py` so it names Proof expected alongside the other required fields.
