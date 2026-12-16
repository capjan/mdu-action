# mdu

GitHub Pages action to render Markdown documentation with [MDU](https://github.com/capjan/mdu) and publish it.

## Quick start

1. In the repository settings, open **Pages** and set **Build and deployment → Source** to **GitHub Actions**.
2. Add `.github/workflows/publish.yml`:

```yaml
name: Publish docs

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - 'docs/**'
      - '.github/workflows/publish.yml'

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
    steps:
      - uses: capjan/mdu-action@v1
```

Push the workflow to `main` to publish the first build. Changes to `docs/` or the workflow trigger another build. You can also select **Actions → Publish docs → Run workflow**. The action checks out the repository, renders `docs` to `site` with the latest MDU Docker image by default, and deploys the result. If your folder is named `Docs`, change the path filter to `Docs/**` and set the action input:

```yaml
        with:
          docs-path: Docs
```

The job must run on a Linux runner with Docker installed. GitHub-hosted `ubuntu-latest` runners meet this requirement.

To keep the renderer version fixed across builds, choose a published Docker tag and add it to the action step. For example:

```yaml
      - uses: capjan/mdu-action@v1
        with:
          mdu-version: '5.1.0'
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `docs-path` | `docs` | Folder containing Markdown documentation. |
| `output-path` | `site` | Folder for the generated site. |
| `edit-page-root` | empty | Optional URL to the repository folder where the Markdown files can be edited. |
| `mdu-version` | `latest` | MDU Docker image tag to use, for example `5.1.0`. |

The action returns the deployed site URL as the `page_url` output.
