# Pipeline-dart

pipeline for Affinidi dart projects

## How to use

1. add file to `.github/workflows/check.yaml` to add mr pipeline checks

```yaml
name: checks

on: 
  pull_request:
     
jobs:
  dart-pipeline:
    uses: affinidi/pipeline-dart/.github/workflows/check.yaml@main
    secrets: inherit
```

2. add file to `.github/workflows/release.yaml` to add semantic releases

```yaml
name: "release"

on:
  push:
    branches:
      - main

jobs:
  dart-pipeline:
    uses: affinidi/pipeline-dart/.github/workflows/release.yaml@main
    secrets: inherit
```

3. add file to `.github/workflow/publish.yaml` to add publishing to pub.dev

```yaml
name: "publish"

on:
  push:
    tags:
      - '**v[0-9]+.[0-9]+.[0-9]+*'
  workflow_dispatch:

jobs:
  dart-pipeline:
    uses: affinidi/pipeline-dart/.github/workflows/publish.yaml@main
    secrets: inherit
```

## Secrets and permissions

Each workflow declares the secrets it reads, so a caller can pass exactly those instead of `secrets: inherit` (which still works). The caller's job must grant at least the permissions listed.

| Workflow | Secrets | Caller grants |
|---|---|---|
| `check.yaml` | `SNYK_SCANNER_TOKEN`, `SNYK_SCANNER_REGION`, `SNYK_GLOBAL_POLICY` (required) | `contents: read`; `pull-requests: write` for the coverage and pana comments |
| `release.yaml` | the three Snyk secrets (required), `RELEASE_BOT_APP_ID`, `RELEASE_BOT_PKEY` | `contents: read` |
| `publish.yaml` | none | `contents: read`, `id-token: write` |
| `integration-tests.yaml` | `TESTING_ENV_FILE_CONTENT` (optional) | `contents: read` |

For example:

```yaml
jobs:
  dart-pipeline:
    uses: affinidi/pipeline-dart/.github/workflows/check.yaml@main
    permissions:
      contents: read
      pull-requests: write
    secrets:
      SNYK_SCANNER_TOKEN: ${{ secrets.SNYK_SCANNER_TOKEN }}
      SNYK_SCANNER_REGION: ${{ secrets.SNYK_SCANNER_REGION }}
      SNYK_GLOBAL_POLICY: ${{ secrets.SNYK_GLOBAL_POLICY }}
```

## `env_vars` in `check.yaml`

One `NAME=value` per line. `NAME` is letters, digits and `_`, and may not be a variable that changes how later steps run (`PATH`, `BASH_ENV`, `ENV`, `LD_*`, `NODE_OPTIONS`, `GITHUB_*`, `RUNNER_*`, `ACTIONS_*`). Values are taken literally: `$VAR` and `$(...)` are not expanded. Blank lines and lines starting with `#` are skipped; any other line fails the job.
