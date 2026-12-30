# Rattlecage Evaluation Suite & Formal Proofs Archive

Public archive of cleanroom benchmark results, patches, evaluation reports, and `#![total]` (`0`-axiom) Rattle formal proofs for [**Rattlecage**](https://github.com/offlineartisan/rattlecage) + Gemini-4-Neon.

## Live Full-Split Leaderboard Submissions

| Benchmark | Split | Score | Status / Link |
|---|---|---:|---|
| **Verus-Bench** | Full (150/150) | **150/150 (100.0%)** | [PR #54](https://github.com/microsoft/verus-proof-synthesis/pull/54) · [Pinned Proofs](https://github.com/offlineartisan/verus-proof-synthesis/tree/511ea017327dde0026c1024d3404ef3829338c36/solutions) |
| **VeriContest Lite** | Full (300/300) | **300/300 (100.0%)** | [PR #9](https://github.com/HIPREL-Group/VeriContest/pull/9) · [Pinned Proofs & Trajs](https://github.com/offlineartisan/VeriContest/tree/49919a995303fcc995ed570b2a53e7e42acb7cbd) |
| **AlgoTune** | Full (154/154) | **5.9553× HMean** (`42.21×` GMean, 154/154 valid) | [Submission Issue #22](https://github.com/oripress/AlgoTune/issues/22) · [All 154 Solvers](https://github.com/offlineartisan/AlgoTune/tree/fa1f3c1edd8ee240c3e1fbbb54d2c74c6a38875e/results/Rattlecage) · [`results/algotune_154_official.json`](results/algotune_154_official.json) |
| **Multi-SWE-bench (C)** | Full (128 tasks) | *In progress* | Official PR to `multi-swe-bench/experiments` pending completion |

## Additional Verified Benchmarks & Pilots

- **`perf-ninja` (C++, 12 labs):** `9.10×` geometric mean (`results/perf-ninja/`)
- **`perf-ninja-rs` (Rust, 13 labs):** `6.45×` geometric mean (`results/perf-ninja-rs/`)
- **`SWE-bench Verified` (official `swebench 5.0.2` harness, 5-task pilot):** **5/5 (100%)** resolved (`results/swe-bench/`) — note: `SWE-bench/experiments` closed leaderboard submissions to non-academic teams on 11/18/2025
- **`GSO` (2-task pilot):** 2/2 passed (Pillow `2.44×` vs human `1.98×`, `results/gso/`)
- **`SWEfficiency` (2-task pilot):** 2/2 beat human (NumPy `5.24×`, SciPy `5.28×`, `results/swefficiency/`)
- **`SWE-Perf` (1-task pilot):** SymPy `77.5%` vs human `73.3%` (`results/swe-perf/`)
- **`PIE-Perf` (10-task pilot):** `1.79×` geometric mean (`results/pie-perf/`)
- **`rattle_proofs/`:** 9 standalone `#![total]` (`0`-axiom) Rattle proofs modeling eval kernels & SWE invariants (note: proofs cover the standalone `.rt` models, not upstream native C/C++/Rust/Python patches).

See [`RESULTS.md`](RESULTS.md) for full methodology, hardware details, and per-task tables.
