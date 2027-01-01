# Image signing

> **Container security** · Module 23 — Docker and Containerization

## The idea in plain words
Image signing cryptographically attaches a verifiable signature to an image (by digest), proving who built it and that it hasn't been tampered with between build and deploy.

## Why you care
Tags are mutable and registries can be compromised; signing + verification at admission enforces supply-chain integrity so only images from trusted builders can run in production.

## How it works, step by step
1. Build produces an image identified by its immutable **digest**.
2. Build pipeline signs the digest with a private key / keyless OIDC identity (e.g. **cosign** with Sigstore, Notary v2).
3. Signature + attestation (SBOM, SLSA provenance, scan results) stored alongside the image in the registry.
4. At deploy, an admission controller (Kyverno/OPA, `cosign verify`) checks the signature against a trusted public key/identity.
5. Unsigned or tampered images are rejected; verification can be keyless via OIDC + transparency log (Rekor).

## Picture the flow
```text
CI builds image@sha256 -> cosign sign (OIDC key) -> registry (image + signature + attestation)
   Deploy -> admission verifies signature/identity -> allow or reject
```

## A concrete example
GitHub Actions uses cosign keyless signing with its OIDC identity; Kyverno in prod requires a valid cosign signature matching the CI identity before allowing a pod to start.

## Common mistakes
- Signing mutable tags instead of digests (signature doesn't bind to changed content).
- Storing signing keys insecurely or never rotating/revoking.
- Verifying signature but not checking *who* signed it (any valid signature passes).

## What to watch (metrics)
- % deployed images verified, signature verification failures/denials, attestation coverage (SBOM/provenance), key/identity rotation status.

## 30-second interview answer
"Image signing (cosign/Sigstore or Notary) binds a cryptographic signature to an immutable digest plus attestations like SBOM/provenance; admission verifies the signature and signer identity at deploy so only trusted, untampered images run."
