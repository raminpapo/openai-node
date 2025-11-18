# package.json - Documentation

## File Metadata
- **Path**: `ecosystem-tests/browser-direct-import/package.json`
- **Size**: 488 bytes
- **Lines**: 20
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.440456

## Original Source

```json
{
  "name": "browser-direct-import",
  "version": "0.0.1",
  "private": true,
  "scripts": {
    "tsc": "tsc --noEmit",
    "test": "ts-node src/test.ts",
    "test:ci": "start-server-and-test serve http://localhost:8081 test",
    "serve": "sirv -q public --port 8081"
  },
  "devDependencies": {
    "fastest-levenshtein": "^1.0.16",
    "puppeteer": "^23.4.0",
    "sirv-cli": "^3.0.0",
    "start-server-and-test": "^2.0.0",
    "ts-node": "^10.9.1",
    "typescript": "^4.7.4"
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
