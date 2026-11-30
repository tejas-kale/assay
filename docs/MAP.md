# Assay code map

Assay: a Mac Electron app for data analysis with Claude Code. Claude runs in a terminal pane; the app draws
notes, threads, data, runs and trust panes. The files in an analysis folder (`queries/`, `notes.md`, `.assay/`)
are the contract; there is no database. Rule: one place runs code, every run is recorded.

## Processes

- **Electron main** (`src/main`): windows, IPC, file watching, settings, updater, spawns the backend.
- **Preload** (`src/preload/index.ts`): the IPC bridge; channel types in `src/shared/ipc.ts`.
- **Renderer** (`src/renderer`): React UI. `App.tsx`, `components/` (one file per pane/tab), `tabs/` registry.
- **Server** (`src/server`): the MCP server (`sql`, `python`, trusted calcs, notes, steps, trust tools); runs Python through `kernel.ts`.
- **Python backend** (`python/analysis_*.py`): kernel (`analysis_kernel*.py`), SQL (`analysis_sql*.py`), ledger, lineage, trust, lint.
- **Plugin** (`plugin/`): Claude Code plugin loaded in the session: `hooks/` (conversation view), `skills/` (delegate, propose-trusted, resume, wrap-up).

## Modules

- `src/core`: pure logic, no I/O, most tests. `runs`, `notes`, `threads`, `steps`, `trust*`, `lineage`, `search`, `settings`, `windowLayout`, `bashGuard`, `keymap`, `*View.ts` (view models).
- `src/main`: `index.ts` (boot), `ipc.ts` (handlers), `backend.ts`, `windows*.ts`, `runFiles.ts`, `noteFiles.ts`, `trust*.ts`, `update.ts`.
- `src/server`: `index.ts`/`serve.ts` (MCP), `tools.ts`, `sqlRun.ts`, `pythonRun.ts`, `stepsRun.ts`, `trust*.ts`, `requests.ts`, `notes.ts`.
- `src/hooks`: Claude hook scripts (`bash.ts`, `write.ts`, `prompt.ts`, `decide.ts`): enforce the one-place-runs-code rule.
- `src/migrate`: one-off root/notes/denote migrations. `src/testing`: test helpers. `src/shared`: IPC types.
- Add a tab: `docs/developer/adding-a-tab.md` (registry plus 3 places).

## The analysis mod (outside this repo)

`~/Code/config/claude/analysis/hooks/`: the terminal-UI mod used outside the app; the app's server mirrors its tools.
Read the line ranges below, not whole files (register.tsx 2780 lines, model.ts 1093).

`register.tsx`:
- 1-163 imports, constants (`PANE`, `ANALYSES`, `QUERIES`), `ASSAY_APP` flag
- 164-550 note/thread edit helpers, cached tables, running a saved query (`queryCommand`, ~495 save-run-show)
- 551-844 Python kernel: start/stop/interrupt/restart, one Python run, trusted calcs
- 845-1008 `TOOLS` (sql, python, trusted, park, close, focus, order, note, revise_note, link_note, new_note)
- 1009-1154 `/an` command, picker setup, new analysis
- 1155-1292 app request files (`.assay/requests` and `replies`), polling
- 1293-1558 `register()`: all event handlers (session.start, prompts, tools)
- 1559-2005 `/an trust` review (streamed checks, `.assay/trust/<name>.json`)
- 2006-2780 pane drawing: `drawPane` 2032, `drawNotesOrThreads` 2132, `drawNoteFile` 2426, `drawData` 2556

`model.ts` (pure data, no `$`): 1-115 threads/targets/CSV; 116-349 note files and provenance labels; 350-475 Python runs and kernel events; 476-551 app requests; 552-677 Bash guard; 678-794 per-prompt rules; 795+ Org parsing, text layout (`fitHeights`, `columnsThatFit`).
Also: `trust.ts`, `HANDOFF.md` (intent, wins on product), `README.md`.

## Commands (repo root)

- `npm run dev` start app; `npm run check` = typecheck + lint + all tests + coverage bar (run before every commit)
- `npm run test:node` (node:test, `src/**/*.test.ts`, `plugin/node-tests`); `npm run test:py` (pytest in `python/`); `npm run test:mod`
- `npm run lint` (eslint, 0 warnings); `npm run lint:py` (ruff via `scripts/py.sh`); `npm run typecheck`
- Single test: `node --test src/core/runs.test.ts`. Integration: `npm run test:integration`. Install app: `npm run install-app`.
- Standards: `docs/developer/coding-standards.md`, `testing.md`, `ci-release.md`, `security.md`.

## Slice specs (`specs/slices/`, history; the code is the truth)

- slice-1: terminal, notes, threads; `slice-1-test-results.md` in progress (2026-11-02)
- slice-2b: trust labels, pinning, markers, SQL re-runs
- slice-3: shared kernel, Python runs, Plots; slice-3b: one `venv-assay`
- slice-4: Zettelkasten notes and trust review
- slice-5/6/7/8: backend in Assay / root layout / root notes / trust drafting (8 is `ready-for-agent`)
- slice-9: readable SQL (rules, lineage, steps), built
- slice-10: overviews, blocks, include by name, retype; 10a-10d built 2026-11-10
- slice-11: process, gates, auto-update; 11a-11c built, v0.1.0 released
- `config-repo-slice-1.md`: brief for the config repo (hide the pane inside the app)

## Agent brief

Assay is an Electron + React + TypeScript Mac app (Node 22, strict lint, 90% coverage, no baselines) with a Python backend, for data analysis with Claude Code. Its one rule: all code runs through the server into numbered immutable runs in `queries/`; never add a second execution path. Pure logic goes in `src/core` with a sibling `.test.ts`; I/O in `src/main` or `src/server`; UI in `src/renderer`. Read `docs/MAP.md` and `docs/developer/coding-standards.md`, then only the files you change. Finish with `npm run check` passing; commit on the session branch, no push.
