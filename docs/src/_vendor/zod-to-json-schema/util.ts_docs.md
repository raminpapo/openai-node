# util.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/util.ts`
- **Size**: 342 bytes
- **Lines**: 12
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.526457

## Original Source

```typescript
import type { ZodSchema, ZodTypeDef } from 'zod/v3';

export const zodDef = (zodSchema: ZodSchema | ZodTypeDef): ZodTypeDef => {
  return '_def' in zodSchema ? zodSchema._def : zodSchema;
};

export function isEmptyObj(obj: Object | null | undefined): boolean {
  if (!obj) return true;
  for (const _k in obj) return false;
  return true;
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **isEmptyObj**: Function defined at character position 192

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`

## Notes

No specific performance or security notes detected.
