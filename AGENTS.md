# Agent Notes

## Operating loop

- Work from the Animus repo root. This checkout is git-only, so use `git` here unless `.jj/` is introduced later.
- Read this file, `README.md`, and the docs for the touched surface before editing.
- Use native Cairn lifecycle as the spec and plan surface. Accepted requirements live in `.cairn/specs/agent-harness-runtime/spec.md`; active work lives in `.cairn/changes/<slug>/`.
- Treat `.cairn/changes/<slug>/tasks.md` as the implementation plan for Ralph-style work. Do not create root `specs/` or `IMPLEMENTATION_PLAN.md` unless a future accepted change explicitly adopts them.
- If Cairn validation reports an active change that normal file listings hide, inspect `.cairn/changes` with ignored/untracked files included before assuming the lifecycle is clean.

## Implementation constraints

- Preserve functional-core / imperative-shell boundaries. Reusable crates must not gain ambient filesystem, process, network, credential, clock, terminal, provider, or persistence authority.
- Keep non-obvious numeric values named in code and scripts. Use BLAKE3 for stack-owned identities unless an interoperability surface requires a different algorithm.
- Keep positive and negative tests or fixtures together for validators, DTOs, adapters, policies, receipts, and lifecycle rails.
- Capture progress, blockers, evidence, and status in Cairn tasks/evidence/docs, not here. Keep this file operational and compact.

## Backpressure ladder

- Docs or lifecycle edits: run `nix run .#cairn -- validate --root .` plus the relevant `scripts/cairn/check-* --root .` rail named by the changed surface.
- Rust core or adapter edits: run the focused existing test before changes when practical, then after changes run at least `cargo test -p <crate>`; widen to `cargo check --workspace --all-targets` and clippy when the touched surface warrants it.
- Nickel config edits: change `config/repo.ncl`, regenerate with `scripts/config/export-nickel-configs`, then run `check-nickel-configs` or `nix run .#check-nickel-configs`.
- Steel policy or Ralph profile edits: run `scripts/cairn/check-steel-runtime-policy --root .`. For `scripts/ralph-drain-cairns.scm`, use Pi's Steel runner with `args: ["--self-test"]`. The sibling-stack helper is workspace-local at `../ralph-drain-stack.scm`; run its self-test from the workspace root and omit `--run` for plan checks.
- Agent completion edits: run `scripts/cairn/check-authoritative-agent-completion --root .`. Treat exact `COMPLETE`, process exit, queue emptiness, task deltas, and archive appearance as non-authoritative until current selected checks and a matching passing Cairn completion receipt bind the final subject.
- Release, dogfood, receipt, and conformance surfaces have named rails in `README.md`; run the smallest relevant rail and record concrete blockers instead of widening claims.

## Commit hygiene

- Preserve user changes. Do not `git add -A` when unrelated modified or untracked files are present.
- Use concise why-focused commit messages. Do not push unless explicitly asked. Never open or manage pull requests.

## Cross-Repo Rising-Tide Mandate

- **Never work around upstream bugs locally — fix them upstream:** Whenever an experiment, workflow, or integration uncovers a bug, missing primitive, performance bottleneck, or ergonomic gap in any of our repositories (`OnixResearch/*`, `onixcomputer/*`, `brittonr/*` — including `lattice`, `kiln`, `mneme`, `cairn`, `vein`, `octet`, `noble-lang`, `onix-core`, `OnixOS`, `rsi-lab`, and all `*-lab` repos), spawn a dedicated swarm worker (with a narrow Kiln claim) to fix it upstream in that repository with regression tests and merge to `main`, then immediately update the consuming repository and verify end-to-end.
- **No silent local workarounds:** Do not leave permanent monkey-patches or copy-pasted fallbacks in one repo for defects that belong in another owned repo; every improvement compounds across the entire ecosystem (*rising tides raise all ships*).

## Lattice-First Orchestration Mandate

- **Orchestrate multi-step & multi-lab workflows in Lattice (`*.ncl`), not Python or Bash glue:** Whenever a workflow chains two or more stages, invokes multiple `OnixResearch/*-lab` or fleet binaries, fans out parallel checks/arms, or branches on pass/fail/promotion gates, author and run it as a typed **Lattice Nickel DAG (`*.ncl`)** via `lattice` (calling compiled Rust CLIs directly from Lattice nodes, using native `Condition`, `Merge(All)`, and `Merge(First)` edges) rather than writing sequential Python or Bash orchestrator scripts.
- **Keep leaf helpers thin and atomic:** Python or shell scripts are strictly for single-node atomic compute/adapters (e.g., thin JSON formatting, GPU worker kernels, or single-stage unit logic), never for multi-stage pipeline orchestration, ad-hoc retry loops, or stringing together multiple lab tools.
- **Fix Lattice upstream when orchestration hits a gap:** If a workflow cannot be expressed cleanly in Lattice (e.g., missing node policy, timeout/resume behavior, or conditional merge edge case), apply the **Cross-Repo Rising-Tide Mandate** — fix it upstream in `OnixResearch/lattice` with regression tests and merge to `main` instead of falling back to Python/Bash orchestration.
