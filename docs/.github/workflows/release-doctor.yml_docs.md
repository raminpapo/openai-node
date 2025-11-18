# release-doctor.yml - Documentation

## File Metadata
- **Path**: `.github/workflows/release-doctor.yml`
- **Size**: 688 bytes
- **Lines**: 24
- **Extension**: `.yml`
- **Last Modified**: 2025-11-18T22:38:18.432456

## Original Source

```yaml
name: Release Doctor
on:
  push:
    branches:
      - master
  workflow_dispatch:

jobs:
  release_doctor:
    name: release doctor
    runs-on: ubuntu-latest
    environment: publish
    if: github.repository == 'openai/openai-node' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch' || startsWith(github.head_ref, 'release-please') || github.head_ref == 'next')

    steps:
      - uses: actions/checkout@v4

      - name: Check release environment
        run: |
          bash ./bin/check-release-environment
        env:
          STAINLESS_API_KEY: ${{ secrets.STAINLESS_API_KEY }}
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
