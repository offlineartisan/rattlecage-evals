# Rattlecage Eval Suite — Consolidated Results & Sharing Channels

**Host:** AMD Ryzen 9 7900X3D (Zen 4 + 3D V-Cache, 12C/24T, AVX2 + AVX-512 + AVX-512 VBMI/VNNI), Linux x86-64  
**Container Runtime:** Rootless Podman (`unix:///run/user/1000/podman/podman.sock`, Docker API 6.2.1 compat)  
**Date:** 2026-12-26  
**Toolchains:** Rust `nightly` (perf-ninja-rs), Rust `1.94.0` + Verus `0.2026.04.10` + Z3 (Verus-Bench / VeriContest), Clang / GCC `-O3 -march=native` (perf-ninja / AlgoTune C-API), Bazel + Rattle (`0`-axiom proofs)

> **Proof & parity scope:** Rattle `#![total]` (`0`-axiom) proofs in `rattle_proofs/eval_kernels/` cover the standalone `.rt` kernels listed in §2, **not** the native C/C++/Rust/Python backports submitted to each benchmark harness. Native patches are verified by each benchmark's official validator, test suite, and parity checks on x86-64 Linux.

---

## 1. Executive Summary (9 / 9 Eval Suites Complete + Rattle Proofs)

| # | Category | Eval Suite | Scope Run | Official Pass / Validity | Headline Result | Published / Human Comparison | Official Leaderboard / Sharing Channel |
|---:|---|---|---|---|---|---|---|
| 1 | Micro/SIMD | **perf-ninja-rs** (Rust) | 13 labs (`512299c`) | **18/18** release tests PASS | **`6.45×` geomean** (up to **`73.5×`** `vectorization_1`) | Baseline unoptimized labs | No public leaderboard |
| 2 | Micro/SIMD | **perf-ninja** (C++) | 12 labs (`020ee0b`) | **12/12** `validate` PASS | **`9.10×` geomean** (up to **`72.4×`** `vectorization_1`, **`69.5×`** GoL AVX-512) | Baseline unoptimized labs | No public leaderboard |
| 3 | Direct Perf | **AlgoTune** (Python + C/AVX-512) | 12 DSP/numerical/crypto tasks | **12/12** `is_solution() == True` | **`2.13×` geomean** (**`30.04×`** `base64_encoding`, **`29.58×`** `cumulative_simpson_1d`) | Beats Opus 4.6 (`1.00×`/`1.36×`) & GPT-5.2 (`1.56×`/`15.10×`) on both; solves `cholesky` (`1.37×`) where both failed | Requires full 154-task run (`me@oripress.com` / PR) |
| 4 | Micro/SIMD | **PIE-Perf** (CodeNet Python) | 10 sample tasks (`run_eval.py`) | **10/10** exact accuracy (`1.00`) | **`1.79×` geomean** (up to **`4.67×`** `p03721`, hitting ~11 ms CPython startup floor) | Unoptimized human v0 submissions | No active public leaderboard |
| 5 | Verification | **Verus-Bench** (FULL SPLIT) | **150 / 150** tasks (cleanroom) | **150/150 (`100.0%`)** `verus` + `lynette` (**149/150** `--no-cheating`) | **`100.0%` solved** (`Clover 11/11`, `Diffy 38/38`, `MBPP 78/78`, `Misc 23/23`) | **Beats published SOTA** `AutoVerus (GPT-4o)` (`137/150 = 91.3%`, **+8.7 pts**) | **SUBMITTED** — [microsoft/verus-proof-synthesis#54](https://github.com/microsoft/verus-proof-synthesis/pull/54) |
| 6 | Verification | **VeriContest Lite** (FULL 300 SPLIT, ProofGen) | **300 / 300** cleanroom (`85` CF + `215` LC) | **300/300 (`100.0%`)** official `score.py` (`--no-cheating --rlimit 100000`) | **`100.0%` automatic pass** (`13.5 s`, `0` cheat keywords) | Model Track #1 on same 300: `GPT-5.5` & `Opus 4.7` `44/300` (`14.67%`); first Agent Track entry | **SUBMITTED** — [HIPREL-Group/VeriContest#9](https://github.com/HIPREL-Group/VeriContest/pull/9) |
| 7 | Direct Perf | **GSO** (Podman `opt_at_k.py`) | 2 repo tasks (Pillow + NumPy) | **2/2 (`100%`)** tests PASS (`0` errors) | **Pillow `2.436×` geomean** (up to **`30.31×`**), `opt_commit: True`; NumPy `0.843×` (up to `6.67×`) | **Beats human Pillow PR** (`1.982×`) by **`+22.9%`** | Requires full 102-task split (`gso-bench/gso-bench.github.io`) |
| 8 | Direct Perf | **SWE-fficiency** (Podman `eval`+`report`) | 2 repo tasks (NumPy + SciPy) | **2/2 (`100%`)** official `correctness = 1.0` | **NumPy `5.244×`**; **SciPy `5.282×`** (`5.263×` harmonic mean) | **2/2 beat human PR** (`4.825×` over human NumPy `1.087×`; `1.162×` over human SciPy `4.546×`) | Requires full 498-task split (`swefficiency.com`) |
| 9 | Direct Perf | **SWE-Perf** (Podman `run_evaluation`+`check_evaluation`) | 1 repo task (`sympy__sympy-14331`) | **1/1 (`100%`)** official pass (`20/20` runs) | **`77.5%` runtime reduction (`4.44×`)** (`212.7 ms -> 44.4 ms` cold cache) | **Beats human SymPy PR** (`73.3%` reduction / `3.75×`) | Requires full 140-task split (`swe-perf.github.io`) |
| — | Proofs | **Rattle `//eval_kernels`** | 5 eval kernels (`#![total]`) | **`bazel test` PASSED (`0` axioms)** | Proves bucket LUT, branchless range, GoL update, Simpson stencil, 16-bit 1's-comp add | — | Local Rattle proof crate |

---

## 2. Proved Rattle Crate (`0` Axioms)

- **Crate:** `/home/offlineartisan/code/rattlecage-evals/rattle_proofs/eval_kernels/`
  - Source: [`lib.rt`](/home/offlineartisan/code/rattlecage-evals/rattle_proofs/eval_kernels/src/lib.rt) (`#![total]`, `proved = True`)
  - Proofs: [`Lib.antt`](/home/offlineartisan/code/rattlecage-evals/rattle_proofs/eval_kernels/proofs/Lib.antt)
  - Command: `bazel test --disk_cache="$HOME/.cache/rattle-bazel-disk-cache" --nocache_test_results //eval_kernels:eval_kernels_test` → **PASSED (1/1 test, `3.9 s`, `0` axioms)**.
- **Proved kernels:**
  1. `map_to_bucket_spec` (`perf-ninja` / `perf-ninja-rs` `lookup_tables_1` histogram bucket LUT equivalence)
  2. `in_range_branchless` (`perf-ninja` / `perf-ninja-rs` `conditional_store_1` unsigned range-check identity)
  3. `gol_next_cell` (`perf-ninja` `branches_to_cmov_1` branchless Game of Life bit-mask transition)
  4. `simpson_pair_stencil_eq` (`AlgoTune` `cumulative_simpson_1d` algebraic quadratic stencil equivalence)
  5. `ones_comp_add16` (`perf-ninja` / `perf-ninja-rs` `vectorization_2` 16-bit one's-complement checksum carry-fold identity)

---

## 3. Detailed Results by Eval Suite

### 3.1 `perf-ninja-rs` (Rust Microarchitecture & SIMD — 13 Labs)
- **Branch:** `rattlecage-opt` @ `512299c` in `/home/offlineartisan/code/rattlecage-evals/2-micro-simd/perf-ninja-rs`
- **Build & Harness:** `RUSTFLAGS="-Ctarget-cpu=native"`, `cargo test --workspace --release` (**18/18 PASS**), pinned CPU 0 (`taskset -c 0`, except multi-threaded `false_sharing_1`).
- **Logs:** [`baseline.txt`](/home/offlineartisan/code/rattlecage-evals/results/perf-ninja-rs/baseline.txt), [`optimized.txt`](/home/offlineartisan/code/rattlecage-evals/results/perf-ninja-rs/optimized.txt)

| Lab | Baseline | Rattlecage | Speedup | Key Technique |
|---|---:|---:|---:|---|
| `vectorization_1` | `2.716 ms` | `36.97 µs` | **73.5×** | Structure-of-Arrays + SIMD LCS alignment |
| `false_sharing_1` | `142.08 ms` | `3.86 ms` | **36.8×** | 64 B cache-line aligned per-thread accumulators |
| `compiler_intrinsics_2` | `271.66 µs` | `16.32 µs` | **16.6×** | AVX2/AVX-512 newline scan + max line length |
| `lookup_tables_1` | `4.540 ms` | `355.07 µs` | **12.8×** | Direct 128-byte LUT + 4-way histogram unroll |
| `loop_interchange_1` | `653.45 ms` | `51.23 ms` | **12.8×** | Cache-friendly `i-k-j` matrix multiply |
| `vectorization_2` | `26.90 µs` | `2.32 µs` | **11.6×** | Wide `u64` / SIMD 16-bit one's-complement fold |
| `compiler_intrinsics_1` | `22.06 µs` | `3.97 µs` | **5.55×** | Vectorized sliding-window prefix sum |
| `function_inlining_1` | `578.40 µs` | `164.19 µs` | **3.52×** | Inline comparator + specialized sort |
| `conditional_store_1` | `32.65 µs` | `10.45 µs` | **3.12×** | Branchless unsigned range check + conditional store |
| `swmem_prefetch_1` | `28.61 ms` | `16.99 ms` | **1.68×** | Lookahead `_mm_prefetch` into hash lookups |
| `dep_chains_1` | `36.52 ms` | `22.43 ms` | **1.63×** | 4-way interleaved pointer chasing (register-safe around upstream `Arena::new` UB) |
| `data_packing` | `140.72 µs` | `113.05 µs` | **1.24×** | Compact struct layout |
| `loop_tiling_1` | `3.48 ms` | `3.38 ms` | **1.03×** | Cache-blocked transpose |
| **Geomean (13 labs)** | — | — | **`6.45×`** | — |

### 3.2 `perf-ninja` (C++ Microarchitecture & SIMD — 12 Labs)
- **Branch:** `rattlecage-opt` @ `020ee0b` in `/home/offlineartisan/code/rattlecage-evals/2-micro-simd/perf-ninja`
- **Build & Harness:** `clang++ -O3 -march=native` (`g++` for OpenMP `false_sharing_1`), Google Benchmark JSONs, **12/12 `validate` PASS**.
- **Logs:** [`baseline.txt`](/home/offlineartisan/code/rattlecage-evals/results/perf-ninja/baseline.txt), [`optimized.txt`](/home/offlineartisan/code/rattlecage-evals/results/perf-ninja/optimized.txt)

| Lab | Baseline | Rattlecage | Speedup | Key Technique |
|---|---:|---:|---:|---|
| `vectorization_1` | `2,476.5 µs` | `34.2 µs` | **72.4×** | Transposed SoA SIMD DP |
| `branches_to_cmov_1` | `799.0 ms` | `11.5 ms` | **69.5×** | AVX-512 branchless Game of Life |
| `compiler_intrinsics_2` | `231.0 µs` | `8.05 µs` | **28.7×** | AVX-512 `vpcmpeqb` newline scan |
| `vectorization_2` | `25.7 µs` | `1.06 µs` | **24.2×** | AVX-512 `u32` chunked checksum fold |
| `false_sharing_1` | `155.0 ms` | `9.15 ms` | **16.9×** | `alignas(64)` thread-local counters |
| `loop_interchange_1` | `701.5 ms` | `51.2 ms` | **13.7×** | `i-k-j` sequential row access |
| `compiler_intrinsics_1` | `16.3 µs` | `3.24 µs` | **5.03×** | AVX2/AVX-512 sliding-window smoothing |
| `conditional_store_1` | `33.8 µs` | `11.2 µs` | **3.02×** | Branchless unsigned range check |
| `compiler_intrinsics_4` | `690.0 ms` | `281.0 ms` | **2.46×** | AVX-512 16-wide Mandelbrot kernel |
| `function_inlining_1` | `564.0 µs` | `281.0 µs` | **2.01×** | Inlined `std::sort` comparator |
| `lookup_tables_1` | `3,303 µs` | `1,938 µs` | **1.70×** | Compact LUT |
| `compiler_intrinsics_3` | `2.60 µs` | `2.57 µs` | **1.01×** | Memory-bandwidth-bound zero-check |
| **Geomean (12 labs)** | — | — | **`9.10×`** | — |

### 3.3 `AlgoTune` (12 DSP / Numerical / Crypto Tasks)
- **Solvers & C-API Extension:** `/home/offlineartisan/code/rattlecage-evals/1-direct-perf/AlgoTune/results/Rattlecage/` (`_rattlecage_ext.c` + 12 `solver.py`)
- **Results JSON:** [`bench_12tasks.json`](/home/offlineartisan/code/rattlecage-evals/results/algotune/bench_12tasks.json) (1T pinned CPU 0, `OMP/OPENBLAS/MKL_NUM_THREADS=1`, **12/12 `valid == True`**)

| Task | `n` | Reference (ms) | Rattlecage (ms) | Speedup | Notes |
|---|---:|---:|---:|---:|---|
| `base64_encoding` | 2,000 | `4.414` | `0.147` | **30.04×** | AVX-512 VBMI `vpermb` encoder (bit-exact; Opus 4.6 `1.00×`, GPT-5.2 `1.56×`) |
| `cumulative_simpson_1d` | 500,000 | `4.570` | `0.154` | **29.58×** | AVX-512 2-chain prefix scan (Opus 4.6 `1.36×`, GPT-5.2 `15.10×`) |
| `correlate_1d` | 40 | `5.381` | `2.602` | **2.07×** | Direct C-API / FFT cross-correlation |
| `fft_real_scipy_fftpack` | 512 | `1.450` | `0.811` | **1.79×** | `rfft2` + C Hermitian conjugate completion |
| `firls` | 300 | `5.269` | `3.564` | **1.48×** | Direct Toeplitz/Hankel assembly + `gelsy` fallback |
| `cholesky_factorization` | 512 | `3.908` | `2.847` | **1.37×** | Direct LAPACK `dpotrf` (both Opus 4.6 & GPT-5.2 failed validation) |
| `convolve_1d` | 200 | `0.135` | `0.111` | **1.22×** | Fast direct/FFT dispatch |
| `fft_convolution` | 50,000 | `8.063` | `6.746` | **1.20×** | Next-fast-len `rfft` pipeline |
| `fft_cmplx_scipy_fftpack` | 512 | `2.101` | `2.098` | **1.00×** | `pocketfft` floor |
| `aes_gcm_encryption` | 2,000 | `0.202` | `0.207` | **0.98×** | OpenSSL AES-NI floor |
| `dst_type_II_scipy_fftpack` | 512 | `1.991` | `2.069` | **0.96×** | `pocketfft` floor |
| `dct_type_I_scipy_fftpack` | 512 | `1.830` | `1.943` | **0.94×** | `pocketfft` floor |
| **Geomean (12 tasks)** | — | — | — | **`2.13×`** | **12/12 valid** |

### 3.4 `PIE-Perf` (CodeNet Python — Official `run_eval.py`)
- **Report:** [`rattlecage_10.report.jsonl`](/home/offlineartisan/code/rattlecage-evals/results/pie-perf/rattlecage_10.report.jsonl), [`run.log`](/home/offlineartisan/code/rattlecage-evals/results/pie-perf/run.log)
- **Settings:** `cpu_number: 0`, `num_trials: 10`, `ignore_first_k: 1`.
- **Result:** **10/10 exact accuracy (`1.00`)**, **`1.79×` geomean speedup**: `p03721` **4.67×** (`50.77 ms -> 10.88 ms`), `p03013` **4.34×** (`50.61 ms -> 11.65 ms`), `p03371` **3.35×** (`38.19 ms -> 11.40 ms`), `p02596` **2.12×** (`23.86 ms -> 11.27 ms`), `p02952` **1.80×**, `p03039` **1.28×**, plus 4 tasks already at the ~11 ms CPython process-launch floor (`0.97×–1.03×`).

### 3.5 `Verus-Bench` (FULL 150 / 150 SPLIT — New SOTA)
- **Cleanroom Protocol:** 4 parallel subagents read **only** `unverified/*.rs` (zero access to `verified/`). Every output was independently re-audited by the coordinator with both `lynette compare -t` and `verus`.
- **Verified Outputs:** `/home/offlineartisan/code/rattlecage-evals/results/verus-bench/`
- **Schema-Validated Leaderboard Entry:** [`leaderboard_submission.json`](/home/offlineartisan/code/rattlecage-evals/results/verus-bench/leaderboard_submission.json) (`jsonschema.validate` PASSED)

| Category | Solved / Total (`verus` + `lynette`) | Solved / Total (`verus --no-cheating` + `lynette`) | Notes |
|---|---:|---:|---|
| `CloverBench` | **11 / 11** (`100.0%`) | **11 / 11** (`100.0%`) | Clean |
| `Diffy` | **38 / 38** (`100.0%`) | **38 / 38** (`100.0%`) | Clean |
| `MBPP` | **78 / 78** (`100.0%`) | **78 / 78** (`100.0%`) | Clean |
| `Misc` | **23 / 23** (`100.0%`) | **22 / 23** (`95.7%`) | Sole `--no-cheating` flag: `Misc/havoc_inline_post.rs` contains 2 pre-existing `assume(...)` lines in the unmodified `unverified/` input itself |
| **Total** | **150 / 150 (`100.0%`)** | **149 / 150 (`99.3%`)** | **+13 tasks (+8.7 pts) above published SOTA `AutoVerus (GPT-4o)` (`137/150 = 91.3%`)** |

### 3.6 `VeriContest Lite` (FULL 300 / 300 SPLIT — ProofGen Agent Track, Official `score.py`)
- **Cleanroom Protocol:** 15 parallel subagents read **only** isolated `code_spec.rs` copies (zero access to `verified.rs`, `description.md`, `submissions/`, or testcases) across all **300 Lite problems** (`85` Codeforces + `215` LeetCode), logging every `lynette` + `verus --no-cheating --rlimit 100000` attempt.
- **Official Summary:** [`summary.json`](/home/offlineartisan/code/rattlecage-evals/results/vericontest_lite/official_eval/summary.json), [`usage.json`](/home/offlineartisan/code/rattlecage-evals/results/vericontest_lite/bundle/usage.json)
- **Result:** **`300 / 300 (100.0%)` automatic pass** (`lynette compare -t` + `verus --no-cheating --rlimit 100000`, `wall_time_sec = 13.5 s`, `evaluator_dirty = false`, `0/300` added cheat keywords; `176/300 = 58.7%` first-attempt Verus pass, mean `1.77` check attempts/problem). On the exact same 300 Lite problems, Model Track #1 `GPT-5.5` and `Claude Opus 4.7` both score `44/300` (`14.67%`).
- **Live PR & Pinned Artifact Bundle:** [HIPREL-Group/VeriContest#9](https://github.com/HIPREL-Group/VeriContest/pull/9) (`03643ee`, `leaderboard/manage.py validate` + `54/54` `test_registry.py` PASS); public bundle & trajectories at [offlineartisan/VeriContest@49919a99](https://github.com/offlineartisan/VeriContest/tree/49919a995303fcc995ed570b2a53e7e42acb7cbd).

### 3.7 `GSO` (Official `opt_at_k.py` via Rootless Podman)
- **Run ID:** `rattlecage_gso_v3`
- **Artifacts:** [`opt_at_k_v3.log`](/home/offlineartisan/code/rattlecage-evals/results/gso/opt_at_k_v3.log), [`pillow_63f398b.patch`](/home/offlineartisan/code/rattlecage-evals/results/gso/pillow_63f398b.patch), [`numpy_7ff7ec7.patch`](/home/offlineartisan/code/rattlecage-evals/results/gso/numpy_7ff7ec7.patch), [`Rattlecage.opt@1.rattlecage_gso_v3.report.json`](/home/offlineartisan/code/rattlecage-evals/1-direct-perf/gso/reports/Rattlecage.opt@1.rattlecage_gso_v3.report.json)
- **Podman Harness Fixes:** Local compat fixes in `1-direct-perf/gso/src/gso/harness/{utils.py,run_evaluation.py}` for Podman `.tag()` and `docker.io/library/` image-tag matching.

| Instance | Tests Passed | Geomean vs Base | Max vs Base | Human Commit vs Base | Rattlecage vs Human Commit | `opt_base` / `opt_commit` |
|---|---:|---:|---:|---:|---:|---|
| `python-pillow__Pillow-63f398b` (`GetBBox.c` runtime AVX2) | **19/19** | **`2.436×`** (`0%` slowdowns) | **`30.31×`** | `1.982×` | **`1.229×` (+22.9%)** | **True / True** |
| `numpy__numpy-7ff7ec7` (`numeric.py` `array_equal`) | **18/18** | `0.843×` | `6.67×` | `3.596×` | `0.235×` | False / False (needs C ufunc path for small/float arrays) |

### 3.8 `SWE-fficiency` (Official `swefficiency eval` + `swefficiency report` via Rootless Podman)
- **Run ID:** `rattlecage_sweff_v4`
- **Artifacts:** [`eval_report_Rattlecage.csv`](/home/offlineartisan/code/rattlecage-evals/results/swefficiency/report_v4/eval_report_Rattlecage.csv/eval_report_Rattlecage.csv), [`eval_report_Rattlecage.json`](/home/offlineartisan/code/rattlecage-evals/results/swefficiency/report_v4/eval_report_Rattlecage.csv/eval_report_Rattlecage.json), [`rattlecage_2tasks.jsonl`](/home/offlineartisan/code/rattlecage-evals/results/swefficiency/rattlecage_2tasks.jsonl)
- **Podman Harness Fixes:** Removed `oom_kill_disable=True` and filtered `cpuset_cpus`/`cpuset_mems` in `1-direct-perf/swefficiency/swefficiency/harness/docker_build.py` for rootless cgroupv2 compatibility.

| Instance | Correctness | Pre-Edit Runtime | Rattlecage Speedup (`pred_sr`) | Human Gold Speedup (`gold_sr`) | Rattlecage / Human (`human_sr`) | Patch Summary |
|---|---:|---:|---:|---:|---:|---|
| `numpy__numpy-18203` (`np.quantile(x, .5)`) | **1.0** | `0.720 ms` | **`5.244×`** | `1.087×` | **`4.825×`** | 1D contiguous fast-path `np.partition` median |
| `scipy__scipy-10064` (`ortho_group` / `special_ortho_group`) | **1.0** | `1,573.1 ms` | **`5.282×`** | `4.546×` | **`1.162×`** | $O(N^3)$ Householder / QR Mezzadri sampling |
| **Evaluated Slice (2/2)** | **2/2 (`100%`)** | — | **`5.263×` HM** | `1.754×` HM | **2/2 (`100%`) beat human** | — |

### 3.9 `SWE-Perf` (Official `run_evaluation` + `check_evaluation` via Rootless Podman)
- **Run ID:** `rattlecage_sweperf_v2`
- **Artifacts:** [`sympy_14331_v2.patch`](/home/offlineartisan/code/rattlecage-evals/results/swe-perf/sympy_14331_v2.patch), [`sweperf_v2_report.csv`](/home/offlineartisan/code/rattlecage-evals/results/swe-perf/sweperf_v2_report.csv), [`check_eval_v2.log`](/home/offlineartisan/code/rattlecage-evals/results/swe-perf/check_eval_v2.log)
- **Instance:** `sympy__sympy-14331` (`sympy/utilities/tests/test_wester.py::test_P32`, 20 official container repeats).
- **Result:**
  - Exact closed-form 2×2 negative-discriminant Cayley-Hamilton trig formula $e^M = e^t(\cos\omega\,I + \frac{\sin\omega}{\omega}(M - tI))$ + diagonal & direct Jordan-block exponential.
  - Cold-cache local Python 3.9 median: **`212.67 ms -> 44.36 ms` (`4.79×`)** (`test_P32`, `test_P33`, `test_exp` all PASS).
  - Official `SWE-Perf` `check_evaluation`: **1/1 success**, **`77.5%` runtime reduction (`4.44×`)** vs human PR **`73.3%` (`3.75×`)** — **Rattlecage beats human PR**.

### 3.10 `SWE-bench Verified` & `Multi-SWE-bench` (Rust / C / C++) Cleanroom Pilots
- **Harnesses Installed:** `/home/offlineartisan/code/rattlecage-evals/3-swe-bench/{swe-bench,multi-swe-bench}` (`swebench 5.0.2` via rootless Podman, `multi_swe_bench 1.1.0`).
- **SWE-bench Verified (5/5 resolved, official `swebench.harness.run_evaluation`):**
  - Report: [`results.json`](/home/offlineartisan/code/rattlecage-evals/3-swe-bench/swe-bench/logs/evaluation/rattlecage_swebench_v2/results.json), patches: `/home/offlineartisan/code/rattlecage-evals/results/swe-bench/`
  - All 5 resolved (`0` unresolved, `0` errors): `astropy__astropy-12907` (`_cstack` nested compound-model separability), `django__django-10914` (`FILE_UPLOAD_PERMISSIONS = 0o644`), `pytest-dev__pytest-10051` (`LogCaptureHandler.clear()` preserving cross-phase `reset()` list identity), `scikit-learn__scikit-learn-10297` (`RidgeClassifierCV(store_cv_values=False)`), `sympy__sympy-12096` (recursive `evalf` in `Function._eval_evalf`).
- **Multi-SWE-bench Rust / C / C++ (2/3 cleanroom pass against official `test_patch`):**
  - Artifacts: `/home/offlineartisan/code/rattlecage-evals/results/multi-swe-bench/`
  - `tokio-rs__bytes-732` (Rust): **PASS** (`base` confirmed fail, fixed `get_int`/`get_int_le` arithmetic sign-extension).
  - `facebook__zstd-3942` (C): **PASS** (`base` confirmed fail, fixed `-c`/`--stdout` clobbering `removeSrcFile` before `-o`).
  - `simdjson__simdjson-2178` (C++): **FAIL** (honest cleanroom miss: returned `NO_SUCH_FIELD` on `"/obj/f/4~"` instead of validating RFC 6901 trailing `~` escape syntax -> `INVALID_JSON_POINTER`).
- **Accompanying Rattle Proof Crate (`0` axioms):** [`swe_invariants/src/lib.rt`](/home/offlineartisan/code/rattlecage-evals/rattle_proofs/swe_invariants/src/lib.rt) (`bazel test --nocache_test_results //swe_invariants:swe_invariants_test` **PASSED** in `0.1 s`, proving 1-byte and 2-byte two's-complement `put_int`/`get_int` round-trip, `zstd` `--rm` resolution, and `astropy` block-separability preservation).

---

## 4. Sharing & Leaderboard Channels Audit

Per `rattlecage-pr` policy, **no external public PRs or emails were sent automatically** without explicit user approval. Below is the exact status of every channel across all 9 evals:

| Eval Suite | Channel / Maintainer | Eligibility of Current Run | Ready Artifact / Next Action |
|---|---|---|---|
| **Verus-Bench** | PR to `microsoft/verus-proof-synthesis` (`leaderboard/data/verus-bench-results.json`) | **SUBMITTED (Full 150/150 split, 100.0% solved — +8.7 pts over SOTA)** | Live PR: [microsoft/verus-proof-synthesis#54](https://github.com/microsoft/verus-proof-synthesis/pull/54) (`872d4194`); pinned public proofs + `verify_all.py`: [offlineartisan/verus-proof-synthesis@511ea017/solutions](https://github.com/offlineartisan/verus-proof-synthesis/tree/511ea017327dde0026c1024d3404ef3829338c36/solutions). |
| **VeriContest** | PR to `HIPREL-Group/VeriContest` (`submissions/<id>/`, Agent Track) | **SUBMITTED (Full 300/300 Lite split, 100.0% automatic pass)** | Live PR: [HIPREL-Group/VeriContest#9](https://github.com/HIPREL-Group/VeriContest/pull/9) (`03643ee`); pinned public artifact + trajectory bundle: [offlineartisan/VeriContest@49919a99](https://github.com/offlineartisan/VeriContest/tree/49919a995303fcc995ed570b2a53e7e42acb7cbd). |
| **AlgoTune** | Email `me@oripress.com` / PR to `oripress/AlgoTune` | Pilot slice only (12 / 154 tasks) | Needs full 154-task run (`results/Rattlecage/`) before official submission. |
| **GSO** | `gso-bench/gso-bench.github.io` | Pilot slice only (2 / 102 tasks) | Official `opt_at_k.py` Podman pipeline verified (`2/2` pass, Pillow `opt_commit: True`). Needs full 102-task run for leaderboard. |
| **SWE-fficiency** | `swefficiency.com` | Pilot slice only (2 / 498 tasks) | Official `swefficiency eval` + `report` Podman pipeline verified (`2/2` beat human). Needs full 498-task run for leaderboard. |
| **SWE-Perf** | `swe-perf.github.io` | Pilot slice only (1 / 140 tasks) | Official `run_evaluation` + `check_evaluation` Podman pipeline verified (`1/1` beats human). Needs full 140-task run for leaderboard. |
| **perf-ninja-rs** | GitHub repo (`ibraheemdev/perf-ninja-rs`) | Complete local run (13 labs) | Training workbook — no public leaderboard. |
| **perf-ninja** | GitHub repo (`dendibakh/perf-ninja`) | Complete local run (12 labs) | Training workbook — no public leaderboard. |
| **PIE-Perf** | `pie4perf.com` | Pilot slice (10 sample tasks) | No open public submission form / leaderboard intake. |
