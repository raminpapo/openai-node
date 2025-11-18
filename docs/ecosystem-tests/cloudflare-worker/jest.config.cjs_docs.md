# jest.config.cjs - Documentation

## File Metadata
- **Path**: `ecosystem-tests/cloudflare-worker/jest.config.cjs`
- **Size**: 260 bytes
- **Lines**: 10
- **Extension**: `.cjs`
- **Last Modified**: 2025-11-18T22:38:18.460456

## Original Source

```
/** @type {import('ts-jest/dist/types').InitialOptionsTsJest} */
module.exports = {
	transform: {},
	testEnvironment: 'node',
	testMatch: ['<rootDir>/tests/*.js'],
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
