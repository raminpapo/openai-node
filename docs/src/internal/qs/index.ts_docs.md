# index.ts - Documentation

## File Metadata
- **Path**: `src/internal/qs/index.ts`
- **Size**: 325 bytes
- **Lines**: 14
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.535457

## Original Source

```typescript
import { default_format, formatters, RFC1738, RFC3986 } from './formats';

const formats = {
  formatters,
  RFC1738,
  RFC3986,
  default: default_format,
};

export { stringify } from './stringify';
export { formats };

export type { DefaultDecoder, DefaultEncoder, Format, ParseOptions, StringifyOptions } from './types';

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `./formats`

## Notes

No specific performance or security notes detected.
