# Getting Started

## Prerequisites
- Python >= 3.11 (no PyPI dependencies)
- OpenSSL >= 3.5.0. Lookup order: `--openssl-bin`, `OPENSSL_BIN`, `OPENSSL_DIR`, default Windows install dir (`%LOCALAPPDATA%\OpenSSL-3.5*\x64\bin`), then `PATH`.

## Run
```bash
python -m feroot --help
# or
pip install -e .
feroot --help
```

## Walkthrough
```bash
python -m feroot init                                   # Root CA, slh-dsa-sha2-256s, pathlen:1
python -m feroot ca create --name intermediate          # ml-dsa-65, pathlen:0
python -m feroot issue --name api.internal --san dns:api.internal --eku server-auth
python -m feroot verify api.internal
python -m feroot revoke api.internal --reason keyCompromise
python -m feroot verify api.internal                    # now fails
```

State is kept in `./pki` (override with `--pki-dir`): certificates, keys and the SQLite database `pki.db`.
