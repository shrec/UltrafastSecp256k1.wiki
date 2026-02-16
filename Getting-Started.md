# Getting Started

## Prerequisites

| Tool | Minimum Version | Notes |
|------|----------------|-------|
| CMake | 3.18+ | 3.24+ recommended for presets |
| C++ Compiler | C++20 support | GCC 12+, Clang 15+, MSVC 2022+ |
| Ninja | 1.10+ | Optional but recommended |
| CUDA Toolkit | 12.0+ | Only for GPU backend |
| Emscripten | 3.1+ | Only for WebAssembly |

## Build from Source

### Linux / macOS

```bash
git clone https://github.com/shrec/UltrafastSecp256k1.git
cd UltrafastSecp256k1

# Configure (Release)
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build -j$(nproc)

# Run tests
ctest --test-dir build --output-on-failure
```

### Windows (MSVC)

```powershell
git clone https://github.com/shrec/UltrafastSecp256k1.git
cd UltrafastSecp256k1

cmake -S . -B build
cmake --build build --config Release -j
ctest --test-dir build -C Release --output-on-failure
```

### Windows (Clang/LLVM)

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
cmake --build build -j
```

## CMake Options

| Option | Default | Description |
|--------|---------|-------------|
| `BUILD_TESTING` | ON | Build test suite |
| `SECP256K1_USE_ASM` | ON | Enable x86-64 assembly optimizations |
| `SECP256K1_USE_ROCKSDB` | OFF | Enable RocksDB-dependent tools |
| `CMAKE_CUDA_ARCHITECTURES` | 86;89 | Target GPU architectures |

## Your First Program

```cpp
#include <UltrafastSecp256k1.hpp>
#include <cstdio>

int main() {
    using namespace ultrafast::secp256k1;

    // Generate a keypair
    Scalar private_key = Scalar::random();
    Point public_key = generator_mul(private_key);

    // Sign a message
    uint8_t msg_hash[32] = { /* your hash */ };
    auto [r, s] = ecdsa_sign(private_key, msg_hash);

    // Verify
    bool valid = ecdsa_verify(public_key, msg_hash, r, s);
    printf("Signature valid: %s\n", valid ? "yes" : "no");

    return 0;
}
```

### CMake Integration

```cmake
add_subdirectory(UltrafastSecp256k1)
target_link_libraries(your_target PRIVATE UltrafastSecp256k1::cpu)
```

## Next Steps

- [[Architecture]] — Understand the library's design
- [[API-Reference]] — Complete function list
- [[Benchmarks]] — Performance measurements
- [[GPU-Backends]] — Enable GPU acceleration
