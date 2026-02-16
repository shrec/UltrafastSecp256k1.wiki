# FAQ

## General

### What is secp256k1?
secp256k1 is the elliptic curve used by Bitcoin, Ethereum, and many other cryptocurrencies. It defines the mathematical group used for ECDSA digital signatures, ECDH key exchange, and Schnorr signatures.

### How does this library compare to libsecp256k1 (Bitcoin Core)?
libsecp256k1 is the reference C implementation focused on correctness and security. UltrafastSecp256k1 is a C++20 implementation focused on **maximum throughput** with multi-platform GPU acceleration. Key differences:

| Aspect | libsecp256k1 | UltrafastSecp256k1 |
|--------|-------------|-------------------|
| Language | C89 | C++20 |
| GPU support | No | CUDA, Metal, OpenCL, ROCm |
| Platforms | ~5 | 15+ |
| Security audit | Yes | No |
| Production use | Yes | Research/experimental |

### Is this safe for production?
**No.** This library has not been independently audited. It is designed for research, benchmarking, and experimental use. For production systems handling real funds, use [libsecp256k1](https://github.com/bitcoin-core/secp256k1).

---

## Performance

### How fast is scalar multiplication?
On modern x86-64 (Zen 4 / Raptor Lake): ~85,000 ops/sec single-threaded. Metal GPU (M2): ~2.1M ops/sec.

### Why is this faster than other libraries?
1. **Branchless hot paths** — no branch mispredictions
2. **Zero allocation** — no malloc/free in critical code
3. **Montgomery multiplication** — efficient modular arithmetic
4. **Comba multiplication on GPU** — optimized for Metal/CUDA SIMD
5. **Precomputed tables** — for generator multiplication

### How do I benchmark?
```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/cpu/bench_comprehensive
```

---

## Building

### Which compilers are supported?
GCC 12+, Clang 15+, MSVC 2022+, AppleClang 15+, Emscripten 3.1+.

### Why C++20?
We use `constexpr`, `concepts`, `[[likely]]/[[unlikely]]`, structured bindings, and `<bit>` header features for cleaner, faster code.

### Can I use this as a header-only library?
Yes. Copy `cpu/include/` to your project and add it to your include path. No linking required for the CPU core.

### How do I enable GPU support?
- **CUDA**: Install CUDA Toolkit 12.0+ and set `CMAKE_CUDA_ARCHITECTURES`
- **Metal**: Automatic on macOS with AppleClang
- **OpenCL**: `-DSECP256K1_USE_OPENCL=ON`

---

## Licensing

### Can I use this commercially?
Yes, under AGPL v3 terms. This means if you modify the library and distribute it (including as a network service), you must release your modifications under AGPL v3. Contact maintainers for alternative commercial licensing.

### Why AGPL instead of MIT/Apache?
AGPL ensures that improvements to the cryptographic core benefit the entire community, while still allowing commercial use.

---

## Contributing

### How can I contribute?
See [CONTRIBUTING.md](https://github.com/shrec/UltrafastSecp256k1/blob/main/CONTRIBUTING.md). Look for issues labeled [`good first issue`](https://github.com/shrec/UltrafastSecp256k1/labels/good%20first%20issue).

### Where do I ask questions?
[GitHub Discussions](https://github.com/shrec/UltrafastSecp256k1/discussions) — use the Q&A category.

---

## See Also

- [[Getting-Started]] — Build and run
- [[Architecture]] — Design philosophy
- [[Security]] — Security considerations
