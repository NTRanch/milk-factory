# CLAUDE.md — milk-factory

Read `AGENTS.md` first — it is the primary instruction file for this
repository. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills discovery: Claude Code skills for this repo, if added, live
  under `.claude/skills/`; none are present in the current tree.
- Memory: durable notes belong under `.agents/memory/` if that
  directory is introduced; check there before re-deriving facts.
- Preferred verification route, per the README: `cargo build` and
  `cargo test` — the test suite exercises the determinism fixture
  (FNV-1a 64 trajectory hash) and the milestone/star-upgrade coupling.
- Keep tuning changes in `data/milk-factory-dynamics.ron` cited to
  the spec section each number was measured from.
