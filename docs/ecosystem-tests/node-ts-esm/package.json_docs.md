# package.json - Documentation

## File Metadata
- **Path**: `ecosystem-tests/node-ts-esm/package.json`
- **Size**: 573 bytes
- **Lines**: 24
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.485456

## Original Source

```json
{
  "name": "node-ts-esm",
  "version": "0.0.1",
  "main": "index.js",
  "type": "module",
  "private": true,
  "scripts": {
    "tsc": "tsc && tsc -p tsconfig.noderesolution.json",
    "test": "node --import=./iitm.js --experimental-vm-modules node_modules/jest/bin/jest.js"
  },
  "dependencies": {
    "formdata-node": "^5.0.1",
    "import-in-the-middle": "^1.11.2"
  },
  "devDependencies": {
    "@types/node": "^20.3.1",
    "fastest-levenshtein": "^1.0.16",
    "jest": "^29.5.0",
    "ts-jest": "^29.1.0",
    "ts-node": "^10.9.1",
    "typescript": "4.7.4"
  }
}

```

## High-Level Overview

This is a JSON configuration file.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
