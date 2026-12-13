# AGENTS.md — milk-factory

## What this repo is

`milk-factory` — the `torogao-milkfactory` crate. A clean-room,
from-measurement reimplementation of the systems of **Milk Factory**
(v1.22, Unity), built for the Torogao remake programme by Nice
Thoughts Ranch. No assets, text, or code from the studied game are
included: every tuning number in `data/milk-factory-dynamics.ron`
cites the spec section it was measured from, and the roster content
is estate-original placeholder data only.

## Layout

- `src/` — the crate's Rust code; `src/main.rs` is the
  `milkfactory-smoke` binary.
- `data/milk-factory-dynamics.ron` — the measured tuning data.
- `tests/` — the test suite (it exercises the determinism fixture and
  the milestone/star-upgrade cross-system coupling).
- `docs/PHORGE-PLAN.md` — plan document in `docs/`.
- `Cargo.toml` — single-crate workspace manifest.
- `flake.nix` / `flake.lock` — reproducible dev environment (fleet pin).

## What the crate models

- A continuous per-girl stamina production cycle — rest regeneration,
  session auto-start at full stamina, production against a bare
  stamina drain, experience paid once at session end. There is no
  clock or day frame in the original; the caller's `dt` is the only
  time input.
- Harvest at a 1:1 conversion, at any time, uncapped.
- Account levels: thresholds of 100 XP, +100 per level, overflow
  discarded.
- A clicker battle loop: fixed damage steps, a kill only on strictly
  negative HP, a reward pool, and an upgrade ladder; enemy redraws
  come from a seeded xorshift64* (the original's draw is unseeded;
  the seeded form is what makes the remake deterministic).
- A milestone claim board: ten one-shot claims at account levels
  5–50, whose key rewards exactly fund the star-upgrade track.
- Stat and star upgrades with the measured cost growth.
- A reduced-first roster as data (4 of the measured 18 members);
  extending the roster is a data-only change — the loader bounds it
  (≤ 18, indices sequential from 1) and refuses unknown fields.

## Build / test / run

```sh
cargo build
cargo test
```

Manifest facts: package `torogao-milkfactory`, workspace package
edition 2024, `rust-version = "1.85"`, version 0.5.0, license
BSD-2-Clause, resolver 3; dependencies `ron = "0.8"` and `serde`
(workspace). Binary: `milkfactory-smoke` from `src/main.rs`.

## Conventions

- Dual-target law: the programme ships every title on native Linux
  **and** Android from this one crate plus its data file. Platform
  shells bind to the crate; systems and data live here only.
- Determinism: a fixed input stream replays to a fixed trajectory
  hash (FNV-1a 64), exercised by the test suite; the same hash must
  match on Linux and Android (the programme's S7 gate).
- Roster growth is data-only and must respect the loader bounds
  above; tuning numbers in the data file cite their spec section.

## Agent memory and skills

- Durable agent notes belong under `.agents/memory/` if that
  directory is introduced; check there before re-deriving facts.
- Repo-local skills, if added, live in the conventional skills slots
  (`.agents/skills/` for generic agents, `.claude/skills/` for
  Claude Code); none are present in the current tree.
