# Algorithms and Policy

Only NIST FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) signature algorithms are accepted. Classical and hybrid algorithms are rejected at both issuance and verification.

| Name | Family | NIST level | OID |
|---|---|---|---|
| `ml-dsa-44` | ML-DSA | 2 | 2.16.840.1.101.3.4.3.17 |
| `ml-dsa-65` | ML-DSA | 3 | 2.16.840.1.101.3.4.3.18 |
| `ml-dsa-87` | ML-DSA | 5 | 2.16.840.1.101.3.4.3.19 |
| `slh-dsa-sha2-*`, `slh-dsa-shake-*` | SLH-DSA | 1/3/5 | see `feroot/algorithms.py` |

## Validity limits
- ML-DSA CAs: default 3650 days, max 7300.
- SLH-DSA-SHA2-128s CA: 7300 days.
- Leaf certificates: default 365, max 398 days.

## Hierarchy rules
- Root: `pathlen:1`; intermediate: `pathlen:0`.
- Issuance walks every ancestor up to `root`; a revoked or expired ancestor blocks new certificates.
- Offline root is supported: only the root certificate needs to be on disk.

The authoritative list lives in [`feroot/algorithms.py`](https://github.com/imawais004/feroot/blob/main/feroot/algorithms.py).
