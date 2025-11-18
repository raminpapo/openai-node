# tsconfig.build.json - Documentation

## File Metadata
- **Path**: `tsconfig.build.json`
- **Size**: 372 bytes
- **Lines**: 19
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.610458

## Original Source

```json
{
  "extends": "./tsconfig.json",
  "include": ["dist/src"],
  "exclude": [],
  "compilerOptions": {
    "rootDir": "./dist/src",
    "paths": {
      "openai/*": ["./dist/src/*"],
      "openai": ["./dist/src/index.ts"]
    },
    "noEmit": false,
    "declaration": true,
    "declarationMap": true,
    "outDir": "dist",
    "pretty": true,
    "sourceMap": true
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
