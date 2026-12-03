---
name: clear-caches-reset
description: Reset local dev state — clear build/tool caches, restart the local container stack, and reseed local data. Use whenever the user says "clear caches", "clear cache", "reset local state", "clear caches and reseed", or otherwise wants to wipe local build artifacts and start the local dev environment fresh. Generic fallback that detects the project's own cache locations, compose stack, and seed script; if the current project ships its own clear-caches-reset skill, follow that one instead.
---

# Clear Caches & Reset Local State (generic)

Reset a project's local dev state without assuming its stack. Detect everything; delete nothing you haven't identified.

## Step 0: Defer to the project's own skill

If the current project has its own `clear-caches-reset` skill (check `.claude/skills/clear-caches-reset/` at the repo root), follow **that** skill and stop here — a project-specific reset procedure always knows things this generic one can't (non-default cache dirs, container quirks, seed ordering).

## Step 1: Identify and delete build/tool caches

Detect what the project actually uses before deleting anything:

- **Next.js**: check `next.config.*` for a `distDir` override **before** assuming `.next/` — projects that override it (e.g. to `build/`) make an `rm -rf .next` a silent no-op, leaving stale route tables that cause phantom 404s. Delete the actual dist dir.
- **Vite**: `node_modules/.vite/`.
- **Turborepo**: `.turbo/`.
- **Generic**: `node_modules/.cache/` (jiti and misc tool caches), plus whatever the project's own docs (CLAUDE.md / AGENTS.md / README) name as cache/build output.

Do NOT delete `node_modules/` itself unless the user explicitly asks — reinstalling dependencies is a separate, heavier operation.

If a dev server is currently running, the user must stop it first — dev processes hold in-memory caches independent of the on-disk ones, so deleting files under a running server changes nothing.

## Step 2: Restart the local container stack (if any)

If the repo has a `docker-compose.yml` / `compose.yaml`, restart the stack with whichever engine the machine uses (`docker compose` or `podman compose`):

```bash
<engine> compose down
<engine> compose up -d
```

Two gotchas to handle:

- **One-shot migration containers** (a database migration tool, a `migrate` service, etc.): `compose up -d` returns when containers _start_, not when a one-shot migrator _finishes_. Resolve its container id (`<engine> compose ps -aq <service>`) and `<engine> wait` on it before seeding, or the seed can race a half-migrated database.
- **Port collisions with other checkouts/worktrees**: another checkout's stack may already hold the host port. Prefer a project-provided up-script if one exists (check `package.json` scripts for `db:up` or similar); otherwise surface the collision to the user rather than killing the other stack.

Verify the restart actually succeeded (`<engine> compose ps` — a service that's missing or "Exited" means startup failed; surface that, don't report success).

Never delete container volumes (`down -v`) — that's a destructive DB reset, not a cache clear. Ask first if the user seems to want that.

## Step 3: Reseed local data (if the project has a seed)

Check `package.json` scripts (or the project docs) for a `seed` script and run it with the project's package manager. Run it **after** the containers are up and migrations are done — seeds usually connect to the local DB. If there's no seed script, skip and say so.

## Reporting back

Keep it short: what caches were detected and deleted, whether the container stack restarted cleanly (or that there was none), and whether the seed ran. If anything was skipped or ambiguous (e.g. couldn't tell which dist dir the project uses), say so instead of guessing.
