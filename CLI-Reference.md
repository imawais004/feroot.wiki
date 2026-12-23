# CLI Reference

Global options (all commands): `--pki-dir PATH` (default `./pki`), `--openssl-bin PATH`.

| Command | Purpose |
|---|---|
| `init` | Create store and self-signed Root CA |
| `ca create` | Create an intermediate CA |
| `issue` | Issue a leaf certificate |
| `verify` | Verify a chain |
| `inspect` | Show an X.509 v3 cert without enforcing PQC policy |
| `list` | List CAs and certificates (`all`, `ca`, `cert`) |
| `revoke` | Revoke a certificate or intermediate CA |

## init
`--algorithm` (default `slh-dsa-sha2-256s`), `--cn` (default `feroot PQC Root CA`), `--subject` (overrides `--cn`), `--days` (default 7300).

## ca create
`--name` (required), `--algorithm` (default `ml-dsa-65`), `--parent` (default `root`), `--cn`, `--subject`, `--days` (default 3650).

## issue
`--name` (required), `--ca`, `--algorithm` (default `ml-dsa-65`), `--cn` (defaults to name), `--subject`, `--days` (default 365, max 398), `--san` (repeatable: `dns:`, `ip:`, `email:`, `uri:`), `--eku` (repeatable: `server-auth`, `client-auth`, `code-signing`, `email-protection`).

## verify
`cert` (PEM/DER path or store name), `--ca-file` (trust anchor PEM), `--no-revocation` (skip SQLite revocation check).

## inspect
`cert` (path or store name).

## revoke
`name` or `--serial HEX`, `--reason` (default `unspecified`). Revoking a CA invalidates its descendants.

## Exit codes
| Code | Error | Meaning |
|---|---|---|
| 1 | `PkiError` | Generic failure |
| 2 | `PolicyError` | Algorithm, validity, pathlen or X.509 policy violation |
| 3 | `VerificationError` / `Asn1Error` | Signature, chain, trust, date, revocation or malformed cert |
| 4 | `OpenSslError` | OpenSSL missing, too old, or failing |
| 5 | `StoreError` | Missing/corrupt store, duplicate or unknown name |
