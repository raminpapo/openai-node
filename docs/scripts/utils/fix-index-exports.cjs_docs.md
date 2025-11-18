# fix-index-exports.cjs - Documentation

## File Metadata
- **Path**: `scripts/utils/fix-index-exports.cjs`
- **Size**: 534 bytes
- **Lines**: 18
- **Extension**: `.cjs`
- **Last Modified**: 2025-11-18T22:38:18.514457

## Original Source

```
const fs = require('fs');
const path = require('path');

const indexJs =
  process.env['DIST_PATH'] ?
    path.resolve(process.env['DIST_PATH'], 'index.js')
  : path.resolve(__dirname, '..', '..', 'dist', 'index.js');

let before = fs.readFileSync(indexJs, 'utf8');
let after = before.replace(
  /^(\s*Object\.defineProperty\s*\(exports,\s*["']__esModule["'].+)$/m,
  `exports = module.exports = function (...args) {
    return new exports.default(...args)
  }
  $1`.replace(/^  /gm, ''),
);
fs.writeFileSync(indexJs, after, 'utf8');

```

## High-Level Overview

This is a source file with extension .cjs.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
