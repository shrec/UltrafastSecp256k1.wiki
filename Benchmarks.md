# Benchmarks

Comprehensive benchmark results for UltrafastSecp256k1 v3.9.0 across all supported platforms.

**Last updated:** 2026-02-20

---

## Cross-Platform Summary

| Platform | Field Mul | Generator Mul (k×G) | Scalar Mul (k×P) |
|----------|-----------|---------------------|-------------------|
| **CUDA** (RTX 5060 Ti) | 0.2 ns | 217.7 ns | 225.8 ns |
| **OpenCL** (RTX 5060 Ti) | 0.2 ns | 295.1 ns | — |
| **Metal** (Apple M3 Pro) | 1.9 ns | 3.00 μs | 2.94 μs |
| x86-64 (Clang 21, AVX2) | 23 ns (5×52) | 8 μs | 42 μs |
| x86-64 (Clang 19, Linux) | 33 ns | 5 μs | 110 μs |
| ARM64 (Cortex-A76) | 85 ns | 7.6 μs | 77.6 μs |
| RISC-V 64 (RV64GC) | 173 ns | 37 μs | 621 μs |
| ESP32-S3 (LX7, 240 MHz) | 7,458 ns | 2,483 μs | — |
| ESP32 (LX6, 240 MHz) | 6,993 ns | 6,203 μs | — |
| STM32F103 (CM3, 72 MHz) | 15,331 ns | 37,982 μs | — |

---

## GPU Signature Operations (ECDSA + Schnorr)

> **No other open-source GPU library provides secp256k1 ECDSA + Schnorr sign/verify on GPU.**

**Hardware:** NVIDIA RTX 5060 Ti (36 SMs, 2602 MHz, 15847 MB GDDR7)  
**CUDA:** 12.0, sm_86;sm_89

| Operation | Time/Op | Throughput | Protocol |
|-----------|---------|------------|----------|
| **ECDSA Sign** | **204.8 ns** | **4.88 M/s** | RFC 6979 + low-S |
| **ECDSA Verify** | **410.1 ns** | **2.44 M/s** | Shamir + GLV |
| **ECDSA Sign + Recid** | **311.5 ns** | **3.21 M/s** | Recoverable (EIP-155) |
| **Schnorr Sign** | **273.4 ns** | **3.66 M/s** | BIP-340, tagged hashing |
| **Schnorr Verify** | **354.6 ns** | **2.82 M/s** | BIP-340 + GLV |

---

## CUDA Core ECC Operations (Kernel-Only)

| Operation | Time/Op | Throughput | Batch Size |
|-----------|---------|------------|------------|
| Field Mul | 0.2 ns | 4,142 M/s | 1M |
| Field Add | 0.2 ns | 4,130 M/s | 1M |
| Field Inv | 10.2 ns | 98.35 M/s | 64K |
| Point Add | 1.6 ns | 619 M/s | 256K |
| Point Double | 0.8 ns | 1,282 M/s | 256K |
| Scalar Mul (P×k) | 225.8 ns | 4.43 M/s | 64K |
| Generator Mul (G×k) | 217.7 ns | 4.59 M/s | 128K |
| Affine Add | 0.4 ns | 2,532 M/s | 256K |
| Batch Inv (Montgomery) | 2.9 ns | 340 M/s | 64K |
| Jac→Affine | 14.9 ns | 66.9 M/s | 64K |

---

## OpenCL Benchmarks

**Hardware:** NVIDIA RTX 5060 Ti (36 CUs, 2602 MHz)  
**OpenCL:** 3.0 CUDA, Driver 580.126.09

### Kernel-Only Timing

| Operation | Time/Op | Throughput | Batch Size |
|-----------|---------|------------|------------|
| Field Mul | 0.2 ns | 4,137 M/s | 1M |
| Field Sqr | 0.2 ns | 5,985 M/s | 1M |
| Field Inv | 14.3 ns | 69.97 M/s | 1M |
| Point Double | 0.9 ns | 1,139 M/s | 256K |
| Point Add | 1.6 ns | 630.6 M/s | 256K |
| kG (Generator Mul) | 295.1 ns | 3.39 M/s | 256K |

### End-to-End (Including Buffer Transfers)

| Operation | Time/Op | Throughput |
|-----------|---------|------------|
| Field Mul | 27.7 ns | 36.07 M/s |
| Field Inv | 29.0 ns | 34.43 M/s |
| Point Add | 111.9 ns | 8.94 M/s |
| kG (batch=65K) | 307.7 ns | 3.25 M/s |

---

## CUDA vs OpenCL vs Metal — GPU Comparison

