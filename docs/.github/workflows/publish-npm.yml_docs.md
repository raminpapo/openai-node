# publish-npm.yml - Documentation

## File Metadata
- **Path**: `.github/workflows/publish-npm.yml`
- **Size**: 698 bytes
- **Lines**: 30
- **Extension**: `.yml`
- **Last Modified**: 2025-11-18T22:38:18.432456

## Original Source

```yaml
# This workflow publishes the package to NPM.
# You can run this workflow manually by navigating to https://www.github.com/openai/openai-node/actions/workflows/publish-npm.yml
name: Publish NPM
on:
  workflow_dispatch:

jobs:
  publish:
    name: publish
    runs-on: ubuntu-latest
    environment: publish

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: |
          yarn install

      - name: Publish to NPM
        run: |
          bash ./bin/publish-npm
        env:
          NPM_TOKEN: ${{ secrets.OPENAI_NPM_TOKEN || secrets.NPM_TOKEN }}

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
