# Image scanning

> **Container security** · Module 23 — Docker and Containerization

## The idea in plain words
Image scanning inspects image layers and packages for known vulnerabilities (CVEs), misconfigurations, and secrets before the image is deployed.

## Why you care
Base images and OS packages accumulate CVEs; catching them in CI and blocking high/critical findings prevents shipping known-exploitable images into production.

## What scanners check
1. **OS packages:** CVEs in distro packages (Alpine apk, Debian dpkg, RHEL rpm).
2. **Language deps:** npm/pip/Maven/Go vulnerabilities (SBOM-based).
3. **Misconfigurations:** root user, exposed ports, privileged settings, `latest` tags.
4. **Secrets:** accidentally baked credentials/keys.
5. **SBOM:** Software Bill of Materials (SPDX/CycloneDX) for supply-chain traceability.

## Where in the pipeline
- Scan after `docker build` in CI → fail/flag on policy (e.g. no Critical/High with fix available).
- Scan registries continuously (new CVEs appear after deploy).
- Admission control (Kyverno/OPA/Gatekeeper) blocks unscanned/non-compliant images at deploy time.

## Picture the flow
```text
Build -> SBOM + CVE scan -> policy gate (block Critical/High) -> push -> registry continuous scan
   -> deploy admission checks scan status
```

## A concrete example
Trivy finds a critical OpenSSL CVE in `node:20` base; CI fails the build, the team upgrades to the patched base tag, and the rebuilt image passes.

## Common mistakes
- Scanning only once at build and ignoring newly disclosed CVEs in running images.
- Alert fatigue from every CVE with no severity/fix-availability policy or suppression process.
- Scanning without generating an SBOM for supply-chain response.

## What to watch (metrics)
- Critical/High CVE count per image, mean time to patch, % images with SBOM, policy-gate pass rate.

## 30-second interview answer
"Image scanning checks OS packages, language deps, secrets, and config against CVE databases (producing an SBOM), gated in CI and at deploy admission plus continuous registry rescanning; I enforce a severity/exploitability policy so it blocks real risk without alert fatigue."
