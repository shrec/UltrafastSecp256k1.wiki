# GPU Backends

UltrafastSecp256k1 supports four GPU compute backends for batch-parallel elliptic curve operations.

## Backend Comparison

| Backend | Hardware | Status | Batch Size | Key Strength |
|---------|----------|--------|------------|-------------|
| **CUDA** | NVIDIA (sm_86+) | Production | 128K-1M | Highest throughput |
| **Metal** | Apple Silicon M1-M4 | Production | 64K-256K | Unified memory |
| **OpenCL** | AMD, Intel, NVIDIA | Beta | 64K-512K | Cross-vendor |
| **ROCm/HIP** | AMD Instinct/RDNA | Planned (#8) | TBD | Source-compatible with CUDA |

---

## CUDA Backend

### Build

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES="86;89"
cmake --build build -j
```

### Configuration (`config.json`)

```json
{
  "device_id": 0,
  "threads_per_batch": 131072,
  "batch_interval": 64,
  "max_matches": 786432,
  "database": {
    "path": "/path/to/database.sdb",
    "index_path": "/path/to/database.sdb.idx"
  },
  "bloom_filter_gpu": { "path": "/path/to/bloom_gpu.blmf" },
  "search": {
    "target_x": "79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798",
    "target_y": "483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8"
  }
}
```

### Architecture Support

| GPU | Architecture | `CMAKE_CUDA_ARCHITECTURES` |
|-----|-------------|---------------------------|
| RTX 3060/3070/3080/3090 | Ampere | 86 |
| RTX 4060/4070/4080/4090 | Ada Lovelace | 89 |
| A100/H100 | Ampere/Hopper | 80;90 |

---

## Metal Backend (Apple Silicon)

### Build

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Metal is auto-detected on macOS with AppleClang.

### Supported Operations

| Kernel | Description |
|--------|-------------|
| `field_mul` | Montgomery field multiplication |
| `field_add` | Field addition with reduction |
| `field_sub` | Field subtraction with reduction |
| `field_inv` | Field inversion (Fermat's little theorem) |
| `point_add` | Jacobian point addition |
| `point_double` | Jacobian point doubling |
| `scalar_mul` | Full scalar multiplication |
| `generator_mul` | Optimized G multiplication |
| `sha256` | SHA-256 hash |

### Benchmark

```bash
./build/metal/bench_metal
```

### Device Compatibility

| Device | GPU Family | Status |
|--------|-----------|--------|
| M1/M1 Pro/Max/Ultra | Apple7 | Supported |
| M2/M2 Pro/Max/Ultra | Apple8 | Supported |
| M3/M3 Pro/Max | Apple9 | Supported |
| M4/M4 Pro/Max | Apple9+ | Supported |
| Intel Mac (AMD) | - | Not supported |

---

## OpenCL Backend

### Build

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSECP256K1_USE_OPENCL=ON
cmake --build build -j
```

### Requirements

- OpenCL 2.0+ runtime
- GPU driver with OpenCL support (NVIDIA, AMD, Intel)

---

## Design Principles (All Backends)

1. **No dynamic allocation on device** — all buffers pre-allocated
2. **No per-iteration host/device synchronization** — batch processing only
3. **Launch parameters from config** — not hardcoded
4. **Fixed-size output buffers** — deterministic memory layout

---

## See Also

- [[Architecture]] — Overall design philosophy
- [[Benchmarks]] — GPU vs CPU performance comparison
- [[Platform-Guide]] — OS-specific build instructions
