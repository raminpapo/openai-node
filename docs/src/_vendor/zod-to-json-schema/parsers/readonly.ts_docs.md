# readonly.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/parsers/readonly.ts`
- **Size**: 238 bytes
- **Lines**: 8
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.524457

## Original Source

```typescript
import { ZodReadonlyDef } from 'zod/v3';
import { parseDef } from '../parseDef';
import { Refs } from '../Refs';

export const parseReadonlyDef = (def: ZodReadonlyDef<any>, refs: Refs) => {
  return parseDef(def.innerType._def, refs);
};

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`
- `../parseDef`
- `../Refs`

## Notes

No specific performance or security notes detected.
