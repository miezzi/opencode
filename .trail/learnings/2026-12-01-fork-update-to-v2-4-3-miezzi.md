---
title: "Fork update to v2.4.3: nest the three shell providers and delete the fork's unread-shortcut block"
author: Miezzi
date: 2026-12-01
branch: sidebar
id: l-a9c168ef
scope: repo
status: active
src: agent
touches:
  - AGENTS.md
  - packages/app/src/sidebar/sidebar.tsx
---

## Decided

Target = tag v2.4.3 (the version in /opt/OpenCode/resources/opencode-cli.version), 391 upstream commits
over v2.4.1. Rebased with `git rebase --onto v2.4.3 v2.4.1 sidebar`; 14 fork commits replayed, 4 conflicts.

Conflict resolutions that matter for the next bump:
- routes.tsx: AutomationSourceProvider, HomeDataProvider and SidebarProvider are not alternatives. Nest them
  HomeDataProvider > SidebarProvider > AutomationSourceProvider > Shell.
- home/provider.tsx is now where Home's controllers are created, so the automations entry
  (`{ open: () => navigate("/automations") }`) moved there from HomeOverview; otherwise the Home automations
  button silently disappears (the option is optional and stories rely on that).
- inbox.tsx: upstream 2.4.3 registers the unread shortcuts (shift+alt+arrows) through
  createSessionRowNavigation with rowRefs. The fork's own cycleUnread + `command.register("sidebar-inbox")`
  block is now a duplicate and referenced `sections().unread`, which the new sections() memo no longer returns.
  Delete the fork block instead of re-adding `unread`. The card's sessionID prop and its
  `data-inbox-session` attribute existed only for that block and go with it.
- ui/src/icons/catalog.ts: upstream now ships `pin` (and `branch`). The fork's own pin had to go or the object
  literal repeats the key. `home` is still fork-only and stays.
- home/sessions/records.ts: the fork's byID index must skip the global root project (`project.id !== "global"`),
  as homeProjectForSession always did. Without it a session in the global project resolves to worktree "/" and
  "uses the session directory instead of the global root project" fails.
- sidebar/sidebar.tsx: DialogSessionSearch no longer takes an `archived` prop; it always queries archived too.

## Tried and ruled out

- Picking one provider at the routes.tsx conflict instead of nesting: typecheck passes but the sidebar or the
  automation entries break at runtime, and the typecheck does not see it.
- Keeping the fork's cycleUnread and teaching it the new sections() shape: no need, upstream covers it.

## Watch out

- The rebase rewrote the commit that touches AGENTS.md (the trail section), so the harness re-sent the file
  as changed several times mid-session. It is not a user edit.
- Running `bun typecheck` from the repo root failed on @opencode/site with "Cannot find module @opencode/locale"
  until `bun install --frozen-lockfile` ran: a fresh worktree needs the install before the monorepo typecheck.
- The /opt CLI version can move under you: re-read it before the rebase AND before the build. It stayed at
  2.4.3 for this whole session.
- Verify by typecheck plus `bun test` of src/sidebar, src/shell/titlebar and src/home; the sidebar's own 23 tests
  do not cover the inbox or the Home providers.
