# aks-devsecops-pds

Central home for reusable DevSecOps checks for the PDS Azure AKS project.

## Infrastructure configuration scan

The `security-config-scan.yml` reusable workflow scans the calling repository's Terraform and Kubernetes configuration for misconfigurations and scans repository files for secrets with Trivy. Callers may also provide an `image_ref` input to scan a container image for OS and library vulnerabilities. Findings are reported without failing the caller's pipeline so they can be reviewed before enforcement is enabled.

Call it from a workflow in either project repository:

```yaml
name: Security scan

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  infrastructure-scan:
    uses: maha-ghariani/aks-devsecops-pds/.github/workflows/security-config-scan.yml@1a08ec8035208b6aff1644dc84ccad5660d32991
    with:
      image_ref: owner/image@sha256:digest
```

The workflow checks out and scans the repository that calls it. `image_ref` is optional and should point to the exact image digest used by the workload. The reference is pinned to a commit SHA; update it in the callers when promoting a reviewed change to this reusable workflow.
