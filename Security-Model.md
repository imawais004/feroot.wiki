# Security Model

Summarised from [SECURITY.md](https://github.com/imawais004/feroot/blob/main/SECURITY.md).

- Private keys are stored unencrypted (no passphrase, HSM or KMS).
- `chmod 0600` applies only on POSIX; on Windows restrict ACLs on the PKI directory yourself.
- Revocation lives only in local `pki.db`. No CRL or OCSP is published; external tools will not see revocations.
- All cryptography is delegated to the OpenSSL binary, so its integrity and patch level matter.

Report vulnerabilities via a GitHub issue labelled `security`.
