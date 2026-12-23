# Development

```bash
pip install -e .
python -m unittest discover tests
```

- Tests: `tests/test_pki.py` (end-to-end PKI behaviour) and `tests/test_asn1_fuzz.py` (ASN.1 parser fuzzing).
- CI (`.github/workflows/ci.yml`): lint with ruff and mypy, plus tests, on push and PR to `main`.
- Releases: `.github/workflows/release.yml`.
- Keep the runtime dependency-free (stdlib only).

## Contributors
Awais Ahmad ([@imawais004](https://github.com/imawais004)), Antigravity (Google DeepMind).
