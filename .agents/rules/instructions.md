# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Universal Agent Diff: an interactive diff view VS Code extension for reviewing AI agent changes.

## Functionality

- Agent disk writes start a per-file review snapshot.
- Multi-root workspaces: each folder's Git repo is reviewed; non-Git folders skipped; side panel shows the repo when several are open.
- Nested repos (inside an open folder, even if the parent .gitignores them; submodules too) are found and reviewed on their own; new ones (git init / clone) picked up live.
- Inline Accept / Reject on every change.
- Added lines green; deleted lines shown as red blocks.
- Replacing one of several identical lines shows as one change (red directly above green), not a separate add + delete.
- My edits join an open review; otherwise ignored.
- My renames / moves in VS Code (Explorer) aren't reviewed; a pending review moves with the file.
- Snapshot cleared once everything accepted or rejected.
- Watches closed files; detects changes without opening them.
- Tracks env files even though they're gitignored: `.env`, `.env.*`, `*.env`, `.envrc`.
- Ignores changes restored by source control (discard, checkout).
- Side panel lists pending files with count badge.
- Hover file in panel: Accept all / Reject all.
- Reject all on agent-created file deletes it.
- New agent-created files get Accept / Reject / Delete; Reject empties the file, Delete removes it.
- Agent file deletions are reviewable: listed as "deleted"; Accept keeps it deleted, Reject restores it.
- Cmd+Down / Cmd+Up: next / previous change, only in a file with pending changes.
- Next / Previous Pending Change commands (Command Palette).
- Pending reviews persist across restarts; storage purged when empty.
- Reset Reviews command (Command Palette): drops all pending reviews in the current window's workspace (every repo in it, nested included; memory and storage; other windows untouched) and takes current disk content as the new baseline; files untouched, no reload.
- Local debug log (Output → Universal Agent Diff), off by default (Debug log level): file paths and review decisions only, never contents; never leaves the machine. Disclosed in README.

## Notes

- All code lives in `src/extension.ts`.
- `KNOWN_ISSUES.md` (repo root): open bugs, their cause, what was tried, next steps. Read it before working on one; update it when anything changes.
- `TEST_ME.md` (repo root) is an interactive demo: the user prompts their agent "Do test N in TEST_ME.md" (or a part, e.g. "test 1A") and reviews the result. Keep its tests in sync with the Functionality list above.
- Red deleted-line blocks use proposed API `editorInsets`.
- Requires `"enable-proposed-api": ["mattsessa.universal-agent-diff"]` in `~/.vscode/argv.json`.
- Without it, deletions fall back to red bar + hover.
- Install: `npm run install:local`, then reload window.
- Release: see "Releasing" in README.md. Give me the commands (`npm version patch|minor|major`, then `git push --follow-tags`); I run them myself. Pushing a `v*` tag triggers `.github/workflows/release.yml`, which builds the `.vsix` and publishes a GitHub Release.
- `.npmrc` sets `legacy-peer-deps=true` because typescript-eslint 8.56 declares a peer of TypeScript <6; remove it after upgrading typescript-eslint.
- Internal IDs (`interactiveDiff.*` commands/views, storage key) keep the old prefix on purpose.

## Instructions

- `.claude/CLAUDE.md` is a symlink to `.agents/rules/instructions.md`. Only edit `.agents/` files if necessary. Do not touch symlinks.

## Rules

- Do not edit files prior to my explicit consent.
- Run only the commands in package.json, and those required to test and devleop.
- Never install things on my computer.

## WARNINGS

- NEVER use git, it has no use to you.
