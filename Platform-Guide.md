# Platform Guide

## Supported Platforms

| Platform | Architecture | Compiler | Status |
|----------|-------------|----------|--------|
| Linux x86-64 | AMD64 | GCC 12+, Clang 15+ | Production |
| Linux ARM64 | AArch64 | GCC 12+, Clang 15+ | Production |
| macOS x86-64 | AMD64 | AppleClang 15+ | Production |
| macOS ARM64 | Apple Silicon | AppleClang 15+ | Production |
| Windows x86-64 | AMD64 | MSVC 2022, Clang 15+ | Production |
| RISC-V | RV64GC | GCC 13+ | Production |
| Android | ARM64 | NDK r27+ | Production |
| iOS | ARM64 | Xcode 15+ | Production |
| WebAssembly | wasm32 | Emscripten 3.1+ | Production |
| ESP32-S3 | Xtensa LX7 | ESP-IDF 5.0+ | Beta |
| ESP32 | Xtensa LX6 | ESP-IDF 5.0+ | Beta |
| STM32 | Cortex-M3 | ARM GCC | Experimental |

---

## Linux

### Ubuntu / Debian

```bash
# Install build tools
sudo apt-get install -y cmake ninja-build g++-12

# Clone and build
git clone https://github.com/shrec/UltrafastSecp256k1.git
cd UltrafastSecp256k1
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
ctest --test-dir build --output-on-failure
```

### Arch Linux

```bash
sudo pacman -S cmake ninja gcc
```

### Fedora

```bash
sudo dnf install cmake ninja-build gcc-c++
```

---

## macOS

```bash
# Xcode CLI tools (includes AppleClang)
xcode-select --install

# Build tools
brew install cmake ninja

# Build (Metal auto-detected on Apple Silicon)
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(sysctl -n hw.ncpu)
```

---

## Windows

### MSVC (Visual Studio 2022)

```powershell
cmake -S . -B build
cmake --build build --config Release -j
ctest --test-dir build -C Release --output-on-failure
```

### Clang/LLVM on Windows

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
cmake --build build -j $env:NUMBER_OF_PROCESSORS
```

---

## Android (NDK)

```bash
cmake -S . -B build-android \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-26 \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-android -j
```

---

## iOS

```bash
cmake -S . -B build-ios \
  -DCMAKE_TOOLCHAIN_FILE=cmake/ios.toolchain.cmake \
  -DPLATFORM=OS64 \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-ios -j
```

---

## WebAssembly

```bash
# Activate Emscripten
source /path/to/emsdk/emsdk_env.sh

# Build
emcmake cmake -S . -B build-wasm -DCMAKE_BUILD_TYPE=Release
cmake --build build-wasm -j

# Benchmark
node wasm/bench_wasm.mjs
```

---

## RISC-V

### Native (on RISC-V hardware)

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

### Cross-compilation

```bash
cmake -S . -B build-riscv \
  -DCMAKE_TOOLCHAIN_FILE=cmake/riscv64-linux-gnu.cmake \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-riscv -j
```

---

## ESP32

```bash
# Using ESP-IDF
idf.py set-target esp32s3
idf.py build
```

---

## See Also

- [[Getting-Started]] — Quick start guide
- [[GPU-Backends]] — GPU-specific instructions
- [[Integration]] — Package manager integration
