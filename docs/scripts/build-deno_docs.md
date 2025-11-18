# build-deno - Documentation

## File Metadata
- **Path**: `scripts/build-deno`
- **Size**: 305 bytes
- **Lines**: 15
- **Extension**: ``
- **Last Modified**: 2025-11-18T22:38:18.512457

## Original Source

```
#!/usr/bin/env bash

set -exuo pipefail

cd "$(dirname "$0")/.."

rm -rf dist-deno; mkdir dist-deno
cp -rp src/* jsr.json dist-deno

for file in README.md LICENSE CHANGELOG.md; do
  if [ -e "${file}" ]; then cp "${file}" dist-deno; fi
done

node scripts/utils/convert-jsr-readme.cjs ./dist-deno/README.md

```

## High-Level Overview

This is a source file with extension .

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
