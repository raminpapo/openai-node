# formats.ts - Documentation

## File Metadata
- **Path**: `src/internal/qs/formats.ts`
- **Size**: 391 bytes
- **Lines**: 11
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.534457

## Original Source

```typescript
import type { Format } from './types';

export const default_format: Format = 'RFC3986';
export const default_formatter = (v: PropertyKey) => String(v);
export const formatters: Record<Format, (str: PropertyKey) => string> = {
  RFC1738: (v: PropertyKey) => String(v).replace(/%20/g, '+'),
  RFC3986: default_formatter,
};
export const RFC1738 = 'RFC1738';
export const RFC3986 = 'RFC3986';

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `./types`

## Notes

No specific performance or security notes detected.
