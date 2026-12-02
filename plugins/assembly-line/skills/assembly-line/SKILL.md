---
name: assembly-line
description: Carry one piece of work from a ticket or a plain idea to a shipped, verified change in any repo. It grills scope, plans, builds, proves, and triages at every step which passes the change needs (code review and security review at low, medium or high; frontend design; a UX pass; a critic or exceptional pass) and which model each step runs on, running confident cheap calls by itself and asking before anything token-heavy or uncertain. Use whenever the user types `/assembly-line`, says "run the assembly line", "take this end to end", "work this ticket", "pick up <KEY>", or hands over an idea and says go. Not for reviewing someone else's PR or only reviewing an existing branch (use branch-review or code-review).
---

The argument is: $ARGUMENTS

# Assembly line

Carry **one** work item from intake to shipped. The human settles scope and approves the plan once; after that you run hands-off, stopping only at the gates below and wherever [`triage.md`](triage.md) says to ask.

Read [`triage.md`](triage.md) now. It holds the rules every step uses: the confidence bar, the cost line, the model tiers, each pass's levels, and the role table that maps each pass to whichever skill is installed. This file only says _when_ to triage; `triage.md` says _how_.

Read the project's convention docs (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) and any project memory before Step 1. They supply what this skill leaves generic: the check command, test runners (including any end-to-end suite the check command leaves out), the default branch and PR base, branch naming, PR title and body rules, the CI system and how to read its logs, coding rules, and the **delivery mode** (pull request, or a direct push to the default branch). Where they say nothing, follow the codebase's dominant patterns and default to a pull request on GitHub.

**Who ships.** This skill owns delivery. A pass it calls (a critic, a review skill) stops before its own ship, merge, publish or submit step and returns control here.

The tracker is **read-only**: never comment on, edit or transition a ticket.

## The brief

Keep one running brief in chat. Every step writes to it, and later steps read it instead of asking again.

```
## <KEY or slug> brief
Source: ticket <KEY> | idea
Readiness: groomed | partially groomed | not groomed (+ failing items)
In scope / Out of scope:
Assumptions (unconfirmed):
Open questions for the owner:
Acceptance checks (testable):
Delivery: draft PR | direct push to <default branch>
Triage log: <step> → <pass>: <level>, <model tier>, auto | asked | declined — <one-line reason>
Follow-ups:
```

The triage log is the audit trail: every decision from `triage.md` lands there with its reason, so the hand-off can show what ran, what was skipped and why.

## Heartbeat

Anything that may take over a minute (checks, builds, end-to-end runs, review skills, subagents) runs in the background with a one-line start (what, why, rough time), a beat about every 3 minutes with the latest concrete signal, and a one-line finish. Slow is not hung: call something stuck only on a concrete signal, and ask before killing or retrying it. Wait on background work through its exit notification, never a scheduled wake-up.

## Step 1: Intake

1. Run `git branch --show-current`, `git status --porcelain` and `pwd`. Check `git worktree list` and recent `git log` for another session already on this work.
2. Preflight anything the delivery mode needs later (`gh auth status`, the remote, the CI tool), so a missing login surfaces now rather than after the build.
3. Resolve the work item:
   - **Ticket** (a key or tracker URL): fetch it with whatever tracker integration is connected, or ask the user to paste it. Read all of it: description, acceptance criteria (often custom fields), comments, linked issues, the parent epic, attachments and mockups.
   - **Idea**: restate it back in two sentences and treat it as **not groomed**. Step 3 does the grooming.
4. Search for prior work: `git log --all --oneline --grep=<KEY or keyword>`, `gh pr list --state all --search <KEY or keyword>`, sibling worktrees, and recently shipped features with similar names.
5. Read the domain docs and any architecture decision records that touch the area.
6. Check the premise against the code. If the item describes current behavior, confirm the code really behaves that way; a backwards premise changes the whole item.

Done when you can say in two sentences what is wanted and what already exists.

## Step 2: Readiness triage

Score the item against the readiness checklist in `triage.md` and write the verdict and failing items into the brief. Then make the first triage call: the **grill depth** and the **plan path** (see `triage.md`, "Intake triage"). A one-line fix with a clear premise gets a short confirm; an idea or a ticket that is not groomed gets the full grill.

## Step 3: Scope grill

Use the installed grill skill from the role table if there is one; otherwise grill inline:

- Scope first: what this explicitly does not include (name the tempting adjacent work), which users and environments, change to something existing or new, live dependency or stub and what the user sees when it fails, whether existing data may look different after deploy, and which one end-to-end happy path proves it.
- One question at a time, each with your recommended answer. If the codebase can answer it, look instead of asking.
- Write each answer into the brief. Anything only the owner or a designer can answer goes into Open questions.

Done when every in-or-out edge is resolved or parked.

## Gate 1: Scope and plan (human)

Draft the plan: files to touch, any schema or data migration, the tests (a failing test first for bugs, the end-to-end happy path), and the **pass plan** — run the plan-time triage in `triage.md` (frontend design, UX pass, critic pass, build model split) and list each pass with its level, model tier, rough cost and whether it will run automatically or ask.

