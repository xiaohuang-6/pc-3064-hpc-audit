# PC-3064: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-3064` — *Analytical characterization of active sectors in finite-range dipole-conserving models*  
**Field:** `quantum_physics`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-3064`).

---

## 1. Problem Scope and Honest Boundary

> On an open chain with sites i = 0,…,L−1 and occupations 0 through d−1, conserve particle number N = Σ_i n_i and dipole moment X = Σ_i i n_i. For finite d ≥ 2 and range k ≥ 3, allow every rearrangement inside at most k consecutive sites that preserves N and X and respects the occupancy bound. A Krylov sector is the span of a connected component of the resulting configuration graph. At fixed nonzero filling ν = N/L and in typical dipole sectors with X/(NL) tending to 1/2, derive an analytical characterization of active components, including the largest component dimension D_max. With D the dimension of the fixed-(N,X) sector, determine where D_max/D tends to 0 (strong fragmentation) or 1 (weak fragmentation) as L grows. In cases with a filling-driven transition, test ν_c = 1/(k−2) on the low-filling side of the particle–hole symmetry point. For a higher-dimensional benchmark, use an open L-by-L square lattice with the same occupancy bound. Allow every rearrangement in a k-by-k block that preserves N and the two components of X = Σ_r r n_r. At fixed filling N/L² and centered dipole sector X/(NL) tending to (1/2,1/2), derive analytic connectivity criteria and the leading size dependenc

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `8` completed simulation/sweep shard(s) (`1152` total records; solver source `data/solve.py.gz`; zero non-finite entries; `0` reported failures where tracked; `0/0` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `8` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

**What remains open (not claimed here):**
Full resolution of the posed problem remains open.

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.py.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-3064`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `samples` | 144 |
| `results_1.json.gz` | `samples` | 144 |
| `results_2.json.gz` | `samples` | 144 |
| `results_3.json.gz` | `samples` | 144 |
| `results_4.json.gz` | `samples` | 144 |
| `results_5.json.gz` | `samples` | 144 |
| `results_6.json.gz` | `samples` | 144 |
| `results_7.json.gz` | `samples` | 144 |

- Total records verified: **`1152`**
- Compressed `data/` footprint: **`17.9 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"pc": 3064, "task": 0, "target": 144}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `D` | 1152 | 81 | 18084 | 3219.07 | 5035.55 |
| `L` | 1152 | 9 | 22 | 14.75 | 4.60299 |
| `M` | 1152 | 6 | 16 | 10.5 | 2.23607 |
| `X` | 1152 | 20 | 140 | 72.125 | 28.0696 |
| `components` | 1152 | 1 | 18084 | 841.352 | 2875.37 |
| `d` | 1152 | 2 | 3 | 2.5 | 0.5 |
| `frozen` | 1152 | 0 | 18084 | 750.332 | 2867.28 |
| `k` | 1152 | 3 | 6 | 4.5 | 1.11803 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `8` shards.
3. Exact recomputation of all `8` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *Untitled*, Reports on Progress in Physics, (2022) — https://arxiv.org/abs/2109.00548 [posed]
- *Untitled*, SciPost Physics, (2023) — https://arxiv.org/abs/2208.13800 [progress]
- *Universal Freezing Transitions of Dipole-Conserving Chains*, Phys. Rev. B 112 (2025) 125148 — https://arxiv.org/abs/2408.10321 [restated as open]
