# Security

## Threat Model

UltrafastSecp256k1 is designed for **high-performance cryptographic computation**. The security model considers:

### In Scope

| Threat | Mitigation |
|--------|-----------|
| **Timing side channels** | Branchless field/scalar operations; constant-time comparisons |
| **Memory disclosure** | Stack-allocated buffers; no heap fragmentation |
| **Invalid curve attacks** | Point validation on deserialization |
| **Weak randomness** | Caller provides entropy; library does not implement RNG |
| **Overflow/underflow** | Modular arithmetic with explicit reduction |

### Out of Scope

| Threat | Reason |
|--------|--------|
| Power analysis (SPA/DPA) | Requires physical access; mitigated at hardware level |
| Electromagnetic emanation | Hardware-level concern |
| Fault injection | Hardware-level concern |
| Compiler optimization attacks | Use recommended compiler flags |

## Constant-Time Guarantees

The following operations are designed to be constant-time:

- `field_add`, `field_sub`, `field_mul`, `field_sqr`
- `scalar_add`, `scalar_mul`, `scalar_inv`
- `ecdsa_sign` (including nonce generation path)
- All comparison operations use `ct_equal` / `ct_select`

**Warning**: Constant-time behavior depends on compiler and hardware. No formal verification has been performed.

## Audit Status

| Aspect | Status |
|--------|--------|
| Independent security audit | **Not performed** |
| Formal verification | **Not performed** |
| Fuzzing | CI-integrated (basic) |
| Test vectors | Wycheproof + custom |
| Code review | Maintainer review only |

## Vulnerability Disclosure

Report security vulnerabilities privately:

1. **Preferred**: [GitHub Security Advisories](https://github.com/shrec/UltrafastSecp256k1/security/advisories/new)
2. **Email**: See [SECURITY.md](https://github.com/shrec/UltrafastSecp256k1/blob/main/SECURITY.md)

**Do NOT** open public issues for security vulnerabilities.

## Best Practices for Users

1. **Do not use in production** without independent audit
2. **Always validate** public keys before use (`is_on_curve()`)
3. **Use cryptographically secure RNG** for key generation
4. **Pin to a specific version** (e.g., v3.3.0) — do not track `main`
5. **Verify signatures** before trusting any data

## See Also

- [SECURITY.md](https://github.com/shrec/UltrafastSecp256k1/blob/main/SECURITY.md)
- [THREAT_MODEL.md](https://github.com/shrec/UltrafastSecp256k1/blob/main/THREAT_MODEL.md)
- [[Architecture]] — Design philosophy
