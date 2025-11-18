# enum.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/parsers/enum.ts`
- **Size**: 248 bytes
- **Lines**: 14
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.521457

## Original Source

```typescript
import { ZodEnumDef } from 'zod/v3';

export type JsonSchema7EnumType = {
  type: 'string';
  enum: string[];
};

export function parseEnumDef(def: ZodEnumDef): JsonSchema7EnumType {
  return {
    type: 'string',
    enum: [...def.values],
  };
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **parseEnumDef**: Function defined at character position 114

### Types/Interfaces

- **JsonSchema7EnumType**: Type/Interface defined at character position 38

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`

## Notes

No specific performance or security notes detected.
