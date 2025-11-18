# lint - Documentation

## File Metadata
- **Path**: `scripts/lint`
- **Size**: 508 bytes
- **Lines**: 24
- **Extension**: ``
- **Last Modified**: 2025-11-18T22:38:18.512457

## Original Source

```
#!/usr/bin/env bash

set -e

cd "$(dirname "$0")/.."

echo "==> Running eslint"
./node_modules/.bin/eslint .

echo "==> Building"
./scripts/build

echo "==> Checking types"
./node_modules/typescript/bin/tsc

echo "==> Running Are The Types Wrong?"
./node_modules/.bin/attw --pack dist -f json >.attw.json || true
node scripts/utils/attw-report.cjs

echo "==> Running publint"
./node_modules/.bin/publint dist
echo "==> Running jsr publish --dry-run"
(cd dist-deno && npx jsr publish --dry-run --allow-dirty)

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
