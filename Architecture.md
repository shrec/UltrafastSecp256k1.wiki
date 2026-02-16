# Architecture

## Design Philosophy

UltrafastSecp256k1 follows five core principles:

1. **Algorithm > Architecture > Optimization > Hardware**
2. **Memory traffic is more expensive than arithmetic**
3. **Correctness is absolute; performance is earned**
4. **No abstraction is free at scale**
5. **Hot paths must be explicit, boring, and predictable**

## Module Structure

```
UltrafastSecp256k1/
├── cpu/                    # CPU core library (header-only)
│   ├── include/
│   │   ├── UltrafastSecp256k1.hpp   # Single-include umbrella header
│   │   ├── field.hpp                # Field arithmetic (mod p)
│   │   ├── scalar.hpp               # Scalar arithmetic (mod n)
│   │   ├── point.hpp                # Point operations (affine + Jacobian)
│   │   ├── scalar_mul.hpp           # Scalar multiplication
│   │   ├── ecdsa.hpp                # ECDSA sign/verify
│   │   ├── ecdh.hpp                 # ECDH key exchange
│   │   ├── sha256.hpp               # SHA-256 hash
│   │   ├── keccak.hpp               # Keccak-256 hash
│   │   └── ...
│   ├── tests/
│   └── CMakeLists.txt
├── cuda/                   # CUDA GPU backend
├── metal/                  # Metal GPU backend (Apple Silicon)
├── opencl/                 # OpenCL GPU backend
├── wasm/                   # WebAssembly (Emscripten)
├── android/                # Android NDK
├── ios/                    # iOS XCFramework
└── cmake/                  # Toolchain files
```

## Hot Path Contract

All performance-critical code paths follow strict rules:

### MUST
- **Zero heap allocation** — all buffers are stack-allocated or caller-provided
- **Explicit buffers** — `out*`, `in*`, `scratch*` parameters
- **Fixed-size POD types** — `FieldElement` (4x uint64_t), `Scalar` (4x uint64_t)
- **In-place mutation** — avoid copies
- **Deterministic memory layout** — `alignas(32)` or `alignas(64)`
- **Branchless operations** — constant-time where security matters

### NEVER
- No `std::vector`, `std::string`, or any heap-allocating container
- No exceptions, RTTI, or virtual calls
- No `%` or `/` operators (use Montgomery/Barrett reduction)
- No hidden temporaries
- No `iostream` or formatting

## Field Element Representation

The secp256k1 prime field $\mathbb{F}_p$ where $p = 2^{256} - 2^{32} - 977$:

```cpp
struct FieldElement {
    uint64_t d[4];  // 256-bit value in 4 x 64-bit limbs (little-endian)
};
```

### Loading Data
- **`from_limbs(uint64_t[4])`** — Primary function for binary I/O (little-endian native)
- **`from_bytes(uint8_t[32])`** — For hex strings and test vectors (big-endian)

## Point Representation

Two coordinate systems:

| Type | Fields | Use Case |
|------|--------|----------|
| **Affine** | (x, y) | Storage, serialization |
| **Jacobian** | (X, Y, Z) | Computation (avoids modular inverse) |

Conversion: $(x, y) = (X/Z^2, Y/Z^3)$

## Memory Model

```
┌─────────────────────────────────┐
│  Single Allocation (arena)      │
│  ┌───────┬───────┬───────┐      │
│  │ Input │Output │Scratch│      │
│  └───────┴───────┴───────┘      │
│  Pointer reset (no memset)      │
│  Thread-local scratch on CPU    │
│  Caller owns all buffers        │
└─────────────────────────────────┘
```

## GPU Architecture

All GPU backends share the same pattern:

1. **Host prepares batch** — scalar array + point array
2. **Single kernel launch** — derived from config (`threads_per_batch`, `batch_interval`)
3. **Device computes** — no dynamic allocation, no host/device sync in hot loop
4. **Results copied back** — fixed-size output buffer

## See Also

- [[API-Reference]] — Function-level documentation
- [[GPU-Backends]] — Backend-specific details
- [[Benchmarks]] — Performance impact of design choices
