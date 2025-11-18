# tsconfig.dist-src.json - Documentation

## File Metadata
- **Path**: `tsconfig.dist-src.json`
- **Size**: 348 bytes
- **Lines**: 12
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.610458

## Original Source

```json
{
  // this config is included in the published src directory to prevent TS errors
  // from appearing when users go to source, and VSCode opens the source .ts file
  // via declaration maps
  "include": ["index.ts"],
  "compilerOptions": {
    "target": "ES2015",
    "lib": ["DOM", "DOM.Iterable", "ES2018"],
    "moduleResolution": "node"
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
