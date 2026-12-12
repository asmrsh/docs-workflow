# asmr docs workflow

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1480491526.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872192253&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Generate a source reference for an assembly project and publish it on GitHub Pages. The workflow reads the existing manifest and assembly comments, using the same generator as `asmr docs`.

## Publish a project's docs

Set the repository's **Settings → Pages → Source** to **GitHub Actions**. Add the following to `.github/workflows/docs.yml`.

```yaml
name: Documentation

on:
  push:
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  publish:
    if: github.ref_type == 'branch' && github.ref_name == github.event.repository.default_branch
    uses: asmrsh/docs-workflow/.github/workflows/pages.yml@v1
```

The site updates after a push to the default branch. The generated files are uploaded as a Pages artifact.

## Add docs to an existing Pages site

In the existing Pages build, run the composite action after checkout and before uploading the artifact. Set `output` to a subdirectory of the site you already publish.

```yaml
- uses: asmrsh/docs-workflow@v1
  with:
    output: public/docs
```

Write project overviews with `#!` and item descriptions with `##` in GAS source. The generator also reads package metadata from `asmr.toml`. See the [asmr documentation](https://asmrsh.github.io/asmr/) and [this workflow's generated site](https://asmrsh.github.io/docs-workflow/).
