# API Reference

## Umbrella Header

```cpp
#include <UltrafastSecp256k1.hpp>
```

All types and functions are in the `ultrafast::secp256k1` namespace.

---

## Core Types

### FieldElement
256-bit prime field element modulo $p = 2^{256} - 2^{32} - 977$.

```cpp
struct FieldElement {
    uint64_t d[4];

    static FieldElement from_limbs(const uint64_t limbs[4]);  // little-endian (primary)
    static FieldElement from_bytes(const uint8_t bytes[32]);  // big-endian (hex/test vectors)
    void to_bytes(uint8_t out[32]) const;

    static const FieldElement ZERO;
    static const FieldElement ONE;
};
```

### Scalar
256-bit scalar modulo curve order $n$.

```cpp
struct Scalar {
    uint64_t d[4];

    static Scalar from_bytes(const uint8_t bytes[32]);
    static Scalar random();
    void to_bytes(uint8_t out[32]) const;

    Scalar operator+(const Scalar& rhs) const;
    Scalar operator*(const Scalar& rhs) const;
    Scalar inverse() const;
};
```

### Point (Affine)
```cpp
struct Point {
    FieldElement x, y;

    bool is_infinity() const;
    bool is_on_curve() const;
    static const Point GENERATOR;  // secp256k1 generator G
    static const Point INFINITY;
};
```

### JacobianPoint
```cpp
struct JacobianPoint {
    FieldElement X, Y, Z;

    Point to_affine() const;
    static JacobianPoint from_affine(const Point& p);
};
```

---

## Field Arithmetic

All operations are modular (mod p), branchless, and constant-time.

| Function | Description | Complexity |
|----------|-------------|------------|
| `field_add(a, b)` | $a + b \mod p$ | O(1) |
| `field_sub(a, b)` | $a - b \mod p$ | O(1) |
| `field_mul(a, b)` | $a \times b \mod p$ | O(1) |
| `field_sqr(a)` | $a^2 \mod p$ | O(1) |
| `field_inv(a)` | $a^{-1} \mod p$ | O(log p) |
| `field_neg(a)` | $-a \mod p$ | O(1) |
| `field_sqrt(a)` | $\sqrt{a} \mod p$ | O(log p) |

---

## Point Operations

| Function | Description |
|----------|-------------|
| `point_add(P, Q)` | Affine point addition |
| `point_double(P)` | Affine point doubling |
| `jacobian_add(P, Q)` | Jacobian point addition |
| `jacobian_double(P)` | Jacobian point doubling |
| `jacobian_add_mixed(J, A)` | Jacobian + Affine (faster) |

---

## Scalar Multiplication

| Function | Description |
|----------|-------------|
| `generator_mul(k)` | $k \cdot G$ (optimized with precomputed table) |
| `point_mul(k, P)` | $k \cdot P$ (generic scalar multiplication) |
| `multi_scalar_mul(scalars, points, n)` | $\sum k_i \cdot P_i$ (Pippenger) |

---

## ECDSA

| Function | Description |
|----------|-------------|
| `ecdsa_sign(privkey, msg_hash)` | Sign a 32-byte message hash |
| `ecdsa_verify(pubkey, msg_hash, r, s)` | Verify an ECDSA signature |
| `ecdsa_recover(msg_hash, r, s, v)` | Recover public key from signature |

---

## ECDH

| Function | Description |
|----------|-------------|
| `ecdh(privkey, pubkey)` | Compute shared secret |

---

## Hash Functions

| Function | Description |
|----------|-------------|
| `sha256(data, len)` | SHA-256 hash |
| `keccak256(data, len)` | Keccak-256 hash (Ethereum) |
| `hash_to_scalar(data, len)` | Hash to scalar mod n |

---

## Serialization

| Function | Description |
|----------|-------------|
| `serialize_pubkey_compressed(point)` | 33-byte compressed public key |
| `serialize_pubkey_uncompressed(point)` | 65-byte uncompressed public key |
| `parse_pubkey(bytes, len)` | Parse 33 or 65 byte public key |

---

## See Also

- [[Getting-Started]] — Build and first program
- [[Architecture]] — Design philosophy
- [[GPU-Backends]] — GPU-specific APIs
