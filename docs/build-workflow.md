# Build workflow details

How `build.yml` gets access to AWS, what it returns, what to do if signing fails, and how to release a new version.

## What a service needs

- **A `Dockerfile`** at the root of the repository.
- **The `id-token: write` permission** in the calling workflow. GitHub uses it to prove who is running the build, for both the AWS login and the signing.
- **An AWS role that can publish.** A service requested through the form gets its own role, `linkly-ecr-push-<service>`, from the repositories apply in `linkly-platform`.
- **An ECR repository** with the same name as the GitHub repository. AWS creates it on the first push.

`linkly-service-template` and `linkly-shortener` use the shared `github-actions-ecr-push` role instead. Their role and ECR repositories are set up in the `linkly-platform` bootstrap, in the `ecr_push_role` and `ecr` modules.

## Output

| Output | Value |
| --- | --- |
| `digest` | The published image's digest, as `sha256:...`. Empty on pull requests. |

A digest identifies one exact image. `linkly-platform` looks up the digest in ECR, checks the signature and writes it to `image.digest` in `linkly-gitops`.

## If signing fails

Signing uses Sigstore, a free public service that records each signature in a public log called Rekor. The sign and attest steps each try up to five times, waiting 5, 10, 20 and then 40 seconds between attempts. A healthy run takes no extra time.

If a run on `main` still fails after the image was pushed:

1. Check [status.sigstore.dev](https://status.sigstore.dev) and wait until Rekor is healthy.
2. Merge a new commit to `main`.

Use a new commit instead of re-running the failed job. Each image is tagged with its commit ID and ECR tags cannot be overwritten, so ECR rejects a second build of the same commit.

## Signing identity

Images are signed inside this workflow, so the signature names this workflow and its release, not the service that called it. Anything that checks a signature must match:

- **Issuer:** `https://token.actions.githubusercontent.com`
- **Subject:** `https://github.com/team-delta-golden-path/linkly-workflows/.github/workflows/build.yml@refs/tags/vX.Y.Z`

Two places check it, both in `linkly-platform`:

| Where | What it accepts |
| --- | --- |
| Kyverno policy, `verify-images.yaml` in each environment | Any release tag of this workflow |
| Deployment pipeline, `scripts/verify-image.sh` | The one release named in the script |

To match any release, use an expression fixed at both ends, as the Kyverno policy does:

```text
^https://github\.com/team-delta-golden-path/linkly-workflows/\.github/workflows/build\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$
```

## Release a new version

1. Merge the change into `main` through a pull request.
2. Create the next version tag on `main`, such as `v2.0.4`. Use a new major version if services must change how they call the workflow.
3. Update the version in [`linkly-service-template`](https://github.com/team-delta-golden-path/linkly-service-template/blob/main/.github/workflows/build.yml), so new services start on it.
4. Update the release in [`scripts/verify-image.sh`](https://github.com/team-delta-golden-path/linkly-platform/blob/main/scripts/verify-image.sh) and in each existing service's `.github/workflows/build.yml` together. The pipeline deploys images signed by the release named in that script.