# git-swap.sh - Documentation

## File Metadata
- **Path**: `scripts/utils/git-swap.sh`
- **Size**: 403 bytes
- **Lines**: 14
- **Extension**: `.sh`
- **Last Modified**: 2025-11-18T22:38:18.514457

## Original Source

```bash
#!/usr/bin/env bash
set -exuo pipefail
# the package is published to NPM from ./dist
# we want the final file structure for git installs to match the npm installs, so we

# delete everything except ./dist and ./node_modules
find . -maxdepth 1 -mindepth 1 ! -name 'dist' ! -name 'node_modules' -exec rm -rf '{}' +

# move everything from ./dist to .
mv dist/* .

# delete the now-empty ./dist
rmdir dist

```

## High-Level Overview

This is a source file with extension .sh.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
