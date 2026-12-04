# Module-signing key procedure

Status: draft procedure for the `linux-emperor` package. Confirm owners, storage, and CI integration before production use.

## Goals

- Sign Emperor kernel modules with a project-controlled key.
- Keep the private key out of git, build artifacts, mirrors, and ISO images.
- Make key rotation and revocation explicit.

## Key roles

- **Build key**: signs out-of-tree and in-tree modules during package builds. Private key stored only in the signing environment.
- **Enrollment/MOK path**: Secure Boot enrollment uses a public certificate or shim/MOK workflow as decided by the installer/ISO team. Do not reuse an unrelated personal Secure Boot key without recording ownership.

## Generation

Generate the key on a hardened, access-controlled machine. Example using kernel scripts (adjust subject and validity to policy):

```sh
# Run from a clean kernel source tree; outputs should be written to a secure, non-repo path.
umask 077
mkdir -p /secure/emperor-kernel-signing
openssl req -new -nodes -utf8 -sha512 -days 3650 -batch -x509 \
  -outform PEM -out /secure/emperor-kernel-signing/emperor-module-signing.pem \
  -keyout /secure/emperor-kernel-signing/emperor-module-signing.key \
  -subj "/CN=Emper0r Linux Kernel Module Signing/"
chmod 0400 /secure/emperor-kernel-signing/emperor-module-signing.key
chmod 0444 /secure/emperor-kernel-signing/emperor-module-signing.pem
```

Alternatively, use `scripts/config`/kernel `certs/` signing flow during package builds with external key paths; do not commit generated certs or keys.

## Storage and access

- Store the private key in an encrypted secret store or HSM-backed signing service. For initial bring-up, an encrypted offline backup plus a restricted CI/build secret is acceptable only with documented owners.
- Never commit `*.key`, `*.pem` private material, or `certs/signing_key.*` outputs.
- Limit access to release/signing maintainers. Record key fingerprint, creation date, expiry, and owner in private maintainer inventory.

## Build integration

- The kernel config enables module signing (`CONFIG_MODULE_SIG=y` in `config/emperor.fragment`); package builds must provide the configured signing key/cert.
- CI drift checks must not require the private signing key. Public verification is fine; signing happens only in trusted release builds.
- Publish only the public certificate/fingerprint needed for verification/enrollment.

## Rotation

- Rotate on compromise, maintainer departure per policy, or before expiry.
- Build kernels/modules with the new key, update enrolled trust material, and keep a revocation record.
- Keep old public certs/fingerprints documented until all supported kernels signed by them are EOL.

## Revocation / incident

- Treat private key exposure as a release/security incident.
- Revoke/stop using the key, rotate release credentials, rebuild affected packages, and document impacted releases.
