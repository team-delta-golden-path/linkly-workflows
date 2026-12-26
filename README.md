# linkly-workflows

Shared, versioned GitHub Actions workflows used by every Linkly service repo. Services call them by release tag, never by branch (ADR-0011).

## build.yml

Builds the service's image, generates an SPDX SBOM and scans it with Trivy, failing on HIGH or CRITICAL findings.

- On pull requests it stops there. Nothing is pushed or signed.
- On a push to main it also pushes the image to ECR, signs the digest with cosign keyless and attaches the SBOM as a signed attestation.

### Calling it

```yaml
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  build:
    uses: team-delta-golden-path/linkly-workflows/.github/workflows/build.yml@v2.0.3
```

### Before a service's first push to main

- The caller must grant `id-token: write`, or the OIDC login to AWS and the cosign signing both fail.
- A service requested through the issue form needs no manual ECR setup. The repositories apply in linkly-platform creates its `linkly-ecr-push-<service>` role, and the ECR repository is created on the first push.
- Only `linkly-service-template` and `linkly-shortener` use the shared `github-actions-ecr-push` role and are listed in bootstrap (the `ecr` and `ecr_push_role` modules).
- The repo needs a `Dockerfile` at its root.

### Outputs

| Output | Value |
| --- | --- |
| `digest` | The pushed image digest, `sha256:...` only, for `imageDigest` in the gitops files (ADR-0005). Empty on pull request runs. |

### Retries when Sigstore fails

Keyless signing depends on Sigstore's public Rekor transparency log, which sometimes returns errors. The sign and attest steps each try up to 5 times, waiting 5, 10, 20 and then 40 seconds between attempts. A healthy run takes no extra time, and a failing step waits at most 75 seconds before failing with a message pointing to status.sigstore.dev.

If a main run still fails after the push, re-running it does not help: ECR tags are immutable, and a re-run rebuilds the image under the same tag, which ECR rejects. Check status.sigstore.dev, then merge a new commit to main once Rekor is healthy.

### Signing identity

Images are signed inside this reusable workflow, so the signing identity is this workflow, not the calling repo. Anything that verifies the signature, such as the Kyverno policy, must match:

- Issuer: `https://token.actions.githubusercontent.com`
- Subject: `https://github.com/team-delta-golden-path/linkly-workflows/.github/workflows/build.yml@refs/tags/vX.Y.Z`

Use an anchored regular expression for the subject, for example `^https://github\.com/team-delta-golden-path/linkly-workflows/\.github/workflows/build\.yml@refs/tags/v2\.[0-9]+\.[0-9]+$`.