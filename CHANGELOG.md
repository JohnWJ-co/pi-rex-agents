# Changelog

All notable changes to `pi-rex-agents` are recorded here.

## 0.5.9 - 2026-12-01

### Fixed

- Corrected the generated `placement` documentation to match the minimized-only
  project-role placement lock.

### Verification

- Rex `0.1.0-preview.26` / API revision 29: `npm run test:integration:rex`
  passed 14/14; the full integration suite passed 24 tests with one Linux-only
  skip.

## 0.5.8 - 2026-11-26

### Fixed

- Resolve the current Rex session from `REX_BLOCK` when newer Rex versions
  omit `REX_SESSION`; the extension now registers its tools and commands in
  those panes. `REX_SESSION` remains supported as an explicit override.
- Adapt integration detection and test probes to resolve the session from the
  block instead of requiring the retired environment variable.

### Changed

- The project-role placement lock applies when `panes.mode` is `minimized`;
  other configured modes still allow an explicit per-call placement.

## 0.5.7 - 2026-11-23

### Changed

- Updated the Rex pane-background workaround to the current setting:
  turn **Settings → Interface → Panes → Fill with program colors** off.
  Removed the obsolete `Terminal → Padding color` fallback.

## 0.5.6 - 2026-11-23

### Changed

- Restored the original full-width colored backgrounds for subagent result
  messages. The intermediate border and partial-background experiments were
  temporary workarounds.
- Documented the Rex workaround for background bleed in the README and
  troubleshooting guide: disable **Match program backgrounds**, or set
  **Terminal → Padding color** to **Background**.

## 0.5.5 - 2026-11-23

### Changed

- Subagent result messages now use full-width green or red horizontal rules
  above and below the content. This is the agreed temporary visual workaround
  for the Rex/libghostty scrollback background bleed.

## 0.5.4 - 2026-11-23

### Changed

- Subagent result messages now use partial-width green or red backgrounds
  instead of rounded borders or full-width panels. The fill ends at the
  content, avoiding the Rex/libghostty scrollback background bleed while
  keeping results easy to scan.

## 0.5.3 - 2026-11-23

### Changed

- Subagent result messages now use rounded green or red borders instead of
  full-width background panels. This avoids the Rex/libghostty scrollback
  background bleed while keeping successful, failed and cancelled results
  visually distinct.

## 0.5.2 - 2026-11-15

### Changed

- Project-role launches now follow the configured `panes.mode`; a per-call
  `placement` override is ignored, so a minimized project role cannot be
  silently dispatched as split.

## 0.5.1 - 2026-11-14

### Changed

- When `.pi/agents` defines project roles, bare, global, and package-level
  subagent launches are blocked; only the named project roles are allowed.

## 0.5.0 - 2026-11-14

### Added

- `/subagents-version` command and a parent-session GitHub release check that
  reports when a newer version is available; set
  `PI_REX_AGENTS_UPDATE_CHECK=0` to disable the check.
- The README now embeds a 65-second demo video covering split, tab, and
  minimized subagent placement.
- The README and core operating docs now ship paired English and Simplified
  Chinese pages, with language links on every paired page.

### Changed

- Auto-exit child prompts and parent tool guidance now state that
  `subagent_done` is unavailable, so callers ask for a final summary instead
  of a tool call.
- Named agents with a model or thinking pin now ignore conflicting `subagent`
  request values; the launch acknowledgement reports the lock.

## 0.4.0 - 2026-11-11

First Rex-native release. The execution kernel is a hard fork of the MIT-licensed
3.7.2 Pi subagent kernel and ships inside this repository; no upstream npm package
is required.

### Added

- Rex is the only surface provider: `split` and `tab` placement, automatic
  result delivery, block/window lifecycle observation and cleanup.
- Managed worktrees with an absolute workspace contract, parent-owned review
  and explicit `worktree_list` / `worktree_remove` controls.
- Persistent specialists with inbox-driven follow-up turns, `caller_ping`
  task handoff and `subagent_stop`.
- Context-compression tool discovery for fresh, resumed, persistent and
  worktree handoff launches.
- Deterministic Rex integration harness with an isolated server and fake
  provider.
- `test/no-foreign-host.test.ts` guard over shipped TypeScript strings and
  Markdown.
- `/panes-mode` to switch split/tab/minimized and `/panes-maxPerTab` to set the
  per-tab split limit (1-10), with interactive selectors when called without
  arguments.
- `placement: "minimized"`: create a floating layer in the parent window and
  immediately minimize it to the Rex client tray. Minimized children keep
  running, do not consume `panes.maxPerTab` split slots, and restore at
  `panes.minimizedBounds` (default `[0.1, 0.1, 0.8, 0.8]`).

### Changed

- Configuration lives at `$PI_CODING_AGENT_DIR/rex-agents/config.json`.
- Public wording uses Rex terms: block, window and tab.
- `caller_ping` ends the current persistent task while keeping the specialist
  available; `subagent_done` without a current task keeps the session alive.
- A persistent child aborts a leftover run before `subagent_stop` shuts it down.

### Removed

- Pre-fork surface implementation, sidebar marker, Windows-specific launch
  paths and their exclusive tests.
- Legacy configuration migration; the old directory is never read or written.

### Verification

- `bash docs/p4/baseline/test-gate.sh`
- `npm run typecheck`
- `npm run lint`
- `npm run format:check`
- `npm run docs:tools:check`
- `npm pack --dry-run`
