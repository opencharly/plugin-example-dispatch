# AGENTS.md — plugin-example-dispatch

Standalone plugin repo for the `exampledispatch` capability
(`verb:exampledispatch` + `verb:exampledispatchpeer`) — the reference F10
reverse-legs plugin. The plugin is a Go module at
`candy/plugin-example-dispatch/` (module path
`github.com/opencharly/plugin-example-dispatch/candy/plugin-example-dispatch`);
the root `charly.yml` only declares `discover: candy` so the repo is a project
and its candy is scanned.

Canonical files:

- `candy/plugin-example-dispatch/charly.yml` — the `plugin-example-dispatch:`
  candy entity (`plugin:` block, `plan:` check).
- `candy/plugin-example-dispatch/plugin.go` — the provider (`NewProvider()` +
  `NewMeta()`) and the `InvokeProvider` / `HostBuild` / peer paths.
- `candy/plugin-example-dispatch/schema/exampledispatch.cue` — the self-contained
  `#ExampledispatchInput`.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-internals:plugin` — the plugin authoring reference: the `plugin:`
  block, the unified Provider model, the per-plugin CUE-schema contract,
  placement. Load before touching the provider or schema.
- `/charly-internals:install-plan` — the executor reverse channel the dispatch
  legs ride.
- `/charly-internals:git-workflow` — before any git/PR action.

## Build / validate / test

- `go build ./...` in `candy/plugin-example-dispatch/` — compile the plugin
  module.
- `go test ./...` in `candy/plugin-example-dispatch/` — the plugin's Go tests.
- `charly box validate` at the repo root — the structural check (the candy +
  `plugin:` block, CUE schema).
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no**
  per-repo candy gate.

## Modify this repo

- Edit the `plugin-example-dispatch:` candy entity, the Go source, and
  `schema/exampledispatch.cue` **together**.
- The plugin is a reference/regression surface: its Go e2e (in charly core)
  drives the dispatch end-to-end; keep the peer verb and the dispatch verb
  consistent.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge on
  PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
