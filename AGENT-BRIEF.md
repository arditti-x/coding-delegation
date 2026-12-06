# Build brief

## Goal

Add a live status protocol to the coding-delegation plugin so an orchestrator never reports stale coding status from a worker's activity or last report. Before any status reply, it must read live GitHub (or equivalent) PR/branch state, the cloud session or TTY pane output, and the newest commit on the branch, then answer from those sources.

## Repo

- Remote: https://github.com/arditti-x/coding-delegation
- Default branch: main (current head: 7ee5e47)
- Working branch (required): fix/live-status-protocol
- Stay on this branch. The brief is already committed here. Do not switch to a new `claude/*` branch.

## Constraints

- Keep the change small (ponytail): add the protocol to existing skills and docs; do not invent a new skill, script, or required brief field.
- This is a public plugin. Do not include personal names, private repo names, org fleet policy, or a specific incident PR number.
- There is no `herdr-claude-code` skill in this repo. Launch and babysit coverage lives in `skills/delegate-coding/SKILL.md`, `docs/agents/herdr.md`, `docs/agents/claude-code.md`, `docs/agents/cursor-cloud-agents.md`, and the README Usage section (step 7 today). Put the protocol there. Do not add a new required section to `docs/agents/_template.md` (that would force every agent file to change).
- Do not change `skills/build-handoff-brief/check_brief.py` or its fixtures. This is not a brief-field change, so a new checker or fixture does not fit naturally.
- Do not build new tooling or tests unless an existing test would break (it should not). Existing CI is `.github/workflows/test.yml` (`model-routing` and `brief-guard`).
- Patch-bump the plugin version from 0.4.0 to 0.4.1 in all four manifests: `plugin.json`, `.cursor-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`. Touch only the version field.
- Delete this file (`AGENT-BRIEF.md`) before opening the PR. It must not appear in the PR diff.
- No clarifying questions. Follow this brief as written.
- Do not merge the PR. arditti-x PRs need the repo owner's yes.

## Assumptions

- `origin/main` at 7ee5e47 is the correct base. Open PR #4 is unrelated (outsider billing-pool work) and must not be touched or used as a base.
- Orchestrators already have GitHub (or the forge of record) and session/pane access; this change is documentation and skill text, not a new API client.
- "Auth status check" sections in agent docs are about login/usage of the tool itself, not coding-job status. Do not conflate the two.

## Who runs it

Orchestrators and babysitters (builder seats and other agents using this plugin) run the protocol whenever someone asks for status of coding work, or when they summarize progress of a launched session. Humans reading the README follow the same rule. The text is the artifact; nothing is deployed.

## Deliverables

### Builder ships

- A "Live status protocol" section (canonical wording below) in `skills/delegate-coding/SKILL.md`. Update Token rules and Launch sequence step 6 so "monitor sparingly" cannot be read as "skip a live PR/session check."
- The same protocol, shortened to a babysit/monitor subsection that points at delegate-coding as source of truth, in `docs/agents/herdr.md`, `docs/agents/claude-code.md`, and `docs/agents/cursor-cloud-agents.md`.
- README Usage step 7 updated so status replies require a live read, not only "monitor on idle, blocker, or PR ready."
- Version 0.4.1 in the four plugin manifests.
- `AGENT-BRIEF.md` deleted before the PR is opened.
- A PR against `main` from `fix/live-status-protocol`. The PR body must start with a 0-100 confidence score, one line on what could be wrong, and the proof (commands run and their output). Do not merge.

### Requester runs

- After the PR is up, the requester mirrors the protocol into box-local skills (outside this repo) and leaves the PR unmerged for the repo owner.

## Proof expected

- `python3 -m unittest discover -s tests -v` passes (fixtures only, no real CLIs).
- Brief-guard still passes with unchanged fixtures:
  - `python3 skills/build-handoff-brief/check_brief.py --template skills/build-handoff-brief/SKILL.md`
  - `python3 skills/build-handoff-brief/check_brief.py skills/build-handoff-brief/fixtures/complete.md`
  - `! python3 skills/build-handoff-brief/check_brief.py skills/build-handoff-brief/fixtures/missing-fields.md`
- `AGENT-BRIEF.md` is absent from the PR diff.
- Paste the test and brief-guard output in the PR body. Note the files changed.

## Success criteria

- [ ] The protocol text is in delegate-coding, the three agent docs named above, and README Usage.
- [ ] Workers/babysitters are told to record a PR URL as soon as it exists and to report state changes when they happen (PR opened, CI green or red, marked ready).
- [ ] The PR is open against main, the brief file is gone, CI is running or green, and the PR is not merged.

## Out of scope

- Merging the PR.
- Changing routing, auth-check, model routing, or brief-field requirements.
- Adding a herdr-claude-code skill to this plugin.
- Box-local skill mirrors (requester does that after the PR is up).
- New scripts, linters, or CI jobs.

## Merge policy

- PR target: main
- Merger: do not merge from this session. Leave it open for the repo owner.
- Do not merge if: the brief file is still in the diff, CI is red, or the change includes private names or new tooling.

## Who to notify

- On idle: report the session URL and last live GitHub/session state (do not guess).
- On blocker: report the blocker with evidence from live state.
- On PR ready: report the PR URL, head SHA, and CI status. That is sufficient.

## Notes for executor

- No clarifying questions. Implement from this brief.
- Route is already chosen: you are the Claude Code cloud session on `fix/live-status-protocol`.
- Never edit a main checkout; stay on this branch.
- Delete this brief before opening the PR.

## Canonical protocol text

Use this wording (or a tight edit that keeps every rule). In the agent docs, a short subsection plus "see delegate-coding" is enough if every rule below is present at least once in delegate-coding and not contradicted elsewhere.

### Live status protocol

Before any status reply about coding work (including "status?", "is it stuck?", "where's the PR?", or an orchestrator progress summary), read live state first. Never infer status from a worker's tool activity, elapsed time, or its last report.

Read all three, then reply with what they show:

1. **PR search** by repository plus head branch, including the session's own branch names (for example `claude/*`, `fix/*`, `cursor/*`). Cover draft and open PRs, CI checks, and reviews.
2. **The cloud session or TTY pane's latest output** (Claude session, Herdr pane, Cursor Cloud Agent, or the equivalent for the surface in use).
3. **The newest commit on the branch** (SHA, subject, time).

Convert any UTC or `Z` timestamps to the user's timezone and label that zone. Do not paste raw `Z` times.

If a PR already exists, say so, including draft vs ready and CI. If there is no PR, report the branch head and the latest session output. Do not say "still being built" from a worker heartbeat.

### Checkpoints (workers and babysitters)

As soon as a PR URL exists, record it immediately in the task note or report line, not only at the end of the job. Report state changes when they happen: PR opened (draft or ready), CI green or red, marked ready for review.

This exists because an orchestrator once reported that a PR was not up and was still being built, after looking only at a background worker's activity. The cloud session had already opened the PR, CI was green, and the PR had been marked ready. A live PR search would have shown that.
