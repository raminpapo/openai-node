# jest.config.cjs - Documentation

## File Metadata
- **Path**: `ecosystem-tests/node-ts-esm-auto/jest.config.cjs`
- **Size**: 599 bytes
- **Lines**: 24
- **Extension**: `.cjs`
- **Last Modified**: 2025-11-18T22:38:18.478456

## Original Source

```
/** @type {import('ts-jest/dist/types').InitialOptionsTsJest} */
module.exports = {
  extensionsToTreatAsEsm: ['.ts'],
  moduleNameMapper: {
    '^(\\.{1,2}/.*)\\.js$': '$1',
  },
  transform: {
    // '^.+\\.[tj]sx?$' to process js/ts with `ts-jest`
    // '^.+\\.m?[tj]sx?$' to process js/ts/mjs/mts with `ts-jest`
    '^.+\\.tsx?$': [
      'ts-jest',
      {
        useESM: true,
        diagnostics: false,
      },
    ],
  },
  testEnvironment: 'node',
  testMatch: ['<rootDir>/tests/*.ts'],
  watchPathIgnorePatterns: ['<rootDir>/node_modules/'],
  verbose: false,
  testTimeout: 60000,
};

```

## High-Level Overview

/** @type {import('ts-jest/dist/types').InitialOptionsTsJest} */

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
