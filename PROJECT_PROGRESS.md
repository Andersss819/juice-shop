# DevSecOps Project Progress

Last updated: 2026-12-03

## Repository

- Fork: `Andersss819/juice-shop`
- Baseline branch: `devsecops/baseline`
- Active working branch: `agents/corrige-l-errreur`
- Final validated pipeline commit: `301ef87bf`
- GitHub Actions run: https://github.com/Andersss819/juice-shop/actions/runs/45689792129
- The `devsecops/baseline` branch is pushed to origin.

## Completed

### Environment

- Ubuntu WSL distribution installed.
- Git, curl, wget, unzip, Python 3, pip and venv installed.
- Docker Desktop 4.101.0 with Docker Engine 29.10.1 available.
- Docker access from WSL and Windows verified.
- Kind, kubectl and Helm installed locally.
- GitHub CLI authenticated for `Andersss819`.

### Week 1

- OWASP Juice Shop forked and cloned.
- Baseline branch created.
- Gitleaks added to GitHub Actions.
- Semgrep SARIF scan added.
- Application tests integrated.
- Git history scanned for secrets.
- Baseline pipeline errors fixed and validated.

### Week 2

- Docker image built successfully.
- Distroless base image pinned by digest.
- Hadolint Dockerfile linting added.
- Trivy configuration and image scanning added.
- Trivy configuration scope restricted to relevant Dockerfiles.
- Syft CycloneDX SBOM added.
- Container reports and SBOM uploaded as GitHub Actions artifacts.

### Week 3

- Image publishing to GHCR configured for lowercase owner path:
  `ghcr.io/andersss819/juice-shop`.
- Docker Buildx publishes by immutable digest.
- Cosign keyless signing added.
- CycloneDX SBOM attestation added.
- Cosign verification step added.
- Three Kyverno policies added:
  - signed Juice Shop images;
  - reject `:latest`;
  - require `runAsNonRoot`.
- GitHub Actions run #8 completed successfully.
- Tests, source security, container security, GHCR publishing and Cosign signing all passed.

## Final GitHub Actions Result

GitHub Actions run #8:

- Application tests: success
- Secrets and source code: success
- Dockerfile and container: success
- Publish and sign image: success
- Gitleaks, Semgrep, Trivy and container reports: available as artifacts

## Kubernetes Status

- Kind cluster name: `devsecops`
- Kind v1.37.0 control-plane created and ready.
- Kyverno 3.10.0 / v1.20.0 installed with Helm.
- All three policies were migrated from the removed legacy API to
  `policies.kyverno.io/v1` and are ready:
  - `prohibit-latest-image-tag` (`ValidatingPolicy`);
  - `require-run-as-non-root` (`ValidatingPolicy`);
  - `require-signed-juice-shop-images` (`ImageValidatingPolicy`).
- Admission tests passed: the signed Juice Shop image was accepted, while
  `:latest`, missing `runAsNonRoot`, and an unsigned BusyBox image were denied.
- Test output is saved in `reports/kyverno-admission-demo.txt`.
- French presentation materials are available in
  `reports/Rapport_DevSecOps_Juice_Shop.docx` and
  `reports/Presentation_DevSecOps_Juice_Shop.pptx`.

## Remaining Work

1. Pass to week 4: run an OWASP ZAP baseline, make at least five corrections,
   and save before/after reports.
