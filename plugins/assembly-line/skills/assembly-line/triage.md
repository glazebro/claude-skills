# Assembly-line triage

Every triage decision follows three rules: the confidence bar decides whether you may act alone, the cost line decides whether you must ask anyway, and the model tiers decide what each step runs on. Write each decision into the brief's triage log.

## The three rules

**Confidence bar.** You are _confident_ when the signals for a decision agree and match a row below, and the outcome does not change product behavior the user might not want. Confident and under the cost line: act, and log it. Not confident (signals conflict, the call is about taste or user-facing quality, or no row fits): ask with AskUserQuestion, giving your recommendation first and the reason.

**Cost line.** Always ask before, however confident you are:

- any step that runs 3 or more subagents (a deep review, a parallel build, a fan-out search)
- any subagent on the strongest tier
- a deep code review, a cross-model review, or a critic pass
- anything that spends money or posts outside the repo

Each ask names the pass, its level, the model tier, a rough token cost (small: one cheap agent; medium: a few cheap agents; large: a fan-out or a strong-model loop), and what is lost by skipping it. When the user declines, log it with the risk triage saw.

**Model tiers.** Name tiers, not model ids, and map them to what the session has (`/model`, the Agent tool's `model`):

| Tier      | Use for                                                                                                                          |
| --------- | -------------------------------------------------------------------------------------------------------------------------------- |
| strongest | The session itself (triage, grill, plan, deciding findings); critics; native code, maths, algorithms, concurrency; high security |
| mid       | Screens, wiring, fixture-driven tests; review fan-out agents; UX pass; medium security                                           |
| cheapest  | Mechanical work: metadata, renames, copy edits, scaffold edits, asset framing, ledgers, broad file searches                      |

Pick the lowest tier that can do the step well; raise it only for a stated reason (a failed attempt on the lower tier, or the user asking for the most thorough run).

Every step gets a tier, not only the passes: intake searches, the build, each review, CI fixes, comment fixes and the PR body. When a step's work sits below the session's tier, hand it to one subagent on that tier; the session keeps only the decisions. Log the tier with each step in the triage log.

## Token efficiency

- Scoped checks (the changed package, the touched spec) while iterating; the full check command once before each push.
- Grep before reading; read the hunk, not the whole file. Send broad multi-file searches to one cheap subagent and keep only its conclusion.
- Re-read the brief instead of re-deriving what an earlier step settled.
- After a review pass edits code, re-run checks, not the review. Re-review only what changed after the user requests changes.
- Give each subagent a tight brief and ask for a short summary back; split work by files so agents never redo each other's.
- Say so before doing something expensive when a leaner route reaches the same goal.

## Intake triage (Step 2)

Readiness checklist, each pass or fail with a one-line reason:

- **Outcome**: an observable result is stated.
- **Acceptance criteria**: present and testable.
- **Design**: UI work has a mockup or screenshot.
- **Who and where**: users, roles and environments are clear.
- **Dependencies**: upstream systems are named, with what happens when they are down or empty.
- **Existing data**: says whether saved content may change on deploy (default: it must not).
- **No duplicate**: no open or merged PR or sibling ticket covers it.
- **Premise holds**: the Step 1 premise check passed.
- **Size**: fits one change; otherwise propose a split.

Verdict: **groomed** if all pass; **partially groomed** if 1-3 fail or Outcome or Acceptance fails; **not groomed** if more fail or the premise is wrong. An idea is not groomed by definition.

| Situation                                                    | Grill depth                                   | Plan path              |
| ------------------------------------------------------------ | --------------------------------------------- | ---------------------- |
| Groomed, under ~50 lines, one area                           | Confirm scope in one or two questions         | Short plan in chat     |
| Partially groomed, or touches several areas                  | Full grill on the failing items and the edges | Plan through Gate 1    |
| Not groomed, an idea, a wrong premise, or a new user surface | Full grill; scope before any how question     | Plan mode if available |

## Plan-time triage (Gate 1)

| Pass                | Run when                                                                                                                                              | Level and tier                                                              | Auto or ask                                                  |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Frontend design** | New screens or components, a visual redesign, or UI with no mockup. Skip for logic-only, copy-only or fixes that keep the existing look.              | Load the skill in the session; no extra agents                              | Auto when the rule is clear; ask when the UI change is small |
| **UX pass**         | A user-visible flow changes: a new screen, a changed path through screens, forms, empty, error or loading states. Skip for invisible changes.         | One run on the mid tier                                                     | Auto when the app can be run locally; ask otherwise          |
| **Critic pass**     | The work is a whole app, feature or page meant to beat competitors, the user said "exceptional", or it is a first release of something users pay for. | Strongest-tier critic plus mid-tier builders, up to 3 rounds (large)        | Always ask                                                   |
| **Build split**     | More than one file-disjoint package of work, or work that mixes tiers.                                                                                | One subagent per package on the tier its work needs; else the session alone | Ask if 3+ agents or a strongest-tier agent                   |

A critic pass is the most expensive thing this skill can do. Recommend it only when the user-facing quality of the whole is the goal, and say what the cheaper UX pass would miss.

## Post-build triage (Step 6)

Run `git diff --stat` and `git diff --name-only` against the merge base, then pick a level for each pass. The highest level any signal triggers wins.

**Code review**

| Level   | When                                                                                                                                                              | What runs                                                      |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| none    | Only plain docs, a lockfile with no manifest change, or generated files. Agent-steering docs (`AGENTS.md`, `CLAUDE.md`, `.claude/`, `.github/`) are at least low. | Checks only                                                    |
| low     | Under ~150 changed lines, one area, no sensitive path                                                                                                             | One review pass on the mid tier, findings fixed in the session |
| medium  | ~150-800 lines, or several areas, or new logic files with weak test cover                                                                                         | Simplify pass, then a review pass with fixes, agents on mid    |
| high    | Over ~800 lines or ~40 files, or any sensitive path below                                                                                                         | Medium, then the deep multi-angle review (ask: large)          |
| + cross | A design trade-off was argued at Gate 1, or a high-risk security change where a second model's view matters                                                       | Cross-model review (ask: large)                                |

**Security review.** Sensitive paths: authentication, sessions, API route handlers, middleware, database access or migrations, row-level policies, file upload, secrets or env handling, payments, sanitizers, rendering user-supplied content, infrastructure touching identity, network or state.

| Level  | When                                                                            | What runs                                                                         |
| ------ | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| none   | No sensitive path, no new input handling, no new dependency                     | Nothing                                                                           |
| low    | A new dependency, new input handling, or a config change near a sensitive path  | One security-review pass on the session, scoped to the diff                       |
| medium | Touches one sensitive path                                                      | Security-review pass, then an exploit-style test for each finding you cannot call |
| high   | Auth, payments, data access rules or secrets change, or several sensitive paths | Medium plus a strongest-tier security angle or a cross-model review (ask: large)  |

**Running the levels through `branch-review`.** When `branch-review` is installed it brings its own skip, light and deep tiers. Assembly-line's level wins; map it this way:

- none: skip `branch-review`.
- low: run the code-review role once and leave out `branch-review`.
- medium: run `branch-review`, and decline its deep offer.
- high: run `branch-review --deep`.

Assembly-line asks the cost question for high once, then hands the answer on to `branch-review`, so the user is asked only once.

**UX pass and critic pass**: confirm the plan-time decision against the real diff. A UX pass planned for a change that ended up invisible is dropped (log it); a user-visible change that appeared during the build adds one.

## Role table

Resolve each role by checking the session's available-skills list (plugin skills appear as `plugin:skill`). Use the first one installed; if none is, use the fallback and log which one ran.

| Role                     | Candidates, in order                                                                                                    | Fallback                                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Grill                    | `grilling`, `grill-me`, `grill-with-docs`                                                                               | The inline rules in Step 3                                                                           |
| Frontend design          | `frontend-design:frontend-design`, `frontend-design`                                                                    | Match the app's existing design system; distinct empty, error and loading states                     |
| Review triage and passes | `review-kit:branch-review`, `branch-review`                                                                             | The levels above, run with the skills below                                                          |
| Simplify                 | `simplify`                                                                                                              | Skip and log it                                                                                      |
| Code review              | `code-review` (pass the level if it takes one, and scope it to the branch diff)                                         | One mid-tier subagent reviewing the merge-base diff against the convention docs                      |
| Deep review              | `review-kit:branch-review --deep`, `deep-review`                                                                        | Parallel mid-tier reviewers: correctness, security, tests, performance, maintainability, conventions |
| Cross-model review       | `review-kit:cross-review`, `cross-review`                                                                               | Tell the user no second model is set up and offer a deep review                                      |
| Security review          | `security-review`                                                                                                       | One subagent reviewing the diff against the sensitive-path list                                      |
| UX pass                  | `assembly-line:visual-review`, `visual-review`, `run`                                                                   | Run the app, capture the changed screens, review them for layout, states and accessibility           |
| Critic pass              | A project-specific critic skill first (for example `exceptional-pass`), then `assembly-line:critic-loop`, `critic-loop` | Offer to skip; there is no cheap stand-in for a critic                                               |
| Review comments          | A project skill such as `review-pr-comments`                                                                            | Step 7's comment rules                                                                               |
| PR creation              | A project skill such as `create-pr` (with `pr-description` for the body)                                                | `gh pr create --draft --base <PR base>` with Step 7's title and body                                 |

When a project-specific skill fills a role (a critic tuned to that project, a review skill with its own rules), prefer it: it knows that project's gates.
