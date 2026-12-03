---
name: prompt-creator
description: Hand the current task/plan to GitHub Copilot and have it draft a well-formed `/grill-me` interview prompt, then show the draft. Use when the user types `/prompt-creator`, asks to "have Copilot write a grill-me prompt", "turn this into a grill-me prompt", or wants a second model to frame the interrogation before grilling begins. Distinct from `/grill-me` itself (Claude interrogates directly from the raw task) and from `/cross-review` (multi-model audit of a finished thing) — this is specifically: Copilot authors the *prompt*, handed back for the user to run whenever they want (they say when — this skill never launches the interview itself).
---

The argument is: $ARGUMENTS

# Prompt Creator

Turn the current task into a sharpened `/grill-me` prompt by asking **GitHub Copilot** (a different model) to draft it. Copilot sees the task fresh, with no investment in the plan as currently framed, so it tends to surface the ambiguous branches worth interrogating rather than the ones Claude already has an answer for. The deliverable is the drafted prompt text itself — this skill hands it back and stops; running it through `/grill-me` is a separate, later call the user makes on their own.

## Step 1: Capture the task

The task to hand to Copilot is `$ARGUMENTS` if given. If no argument was passed, summarize the plan/task currently being discussed in this conversation — self-contained, so Copilot (which shares none of this conversation's context) can act on it without guessing. Write it to a workspace file:

```bash
WS="$(git rev-parse --show-toplevel)/.claude/.prompt-creator/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$WS"
```

Save the captured task to `$WS/task.txt`. If it references specific repo files, include their paths so Copilot can read them (read-only) for context. **Strip secrets**: never write `.env*`, `*.pem`, `*.key`, `*credentials*`, `*secret*`, or `id_rsa*` contents into `$WS/` — reference them by description instead.

## Step 2: Check Copilot is available

```bash
command -v copilot >/dev/null && echo "copilot present"
```

If the binary is missing, stop and tell the user: install it with `brew install --cask copilot-cli` then `copilot login` (the same one-time setup as `review-kit:cross-review`'s Team setup section). Don't fall back to drafting the prompt yourself — the point is a second model's framing.

The Copilot call needs this permission rule in the user's own `.claude/settings.local.json` (gitignored, per-developer — same rule `cross-review` uses, so it's likely already present if they've used that skill):

```json
{
  "permissions": {
    "allow": [
      "Bash(copilot --allow-all-tools --available-tools=view,grep,glob,report_intent -s -p:*)"
    ]
  }
}
```

Without it, the call just prompts for approval once — not a blocker, just note it if it happens.

## Step 3: Ask Copilot to draft the prompt

Write `$WS/meta-prompt.txt`:

```
You are writing an interview prompt for a DIFFERENT AI assistant (Claude) to use on a skill called /grill-me. That skill's job: interview a developer relentlessly about a plan or design until reaching shared understanding — walking down each branch of the design tree, resolving dependencies between decisions one-by-one, and for each question proposing a recommended answer.

Below is the task/plan the developer wants grilled. Read any referenced files for context (read-only).

TASK:
<paste task.txt>

Write the actual prompt text that should be handed to Claude to run this specific grill-me interview well. It should:
- Name the concrete decision points and ambiguous branches in THIS task (not generic advice about interviewing).
- Call out anything underspecified that a competent engineer would need pinned down before implementing.
- Be phrased as an instruction to the interviewer (Claude), not as questions addressed to the developer directly.
- Stay concise — this is a prompt, not an essay.

Output ONLY the prompt text, nothing else (no preamble, no "Here's the prompt:").
```

Run it with a hard timeout — Copilot can hang:

```bash
run_with_timeout() {  # run_with_timeout <seconds> <cmd...>
  local secs="$1"; shift
  "$@" & local cpid=$!
  ( sleep "$secs"; kill -9 "$cpid" 2>/dev/null ) & local wpid=$!
  wait "$cpid" 2>/dev/null; local rc=$?
  kill "$wpid" 2>/dev/null; return $rc
}
run_with_timeout 240 copilot --allow-all-tools --available-tools=view,grep,glob,report_intent -s -p "$(cat "$WS/meta-prompt.txt")" > "$WS/copilot-draft.txt" 2>&1
```

If `$WS/copilot-draft.txt` is empty or clearly an error after the call returns, tell the user Copilot didn't produce a usable draft and stop rather than fabricating one.

## Step 4: Show the draft and stop

Print the contents of `$WS/copilot-draft.txt` to the user as the drafted grill-me prompt — briefly, no extra commentary. Then stop. Do not launch the grill-me interview yourself; the user decides when (and whether) to run it — e.g. by pasting the draft into `/grill-me` themselves, or asking explicitly to run it now.
