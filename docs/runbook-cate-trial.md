# Runbook — Cate trial (multi-project pilot)

**Goal:** Run Cate as a daily IDE across real projects for ~1 week and decide whether
it earns a place in the workflow. Pilot on lower-stakes repos first; do **not** move
FMR / billable work onto it on day 1.

**Environment:** Debian 13, zsh, `mise`. Repo at `~/projects/nxt-level-systems/cate`.

---

## 0. Pre-flight — DONE

Already completed in the setup session, no action needed:

- `.mise.toml` created pinning `node = "20"`, trusted via `mise trust`.
- Node **20.20.2** + npm 10.8.2 installed (satisfies `engines: ">=20 <23"`).
- Verify on a fresh shell:

  ```bash
  cd ~/projects/nxt-level-systems/cate
  node -v        # expect v20.20.x  (NOT v25 — mise auto-switches in this dir)
  ```

  If it shows v25, your shell didn't pick up mise — run `mise install` here and
  reopen the shell. **Do not `npm install` on Node 23+** — node-pty's native
  build will fail.

---

## 1. Install & launch (~5–10 min)

```bash
cd ~/projects/nxt-level-systems/cate
npm install                 # runs postinstall patch-electron-name.sh
npm run typecheck           # sanity: should pass clean
npm run dev                 # Electron app with hot reload
```

`npm run dev` uses a **separate dev userData dir** — a dev session won't collide
with (or migrate to) a future packaged install. That's fine for the trial.

> Want a "real app" feel instead of dev mode? `npm run package:linux` →
> binary in `release/`. Slower to build; only do this if the dev build feels
> unrepresentative. Day-1: stick with `npm run dev`.

**Anticipated failure mode — terminals don't spawn / app errors on Terminal panel:**
that's a node-pty ↔ Electron ABI mismatch (Node built fine, Electron ABI differs).
Fix:

```bash
npx electron-rebuild        # @electron/rebuild is in devDeps
```

then re-run `npm run dev`. (Recent commit history shows terminal-create retry
work, so expect this corner to be the rough one.)

---

## 2. First run — add your projects as workspaces (~5 min)

On first launch with no restored session, Cate shows a **welcome overlay** on the
canvas (Open Folder / recent projects / shortcut cheat-sheet).

To set up the multi-project pilot:

1. **Left sidebar → Workspaces.** Each project = one workspace tab with its own
   persistent canvas.
2. Click an empty workspace row (folder-plus icon) → native folder picker →
   choose a project root. The workspace's terminals/explorer/git are now rooted
   there.
3. Add 2–3 pilot projects this way. Suggested: `cate` itself + one of
   `infranav` / a low-stakes repo. **Hold FMR back** until the tool proves stable.
4. Switching workspace tabs swaps the whole canvas; layouts persist per project
   and restore on restart.

---

## 3. Per-project setup to actually exercise the value (~10 min/project)

For each pilot workspace:

- **Open a Terminal panel**, confirm it spawns rooted at the project root, and
  start a real Claude Code CLI session in it. Quit Cate, relaunch — confirm the
  workspace, layout, and terminal scrollback come back.
- **Agent/MCP setup:** open the AI tool setup (sidebar agent setup → "Set up AI
  tools"). It detects installed CLIs (`which claude`, `which codex`, …), lets you
  pick tools, and scaffolds the native config files (`CLAUDE.md`, `.mcp.json`,
  `.codex/config.toml`, etc.). This is the feature most aligned with the current
  hand-maintained ops-deck config flow — test whether its generated configs match
  what you'd write by hand. **Review generated files before trusting them.**
- Open an **Editor** panel (Monaco) and the **Git** panel (stage/unstage, branch,
  diff) to check they're usable for normal edits.

---

## 4. What to evaluate (the actual decision criteria)

Track these over the week — these are why we're piloting, not "did it open":

- **Session fidelity:** after daily quit/relaunch, do all workspaces, panel
  layouts, and terminal scrollback survive *reliably*? (state loss = disqualifier
  for billable work)
- **Multi-project switching:** with 3+ workspaces open, is switching fast and is
  per-project state truly isolated?
- **Terminal stability:** long-lived Claude CLI sessions per project — any drops,
  hangs, or PTY death over a full day?
- **Agent-setup payoff:** does the MCP/config scaffolding save real time vs the
  current manual ops-deck approach, or just duplicate it?
- **Friction tax:** does the spatial canvas beat the current window/tmux setup,
  or is it neutral-to-worse for how you actually work?

---

## 5. Gotchas & rollback

- **Node:** only ever build/run with Node 20 (mise handles it in-repo). The global
  mise default stays Node 25 — untouched everywhere else.
- **Maturity:** v0.4.x, no real test suite. Treat as an experiment; keep
  tmux/native terminals as the fallback for anything time-sensitive or billable.
- **Not shipped:** the "orchestrator" (kanban + coordinated CLI agents) is
  docs-only — don't factor it into the decision.
- **Rollback is trivial:** it's just an Electron app. Stop using it; nothing is
  migrated out of your projects (Cate reads/writes each tool's *native* config
  files in place — review those if you ran agent setup).

---

## 6. Decision

End of week, one call:

- **Adopt** → package a Linux build (`npm run package:linux`), promote more
  projects, including FMR.
- **Drop** → stop launching it; revert any agent-setup-generated config files you
  don't want (they're in your project repos, visible in git).
- **Defer** → revisit after the next few releases (terminal/docking stability is
  actively changing).
