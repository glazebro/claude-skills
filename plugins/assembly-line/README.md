# assembly-line

Take one piece of work, a tracker ticket or a plain idea, all the way to a shipped change. At every step `assembly-line` triages what the change needs instead of running every pass on every PR. It also picks which model each step runs on.

| Skill                | What it does |
| -------------------- | ------------ |
| `assembly-line`            | Intake, readiness triage, scope grill, plan approval, build, prove, then the passes the change needs, then delivery as a draft PR (or a direct push where the project works that way), CI watch, review comments and hand-off. |
| `critic-loop`        | A strongest-model critic scores the real thing against the best in its class; cheaper builders fix it in non-overlapping packages; the critic re-scores until everything reaches the target. `assembly-line`'s critic pass. |
| `visual-review`      | Drives a real, visible browser through the screens a branch changed, with captions, before-and-after screenshots and a UX findings pass. `assembly-line`'s UX pass. |
| `review-pr-comments` | Fetches unresolved PR review threads, fixes the valid ones test-first one commit at a time, and resolves the threads. `assembly-line`'s comment step. |

## How the triage works

`assembly-line/triage.md` holds the rules every step uses:

- **Passes and levels.** Code review runs at none, low, medium or high, plus an optional cross-model review. Security review runs at none, low, medium or high. Frontend design, the UX pass and the critic pass each run only when the change calls for them.
- **Confidence bar.** When the signals agree and match a rule, `assembly-line` acts and logs it. When they conflict, or the call is about taste, it asks first and gives its recommendation.
- **Cost line.** It always asks first before anything that starts three or more agents, uses a strongest-tier subagent, runs a deep or cross-model review or a critic pass, or spends money.
- **Model tiers.** The session runs on the strongest model and makes the calls. Review fan-out, screen work and UX passes run on a mid-tier model. Mechanical work runs on the cheapest.

Every decision lands in a triage log in the brief and the PR body, so you can see what ran, at what level and why.

## Install

```
/plugin marketplace add glazebro/claude-skills
/plugin install assembly-line@claude-skills
/plugin install review-kit@claude-skills
```

`review-kit` supplies the review passes (`branch-review` and `cross-review`). `assembly-line` also uses these when they are installed:

- The official `frontend-design` plugin (`/plugin install frontend-design@claude-plugins-official`), for the frontend design pass.
- A grill skill (`grilling` or `grill-me`).
- The built-in `/simplify`, `/code-review` and `/security-review`.

It resolves each pass by role, so a missing skill falls back to an inline version or is skipped, and the triage log says which one ran. A project-specific skill that fills the same role, such as its own critic, takes precedence.

## Requirements

- Claude Code, `git`, and `gh` for the PR, CI and comment steps.
- The project's `AGENTS.md`, `CLAUDE.md` or `CONTRIBUTING.md` names its check command, default branch and delivery mode. Without them, `assembly-line` follows the codebase's patterns and opens a draft PR.
