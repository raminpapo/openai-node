# format - Documentation

## File Metadata
- **Path**: `scripts/format`
- **Size**: 342 bytes
- **Lines**: 13
- **Extension**: ``
- **Last Modified**: 2025-11-18T22:38:18.512457

## Original Source

```
#!/usr/bin/env bash

set -e

cd "$(dirname "$0")/.."

echo "==> Running eslint --fix"
./node_modules/.bin/eslint --fix .

echo "==> Running prettier --write"
# format things eslint didn't
./node_modules/.bin/prettier --write --cache --cache-strategy metadata . '!**/dist' '!**/*.ts' '!**/*.mts' '!**/*.cts' '!**/*.js' '!**/*.mjs' '!**/*.cjs'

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
