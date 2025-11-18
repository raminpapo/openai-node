# create-releases.yml - Documentation

## File Metadata
- **Path**: `.github/workflows/create-releases.yml`
- **Size**: 1266 bytes
- **Lines**: 50
- **Extension**: `.yml`
- **Last Modified**: 2025-11-18T22:38:18.432456

## Original Source

```yaml
name: Create releases
on:
  schedule:
    - cron: '0 5 * * *' # every day at 5am UTC
  push:
    branches:
      - master

jobs:
  release:
    name: release
    if: github.ref == 'refs/heads/master' && github.repository == 'openai/openai-node'
    runs-on: ubuntu-latest
    environment: publish
    permissions:
      contents: read
      id-token: write

    steps:
      - uses: actions/checkout@v4

      - uses: stainless-api/trigger-release-please@v1
        id: release
        with:
          repo: ${{ github.event.repository.full_name }}
          stainless-api-key: ${{ secrets.STAINLESS_API_KEY }}

      - name: Set up Node
        if: ${{ steps.release.outputs.releases_created }}
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        if: ${{ steps.release.outputs.releases_created }}
        run: |
          yarn install

      - name: Publish to NPM
        if: ${{ steps.release.outputs.releases_created }}
        run: |
          bash ./bin/publish-npm
        env:
          NPM_TOKEN: ${{ secrets.OPENAI_NPM_TOKEN || secrets.NPM_TOKEN }}

      - name: Publish to JSR
        if: ${{ steps.release.outputs.releases_created }}
        run: |
          bash ./bin/publish-jsr

```

## High-Level Overview

This is a source file with extension .yml.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
