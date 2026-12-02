# asmr docs workflow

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
