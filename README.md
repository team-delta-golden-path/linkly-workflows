<p align="center">
  <img src="assets/banner.png" alt="Linkly Workflows" width="100%">
</p>

The shared GitHub Actions workflow that builds, checks and signs the container image for each Linkly service. It lives in one place, so every service gets the same security checks without looking after its own pipeline.

## How it works

```mermaid
flowchart LR
    call["Service calls<br/>the workflow"] --> build["Build image and<br/>list its packages"]
    build --> scan{"Trivy scan"}
    scan -- "High or critical found" --> stop["Build stops"]
    scan -- "Clean, pull request" --> done["Run ends"]
    scan -- "Clean, push to main" --> push["Publish<br/>to ECR"]
    push --> sign["Sign image,<br/>attach SBOM"]

    classDef path fill:#FFCE2E,stroke:#0A5C43,stroke-width:2px,color:#10261E
    classDef done fill:#0A5C43,stroke:#FFCE2E,stroke-width:2px,color:#FFFFFF
    classDef stop fill:#B3261E,stroke:#7A1610,stroke-width:2px,color:#FFFFFF
    class call,build,scan,push path
    class done,sign done
    class stop stop
```

1. A service repository calls the workflow at a fixed release, such as `v2.0.3`.
2. The workflow builds the service's image and lists every package inside it. This list is called an SBOM (software bill of materials).
3. Trivy, a security scanner, checks the list. The build stops if it finds a high or critical vulnerability.
4. On a pull request, the run ends there. On a push to `main`, the workflow also publishes the image to Amazon ECR, the AWS image registry. It then signs the image and attaches the SBOM.

## What's inside

| Path | What it does |
| --- | --- |
| `.github/workflows/build.yml` | Builds, scans, publishes and signs a service's image |
| `.github/CODEOWNERS` | Asks the team to review every pull request |
| [`docs/build-workflow.md`](docs/build-workflow.md) | Explains AWS access, retries, signatures and releases |

## How to use it

Services created with the [New service form](https://github.com/team-delta-golden-path/linkly-golden-path/issues/new?template=new-service.yml) already call this workflow. The call lives in the service's own `.github/workflows/build.yml`:

```yaml
name: Build, Scan, Push and Sign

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

- **Build a service.** Keep a `Dockerfile` at the root of the repository and open a pull request.
- **Publish an image.** Merge the pull request into `main`.
- **Change the workflow.** Open a pull request here, then follow the [release steps](docs/build-workflow.md#release-a-new-version).

## Good to know

- **Only `main` is published.** Pull requests are built and scanned, but their images are never pushed or signed.
- **No stored keys.** AWS login and signing both use short-lived credentials from GitHub, so there are no keys to store or replace.
- **Signatures are enforced.** The dev and prod clusters only run service images signed by a release of this workflow.
- **Upgrades are deliberate.** Services call a release tag, so a change here reaches a service only when its version is updated.
- **Brief signing outages are handled.** Signing is tried up to five times if the public signing service has a problem.

## Learn more

- [Build workflow details](docs/build-workflow.md)
- [ADR-0011: image signing](https://github.com/team-delta-golden-path/linkly-golden-path/blob/main/docs/adrs/0011-cosign-keyless-verify-kyverno.md)
- [Service template](https://github.com/team-delta-golden-path/linkly-service-template)