| Operation | CUDA (RTX 5060 Ti) | OpenCL (RTX 5060 Ti) | Metal (M3 Pro) |
|-----------|-------------------|---------------------|----------------|
| Field Mul | 0.2 ns | 0.2 ns | 1.9 ns |
| Field Add | 0.2 ns | 0.2 ns | 1.0 ns |
| Field Inv | 10.2 ns | 14.3 ns | 106.4 ns |
| Point Double | 0.8 ns | 0.9 ns | 5.1 ns |
| Point Add | 1.6 ns | 1.6 ns | 10.1 ns |
| Generator Mul | 217.7 ns | 295.1 ns | 3.00 μs |
| ECDSA Sign | 204.8 ns | — | — |
| ECDSA Verify | 410.1 ns | — | — |
| Schnorr Sign | 273.4 ns | — | — |
| Schnorr Verify | 354.6 ns | — | — |

> **Note:** CUDA/OpenCL on RTX 5060 Ti (36 SMs, 2602 MHz, GDDR7 256 GB/s).  
> Metal on M3 Pro (18 GPU cores, ~150 GB/s unified memory).

---

## Apple Metal Benchmarks

**Hardware:** Apple M3 Pro (18 GPU cores, Unified Memory 18 GB)  
**Metal:** 2.4, MSL macos-metal2.4  
**Limb Model:** 8×32-bit Comba (no 64-bit int in MSL)

| Operation | Time/Op | Throughput |
|-----------|---------|------------|
| Field Mul | 1.9 ns | 527 M/s |
| Field Add | 1.0 ns | 990 M/s |
| Field Sub | 1.1 ns | 892 M/s |
| Field Sqr | 1.1 ns | 872 M/s |
| Field Inv | 106.4 ns | 9.40 M/s |
| Point Add | 10.1 ns | 98.6 M/s |
| Point Double | 5.1 ns | 196 M/s |
| Scalar Mul (P×k) | 2.94 μs | 0.34 M/s |
| Generator Mul (G×k) | 3.00 μs | 0.33 M/s |

---

## CPU Benchmarks

### x86-64 / Linux (Clang 19.1.7, AVX2)

**Hardware:** Intel Core i5 (AVX2, BMI2, ADX)

| Operation | Time | Notes |
|-----------|------|-------|
| Field Mul | 33 ns | mulx/adcx/adox |
| Field Square | 32 ns | |
| Field Inverse | 5 μs | Fermat's theorem |
| Point Add | 521 ns | Jacobian |
| Point Double | 278 ns | |
| Scalar Mul (k×P) | 110 μs | GLV + wNAF |
| Generator Mul (k×G) | 5 μs | Precomputed tables |
| Batch Inverse (n=1000) | 92 ns/elem | Montgomery's trick |

### x86-64 / Windows (Clang 21.1.0, AVX2)

| Operation | Time (4×64) | Time (5×52) | 5×52 Speedup |
|-----------|-------------|-------------|--------------|
| Field Mul | 44 ns | 23 ns | **1.9×** |
| Field Square | 33 ns | 14 ns | **2.4×** |
| Field Add | 9 ns | — | |
| Scalar Mul (k×P) | — | 42 μs | |
| Generator Mul (k×G) | — | 8 μs | |

### CPU Signature Operations (x86-64, Clang 21, AVX2)

| Operation | Time | Notes |
|-----------|------|-------|
| ECDSA Sign (RFC 6979) | 33 μs | Deterministic nonce, low-S |
| ECDSA Verify | 57 μs | |
| Schnorr Sign (BIP-340) | 23 μs | Tagged hashing, x-only |
| Schnorr Verify (BIP-340) | 58 μs | |

---

## ARM64 Benchmarks

**Hardware:** RK3588 (Cortex-A55/A76 @ 2.4 GHz), Android NDK r27

| Operation | Time | Notes |
|-----------|------|-------|
| Field Mul | 85 ns | ARM64 MUL/UMULH |
| Field Square | 66 ns | |
| Field Add | 18 ns | |
| Field Inverse | 2,621 ns | |
| Scalar × G | 7.6 μs | Precomputed tables |
| Scalar × P | 77.6 μs | Non-generator |
| CT Scalar × G | 545 μs | Constant-time |

ARM64 inline assembly provides **~5× speedup** over portable C++.

---

## RISC-V 64 Benchmarks

**Hardware:** Milk-V Mars (RV64GC + V extension)  
**Compiler:** Clang 21.1.8

| Operation | Time | Notes |
|-----------|------|-------|
| Field Mul | 198 ns | Optimized carry chain |
| Field Square | 177 ns | |
| Field Add | 34 ns | Branchless |
| Field Inverse | 18 μs | |
| Point Add | 3 μs | |
| Point Double | 1 μs | |
| Scalar Mul (k×P) | 672 μs | GLV + wNAF |
| Generator Mul (k×G) | 40 μs | Precomputed tables |

