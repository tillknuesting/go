# Custom Go 1.27.4 Performance Fork (`tillknuesting/go`)

This fork of `golang/go` (based on `go1.27.4`) contains optional runtime/compiler optimizations for Go's SwissTable map implementation (`internal/runtime/maps`, `runtime`, `cmd/compile`), benchmarked alongside [tillknuesting/protobuf-go](https://github.com/tillknuesting/protobuf-go) (kept completely separate from this repo).

## Branches

| Branch | Go Spec Compliant? | Changes |
|---|---|---|
| **`perf-maps-spec`** | **Yes (100%)** | Preserves `chacha8rand` HashDoS seeds, randomized map iteration order, concurrent write detection, and mutation-during-iteration semantics.<br>1. Single `rand()` in `Iter.Init`, fused `Iter.Start` for `runtime.mapIterStart`, hardware-`ROR` + `TrailingZeros64` small-map `Iter.Next`.<br>2. Direct slot-0 write fast path on empty small maps in `runtime.mapassign_faststr`.<br>3. Single-allocation fused `smallMapStrStr` for escaping small `map[string]string` (1 × 320 B alloc instead of 48 B + 288 B = 2 allocs). |
| **`perf-maps-max`** | **No (opt-in tradeoffs)** | Everything in `perf-maps-spec`, plus:<br>4. Replaces cryptographic `chacha8rand` with `runtime.cheaprandu64` (wyrand) for `internal/runtime/maps.rand` (trades cryptographic HashDoS resistance for speed).<br>5. Skips randomization on small-map (`len <= 8`) iteration (deterministic slot order — upper bound for an unordered serializer iterator). |

## Benchmarks (Raspberry Pi 4 `arm64`, median of 3 interleaved rounds, `GOGC=100`)

Measured on `tillknuesting/golang-protobuf-json` using `tillknuesting/protobuf-go` (zero codegen):

| Benchmark | Stock Go 1.27.4 | `perf-maps-spec` | `perf-maps-max` | Allocs (Stock → Patched) |
|---|---:|---:|---:|---|
| `Marshal/SmallEvent` | 1,076 ns | 1,017 ns (-5.5%) | 954 ns (-11.4%) | 2 → 2 |
| `Marshal/MediumOrder` | 2,930 ns | 2,718 ns* (-7.2%) | 2,655 ns (-9.4%) | 2 → 2 |
| `Marshal/LargeBatch` | 356,026 ns | 322,829 ns (-9.3%) | 300,149 ns (-15.7%) | 2 → 2 |
| `Unmarshal/SmallEvent` | 2,756 ns | 2,406 ns (-12.7%) | 2,423 ns (-12.1%) | **4 → 3** (-16 B) |
| `Unmarshal/MediumOrder` | 8,506 ns | 8,143 ns (-4.3%) | 7,717 ns (-9.3%) | **10 → 9** (-16 B) |
| `Unmarshal/LargeBatch` | 1,105,391 ns | 1,063,470 ns (-3.8%) | 980,531 ns (-11.3%) | **1,087 → 587** (-8 KB) |

*\*Measured on `Patch A` (without fused alloc jitter); full logs in the companion research.*

`vtprotobuf` sees similar or larger wins (`LargeBatch` Marshal: 525 µs → 446 µs, -15.1%; `LargeBatch` Unmarshal: 1,537 µs → 1,332 µs, -13.3%, -500 allocs).

## Building & Optional Usage

Keep your system Go untouched and run this toolchain explicitly via `GOROOT`:

```bash
# Build once (requires an existing Go >= 1.24 toolchain as bootstrap):
cd src
GOROOT_BOOTSTRAP=/usr/local/go ./make.bash

# Use optionally without replacing /usr/local/go:
GOROOT=/path/to/go-fork /path/to/go-fork/bin/go version
GOROOT=/path/to/go-fork /path/to/go-fork/bin/go test -bench=. ./...
```

Switch between branches before running `./make.bash`:
```bash
git checkout perf-maps-spec   # 100% Go-spec compliant
# or
git checkout perf-maps-max    # maximum speed (wyrand + deterministic small-map iter)
```
