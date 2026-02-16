# Benchmarks

## CPU Benchmark Results

Measured on Ubuntu 24.04, GCC 13, `-O3 -march=native`, single-threaded.

### Intel Core i7-13700K (Raptor Lake)

| Operation | Throughput | Latency |
|-----------|-----------|---------|
| SHA-256 | 25.2 M ops/sec | 39.7 ns |
| Field Multiply | 18.1 M ops/sec | 55.2 ns |
| Field Square | 20.4 M ops/sec | 49.0 ns |
| Field Inverse | 156 K ops/sec | 6.4 us |
| Point Add | 4.7 M ops/sec | 213 ns |
| Point Double | 5.2 M ops/sec | 192 ns |
| Scalar Multiply | 85 K ops/sec | 11.7 us |
| Pubkey Create | 87 K ops/sec | 11.5 us |
| ECDSA Sign | 75 K ops/sec | 13.3 us |
| ECDSA Verify | 35 K ops/sec | 28.6 us |

### WASM (Node.js 20, V8)

| Operation | Throughput |
|-----------|-----------|
| SHA-256 | 1.54 M ops/sec |
| Point Add | 45 K ops/sec |
| Pubkey Create | 14 K ops/sec |
| ECDSA Sign | 12 K ops/sec |
| ECDSA Verify | 6 K ops/sec |

### Apple Silicon M2 (Metal GPU)

| Kernel | Throughput |
|--------|-----------|
| Field Multiply | 850 M ops/sec |
| Point Add | 120 M ops/sec |
| Scalar Multiply | 2.1 M ops/sec |

---

## Benchmark Methodology

- **Warmup**: 1000 iterations discarded
- **Measurement**: 10,000+ iterations, median reported
- **Isolation**: `taskset` to pin CPU core, `nice -n -20`
- **Turbo**: Disabled for consistency
- **CI**: [Continuous Benchmark Dashboard](https://shrec.github.io/UltrafastSecp256k1/dev/bench/)

## Running Benchmarks

### CPU

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSECP256K1_USE_ASM=ON
cmake --build build -j
./build/cpu/bench_comprehensive
```

### Metal

```bash
./build/metal/bench_metal
```

### WASM

```bash
node wasm/bench_wasm.mjs
```

## Comparison with Other Libraries

| Library | Lang | Scalar Mul | ECDSA Sign | Notes |
|---------|------|-----------|-----------|-------|
| **UltrafastSecp256k1** | C++20 | 85 K/s | 75 K/s | This library |
| libsecp256k1 (Bitcoin Core) | C | 70 K/s | 65 K/s | Reference |
| noble-secp256k1 | JS/TS | 8 K/s | 7 K/s | Pure JavaScript |
| elliptic.js | JS | 3 K/s | 2.5 K/s | Pure JavaScript |

> Note: Comparisons are approximate and depend on hardware and compiler.

---

## See Also

- [[Architecture]] — Why these design choices lead to performance
- [[GPU-Backends]] — GPU benchmark details
- [Live Dashboard](https://shrec.github.io/UltrafastSecp256k1/dev/bench/)
