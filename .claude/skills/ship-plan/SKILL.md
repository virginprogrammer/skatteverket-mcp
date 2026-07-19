---
name: ship-plan
description: End-to-end delivery of an already-agreed plan/spec — implement it, open a PR, watch CI, and merge to the default branch once green. Use when the user says "implement the plan and ship it", "implement + PR + watch CI + merge", "build this and merge to main", or otherwise asks for the whole implement→PR→CI→merge loop to run to completion rather than stopping at a diff.
---

# Ship a plan (implement → PR → watch CI → merge)

The reusable loop for taking a written plan/spec all the way to `main`. Invoke it
when the user has already agreed on *what* to build (a plan doc, an issue, a spec in
chat) and wants the full delivery, not just a patch. If the plan itself is still
being decided, do that first — this skill starts once the design is settled.

## Preconditions (check before touching code)

- **A concrete plan exists.** A committed plan doc (e.g. `docs/*_PLAN.md`), an issue,
  or an explicit spec in the conversation. If the scope is vague, pin it down with the
  user before implementing — do not invent requirements.
- **You know the target branch.** Use the session's designated feature branch if one
  was given; otherwise create `claude/<slug>` off the up-to-date default branch. Never
  develop on or force-push `main` directly.
- **Merging is authorized.** This skill's contract *includes merging to the default
  branch*, which is outward-facing and hard to reverse. Proceed only when the user has
  asked for the merge (as in "watch CI and merge"). If they asked only for a PR, stop
  at the PR and confirm before merging.

## The loop

1. **Implement to the plan.** Follow the plan's change list; match the surrounding
   code's idiom, naming, and test conventions. Prefer the smallest correct change.
   Reuse existing patterns (e.g. an existing delete/endpoint/page for a new one).

2. **Verify locally before pushing — this is what keeps CI green.** Read the CI
   workflow (`.github/workflows/*.yml`) and run *those exact steps* locally: usually
   restore → build (the CI configuration, e.g. Release) → test. Fix warnings if CI
   treats them as errors. Do not push a red tree hoping CI differs.

3. **Add tests at the repo's altitude.** Cover the core rule the change introduces.
   Match the existing test surface — if the repo has only pure-domain tests, put the
   testable logic where those tests can reach it (a pure property/helper) rather than
   standing up a heavy new harness just for one assertion. Don't skip tests, and don't
   over-build them.

4. **Commit and push** to the target branch with a descriptive message that references
   the plan. Use `git push -u origin <branch>`; on network failure retry with
   exponential backoff (2s/4s/8s/16s).

5. **Open the PR** (only when the user wants one). Fill in the repo's PR template if
   present (`.github/pull_request_template.md` or `PULL_REQUEST_TEMPLATE/`), mirroring
   its headings; otherwise write a clear summary + test notes. Describe what changed
   and why, and call out anything the reviewer should know (migrations, follow-ups).

6. **Watch CI to a terminal state.** CI *success* is generally not delivered as a
   webhook, so poll the checks (GitHub MCP check-runs / PR status) until they settle
   — use the `Monitor` tool or a scheduled re-check rather than a foreground `sleep`.
   For long or flaky CI, `subscribe_pr_activity` catches failure events, and a
   `send_later` self check-in re-verifies state before merging.

7. **On red, re-diagnose and re-kick — one round is not the task.** Read the failing
   job logs, reproduce locally, fix, push, and return to step 6. Repeat until green or
   until a failure is genuinely out of scope — then report the diagnosis and where
   you're stuck instead of going silent. Getting-to-green *is* the deliverable here.

8. **Merge once green.** Confirm required checks passed and the branch is mergeable
   (no conflicts — resolve/rebase onto the latest default branch if needed), then merge
   via the platform (GitHub MCP `merge_pull_request`). Report the merge commit / PR URL.
   Don't leave the branch half-merged; if auto-merge is preferable, enable it and say so.

## Guardrails

- **Merge is the only irreversible step** — treat it with care. If required checks are
  failing, if the PR has unresolved review requests the user cares about, or if the
  diff drifted from the agreed plan, pause and confirm rather than merging.
- **Keep the PR focused.** One plan → one PR. Don't fold unrelated changes in.
- **Report faithfully.** If tests fail, say so with the output; if a step was skipped,
  say that. State "merged" only after the merge actually succeeded.
- **A subscription isn't done until the PR is merged or closed.** If you subscribed to
  PR activity, unsubscribe (or let it resolve) once merged; stop the moment the user
  says to.

## Definition of done

The plan is implemented, tests pass locally and in CI, the PR is merged to the default
branch, and you've reported the merge with its URL. Anything less is an interim status,
not completion.
