# Kinetic Order Book and Signal Engine

## An admitted continuum representation of the order book

C++20 bounded density estimation, operator-split evolution and causal feature publication.

## Density reconstruction and admitted evolution

This module has two numerical layers. Reconstruction maps visible resting quantity into a density on a logical price grid. Evolution applies a configurable continuum hypothesis to that density. Each layer has explicit admission and diagnostics, allowing reconstruction error, unstable steps and publication failure to be inspected independently.

```mermaid
flowchart LR
 A[Canonical events] --> B[Logical price grid and features]
 B --> C[Prepared density stencil]
 C --> D[SPH density evaluation]
 B --> E[Pressure and forcing plan]
 D --> F[Source / advection / diffusion]
 E --> F
 F --> G[CFL / positivity / mass-budget gates]
 G --> H[Committed density and signals]
```

## The density-evolution model

The continuum approximation is $\partial_t\rho+\partial_x(u\rho)=\nu\partial_{xx}\rho+s$. On a fixed 256-cell grid, forcing, advection and diffusion are split; finite-value, CFL, non-negativity and truncation-budget gates admit or reject a candidate. A mass ledger separates source mass, outgoing mass and numerical correction. Density and OFI/pressure features are distinct operators. The continuum approximation is not a literal queue-position model. Bounded substepping constrains numerical work; an invalid candidate must not become published state.

## Kernel, evolution and publication components

src/, include/kinetic/, tests/, docs/

[Detailed technical notes](docs/TECHNICAL_NOTES.md) document the implementation and model boundaries.

## Compact density reconstruction

For smoothing length h, the one-dimensional Wendland C2 kernel is

$$W(x,h)=\frac{3}{4h}(1-q/2)^4(2q+1),\qquad q=|x|/h<2,$$

with zero weight outside the support. Continuous normalization does not ensure an exact unit discrete sum. The implementation therefore supports explicit stencil normalization. Circular storage changes physical indexing, while distances follow logical price order.

| Boundary policy | Treatment at the window edge | Accounting interpretation |
| --- | --- | --- |
| Truncate | Drops invisible kernel support | Measures the visible loss under an open-window interpretation |
| RenormalizeSource | Renormalizes each source on its visible support | Preserves visible source mass within representation error |

The following analytic illustration evaluates the documented kernel at unit smoothing length. It explains support and symmetry. It contains no measured market density.

![Analytic unit-smoothing Wendland C2 kernel](docs/figures/wendland-kernel-geometry.svg)

## Evolution and a quantitative mass ledger

The forcing plan combines imbalance and normalized OFI into bounded pressure. Drift, gradient response, relaxation and source clipping then define transport velocity and source terms. The configured dynamics carry units and explicit bounds.

| Stage | Operation | Acceptance concern |
| --- | --- | --- |
| Source | $\rho^*=\rho^n+\Delta t\,S$ | Finiteness and negative candidate density |
| Advection | Upwind face flux using velocity sign | CFL admissibility and outgoing mass |
| Diffusion | Explicit discrete diffusion contribution | Stability budget and candidate validity |
| Commit | Admit the complete candidate and its ledger | Correction budget and generation coherence |

The ledger reports source mass, outgoing mass and numerical correction separately. A rejected candidate remains observable through its status. This decomposition supports diagnosis of a discrepancy rather than merely detection of a changed array.

The retained benchmark has 2,000 event samples and 100 field samples. A refresh policy needs a horizon, stale-state budget and load envelope. These measurements motivate that scheduling question. The smaller field sample count also limits tail-estimate precision.

[SPH contract](docs/SPH_NUMERICAL_CONTRACT.md) · [PDE runtime contract](docs/PDE_RUNTIME_CONTRACT.md)

## Performance & Quantitative Results

**Measurement protocol.** Apple M2, macOS 15.7.3, AppleClang 17, C++20 Release unless stated otherwise. The retained local runs had no CPU pinning or frequency control. The synthetic stream alternates bid and ask adds across 128 price offsets. Field preparation happens before the timed density calls.

| Timed call | Samples | p50 (µs) | p99 (µs) |
| --- | ---: | ---: | ---: |
| Canonical event | 2,000 | 5.35 | 10.45 |
| Prepared density field | 100 | 201.90 | 292.30 |

![Event processing and prepared field evaluation p50 and p99 in microseconds](docs/figures/kinetic-kernel-latency.svg)

### Interpretation

A prepared field evaluation costs **201.90 µs at p50**, compared with **5.35 µs** for a canonical event in this harness. The two calls deliver different outputs and their costs are measured separately. The difference motivates budgeting full field refreshes independently of event ingestion. With 100 field samples and histogram-based timing, the p99 is a diagnostic near the sample tail.

### Validation and limits

The **104-case Release and ASan/UBSan suites** cover contracts including mass accounting, numerical admissibility and density parity. Two repaired clock harnesses each passed **20 repetitions in Release and 20 under ThreadSanitizer**. Those results check implementations under the tested conditions. Empirical validation of the continuum model would require comparing its predictions or decisions with observed outcomes. [Raw benchmark](docs/BENCHMARK.log) · [Concurrency validation](docs/CONCURRENCY_TEST_STABILITY.md).

## Build & Usage

CMake 3.20+, C++20; optional POSIX IPC and AVX-512 support.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DKINETIC_ENABLE_AVX512=OFF
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure
./build/test_contract
```

The [local validation record](docs/LOCAL_VALIDATION.md) gives the tested configuration and the scope of its checks.


Benchmark used for the reported measurement:

```sh
./build/bench_pipeline
```

The optional profiles were qualified on the documented host; see [configuration results](docs/OPTIONAL_CONFIGURATIONS.md). Non-host SIMD was rejected explicitly, not benchmarked.

## Related Work & Documentation

- [Technical notes](docs/TECHNICAL_NOTES.md).
- Companion project: [macro-scale-bridge](https://github.com/TARCHIATO/macro-scale-bridge).
- [Numerical Accuracy and Model Misspecification in Optimal Execution](docs/NUMERICAL_ACCURACY_AND_MODEL_MISSPECIFICATION.md).