---

## Embedded Benchmarks

### ESP32-S3 (Xtensa LX7, 240 MHz)

| Operation | Time |
|-----------|------|
| Field Mul | 7,458 ns |
| Field Square | 7,592 ns |
| Field Add | 636 ns |
| Field Inv | 844 μs |
| Scalar × G | 2,483 μs |

### ESP32-PICO-D4 (Xtensa LX6, 240 MHz)

| Operation | Time |
|-----------|------|
| Field Mul | 6,993 ns |
| Field Square | 6,247 ns |
| Field Add | 985 ns |
| Field Inv | 609 μs |
| Scalar × G | 6,203 μs |
| CT Scalar × G | 44,810 μs |

### STM32F103 (ARM Cortex-M3, 72 MHz)

| Operation | Time |
|-----------|------|
| Field Mul | 15,331 ns |
| Field Square | 12,083 ns |
| Field Add | 4,139 ns |
| Field Inv | 1,645 μs |
| Scalar × G | 37,982 μs |

### Embedded Comparison

| Operation | ESP32-S3 (LX7) | ESP32 (LX6) | STM32F103 (M3) |
|-----------|:--------------:|:-----------:|:-------------:|
| | 240 MHz | 240 MHz | 72 MHz |
| Field Mul | 7,458 ns | 6,993 ns | 15,331 ns |
| Field Square | 7,592 ns | 6,247 ns | 12,083 ns |
| Field Add | 636 ns | 985 ns | 4,139 ns |
| Field Inv | 844 μs | 609 μs | 1,645 μs |
| Scalar × G | **2,483 μs** | 6,203 μs | 37,982 μs |

All 35 library self-tests pass on every embedded target.

---

## Constant-Time (CT) Layer Performance

CT layer provides side-channel resistance (no secret-dependent branches or memory access patterns).

| Operation | Fast | CT | Overhead |
|-----------|------:|------:|--------:|
| Field Mul | 36 ns | 55 ns | 1.50× |
| Field Square | 34 ns | 43 ns | 1.28× |
| Field Inverse | 3.0 μs | 14.2 μs | 4.80× |
| Point Add | 0.65 μs | 1.63 μs | 2.50× |
| Point Double | 0.36 μs | 0.67 μs | 1.88× |
| Scalar Mul (k×P) | 130 μs | 322 μs | 2.49× |
| Generator Mul (k×G) | 7.6 μs | 310 μs | 40.8× |

*Use CT layer for: signing, ECDH, nonce generation. Use FAST layer for: verification, public key ops, batch processing.*

---

## Field Representation: 5×52 vs 4×64

5×52 uses `__int128` with lazy carry reduction — fewer normalizations = faster chains.

| Operation | 4×64 | 5×52 | Speedup |
|-----------|------:|------:|--------:|
| Multiplication | 42 ns | 15 ns | **2.76×** |
| Squaring | 31 ns | 13 ns | **2.44×** |
| Addition | 4.3 ns | 1.6 ns | **2.69×** |
| Add chain (32 ops) | 286 ns | 57 ns | **5.01×** |

---

## Multi-Scalar Multiplication (Verify Path)

| Method | Time | Description |
|--------|------:|------------|
| Separate (prod-like) | 137.4 μs | k₁×G + k₂×Q |
| Shamir interleaved | 155.2 μs | Merged stream |
| Windowed Shamir | 9.2 μs | Optimized multi-scalar |
| JSF (Joint Sparse Form) | 9.5 μs | Joint encoding |

---

## Benchmark Methodology

### CPU
- **Warm-up:** 1 iteration discarded
- **Measurement:** 3 iterations, median
- **Timer:** `std::chrono::high_resolution_clock`
- **Flags:** `-O3 -march=native`

### CUDA
- **Warm-up:** 10 kernel launches discarded
- **Measurement:** 100 launches, average
- **Timer:** CUDA events
- **Sync:** Full device synchronization between measurements

## Running Benchmarks

```bash
# CPU
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/cpu/bench_comprehensive

# CUDA
./build/cuda/secp256k1_cuda_bench

# Metal
./build/metal/bench_metal

# WASM
node wasm/bench_wasm.mjs
```

---

## See Also

- [[Architecture]] — Design choices behind performance
- [[GPU-Backends]] — GPU backend details (CUDA, OpenCL, Metal, ROCm)
- [Live Benchmark Dashboard](https://shrec.github.io/UltrafastSecp256k1/dev/bench/)
- [Full Benchmarks (docs)](https://github.com/shrec/UltrafastSecp256k1/blob/main/docs/BENCHMARKS.md)
