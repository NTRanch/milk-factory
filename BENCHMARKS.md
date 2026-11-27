# Benchmarks

Machine: primo, 13th Gen Intel Core i7-13620H, 16 threads, 62 GiB RAM; cargo 1.100.0 (Arch rust 1:1.100.0-1).
Harness: hand-rolled on `std::time` (`benches/hot_paths.rs`, `harness = false`), zero new dependencies. Benches run in the bench (release) profile; examples run in the dev profile.
Load caveat: primo was under heavy multi-lane load when these numbers were measured (2026-11-27 night). Treat every number as a baseline, not a peak figure.


Workload definitions (the crate's canonical measured fixture, `run_measured_fixture`: buy the reduced roster, produce/harvest to the first milestone, claim it, fight, harvest again):

- `measured_fixture`: one fixture run = 130,870 production steps, repeated 201 times.
- `twin_run_determinism`: two fixture runs plus a trajectory-hash compare.

Measured (2026-11-27):

- measured_fixture: 201 reps in 4.48 s — **22,272.1 µs/rep** (~170 ns/step)
- twin_run_determinism: 2 runs in 35.4 ms, hashes equal

Example (`examples/headless_run.rs`): `steps=130870 hash=56a658fbff35ed7f`, identical on re-run.