Every path through this skill passes this gate, including the short-plan path for a small change (one question is enough there). Present the brief and plan for approval: through `ExitPlanMode` if the session is in plan mode, otherwise with AskUserQuestion offering **Proceed**, **Change the plan**, **Split** (propose which part ships now) and **Park** (stop; the owner answers the open questions). Approval authorizes everything in the plan that is marked automatic, including opening a draft PR. A direct push to the default branch is never covered by this approval; it asks again at Step 7.

## Step 4: Build

- Work on a branch named per the project's convention (default `<KEY or slug>-short-slug`) in a worktree under `.claude/worktrees/<slug>` when another session holds this checkout. Check that any dev-server port you need is free.
- If the pass plan includes **frontend design**, load that skill before writing UI code and design to it.
- Build on the model split the pass plan chose. When a package's work sits below the session's tier (mechanical edits, wiring, fixture tests), hand it to one subagent on that tier rather than doing it in the session. Subagents get a tight brief, disjoint files, the convention docs, "tests first", and the check command they must pass, and send back a short summary.
- For a bug, write the reproducing test first and watch it fail.
- Stub upstream and third-party responses with fixtures. Handle error, empty and unavailable states in code and keep them visibly distinct.
- Stay inside the brief; anything outside goes to Follow-ups. Commit in small, logical commits staged by path.

## Step 5: Prove

Run the scoped checks while iterating and the project's full check command once before moving on. Loop fix and re-run until it passes. Escalate instead of looping when the failure reproduces on a clean default branch (pre-existing), needs an environment you lack, or survives about three genuinely distinct fixes: show the failing output, your root-cause read, what you tried and a recommendation. Keep every gate at full strength while you fix: the fix is to the code, never a disabled check, a suppression, a lowered threshold or a skipped test.

Then run the end-to-end happy path the brief named, even when the check command leaves end-to-end tests out; a known local-only flake is noted and left for CI rather than retried in a loop. For a change that touches saved data, show an existing record before and after to prove nothing moved.

Tick off each acceptance check in the brief with how it was proved.

## Step 6: Pass triage and passes

Commit the build. Run the post-build triage in `triage.md` against the diff and the brief, write each decision into the triage log, then run the passes in this order. After any pass that edits code, re-run the check command and commit that pass's edits as their own commit (for example `review: security fixes`) before the next pass starts, so each pass sees a clean tree and its changes can be reviewed or reverted alone:

1. **Security review** at the chosen level. Fix confident findings. When unsure whether a finding is real, write a test that tries the hole: a passing exploit-style test turns maybe into fix; one you cannot make fail is strong evidence of a false positive.
2. **Code review** at the chosen level. Fix confident findings. Apply a style or structural finding only when a metric moves (complexity, nesting, duplication, parameter count); otherwise drop it.
3. **UX pass**, if triaged in.
4. **Critic pass**, if triaged in. It always asks first, and it may loop back to Step 4. A whole-product critic that ends by shipping (an app-store pass, for example) is not run nested: offer it at the hand-off as its own run.

Findings you cannot call by the confidence bar go to the user with your read and a recommendation.

## Step 7: Deliver

First re-read the acceptance checks and confirm each is met. An unmet or infeasible one is a stop, not a quiet change of scope.

**Draft PR** (the default): push the branch and open a draft PR against the project's PR base, using the PR-creation role from the role table. Title in the project's format (default `<type>: <plain summary> (<KEY>)`); body with summary, scope and out of scope, assumptions, how it was tested, and the triage log. Leave unknown fields blank and list them for the hand-off. Then:

- **Watch CI** in the background (`gh pr checks <n> --watch` by default; the convention docs name another CI's tool). On failure, read only the failed log (by default `gh run view <id> --log-failed`), fix the cause, re-run the checks, push, watch again. Root-cause a flaky test rather than re-running it green. If every job fails within seconds with an annotation and no log body, that is an account block (billing, spending limit): report it and stop, since no code change fixes it. Keep the branch current by merging the PR base in, never by force-pushing.
- **Mark ready** with `gh pr ready <n>` once green, so reviewers and bots start only on a green build.
- **Review comments**: use the installed review-comments skill from the role table. Wait about a minute, then poll once a minute for up to 5 minutes in a background loop. Fix confident-valid comments; reply with the reason on confident-invalid ones (resolve bot threads, leave human threads for their author); gate the unsure ones. Cap at three comment rounds.

**Direct push** (when the project's conventions say so): show `git diff --stat` and the triage log, and push only after the user says go.

## Gate 2: Hand off (human)

Send a push notification if the tool exists, then print: the PR URL or the pushed commit, a one-line summary, the brief with every acceptance check marked proved, the triage log (what ran, at what level, on which model, and what was skipped), findings gated for the user, follow-ups, fields left blank, and any whole-product critic offered for a separate run. Never merge. Offer to remove the worktree after the user merges.

When the user requests changes or new comments arrive, loop: understand the ask, build, prove, re-triage passes for the new diff only (a tiny safe edit needs no review pass), push, and hand off again.
