# publish-jsr - Documentation

## File Metadata
- **Path**: `bin/publish-jsr`
- **Size**: 161 bytes
- **Lines**: 12
- **Extension**: ``
- **Last Modified**: 2025-11-18T22:38:18.438456

## Original Source

```
#!/usr/bin/env bash

set -eux

# Build the project
yarn build

# Navigate to the dist directory
cd dist-deno

npx jsr publish ${JSR_TOKEN:+"--token=$JSR_TOKEN"}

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
