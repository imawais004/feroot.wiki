# Architecture

| Module | Role |
|---|---|
| `cli.py` | argparse front end, exit-code mapping |
| `pki.py` | Init, CA creation, issuance, verification, revocation logic |
| `asn1.py` | Pure-Python DER/PEM X.509 parser used for policy checks |
| `openssl.py` | OpenSSL discovery, version check, `genpkey`/signing/verify wrappers |
| `store.py` | SQLite store and file layout, key permissions |
| `algorithms.py` | PQC algorithm registry and allowlist |
| `errors.py` | Exception hierarchy |

## Verification pipeline
1. Parse certificate with the pure-Python ASN.1 reader and apply the PQC policy gate.
2. Check revocation in SQLite (unless `--no-revocation`).
3. Cryptographic chain verification via OpenSSL 3.5+.

## Database (`pki.db`)
- `cas`: name, role (`root`/`intermediate`), parent, algorithm, OID, NIST level, subject, serial, validity, pathlen, cert and key paths.
- `certificates`: name, issuer CA, algorithm, OID, level, subject, serial, validity, SAN/EKU JSON, cert and key paths.
- Revocation status is also recorded here.
