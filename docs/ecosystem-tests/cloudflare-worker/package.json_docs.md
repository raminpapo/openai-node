# package.json - Documentation

## File Metadata
- **Path**: `ecosystem-tests/cloudflare-worker/package.json`
- **Size**: 585 bytes
- **Lines**: 23
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.462456

## Original Source

```json
{
	"name": "cfw",
	"version": "0.0.0",
	"private": true,
	"type": "module",
	"scripts": {
		"tsc": "tsc && tsc -p tsconfig.check.json",
		"deploy": "wrangler publish",
		"start": "wrangler dev",
		"test": "node --experimental-vm-modules node_modules/jest/bin/jest.js",
		"test:ci": "start-server-and-test start http://localhost:8787 test"
	},
	"devDependencies": {
		"@cloudflare/workers-types": "^4.20250525.0",
		"fastest-levenshtein": "^1.0.16",
		"jest": "^29.5.0",
		"start-server-and-test": "^2.0.0",
		"ts-jest": "^29.1.0",
		"typescript": "5.8.3",
		"wrangler": "^3.74.0"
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
