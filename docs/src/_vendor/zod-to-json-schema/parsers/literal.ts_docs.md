# literal.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/parsers/literal.ts`
- **Size**: 868 bytes
- **Lines**: 38
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.522457

## Original Source

```typescript
import { ZodLiteralDef } from 'zod/v3';
import { Refs } from '../Refs';

export type JsonSchema7LiteralType =
  | {
      type: 'string' | 'number' | 'integer' | 'boolean';
      const: string | number | boolean;
    }
  | {
      type: 'object' | 'array';
    };

export function parseLiteralDef(def: ZodLiteralDef, refs: Refs): JsonSchema7LiteralType {
  const parsedType = typeof def.value;
  if (
    parsedType !== 'bigint' &&
    parsedType !== 'number' &&
    parsedType !== 'boolean' &&
    parsedType !== 'string'
  ) {
    return {
      type: Array.isArray(def.value) ? 'array' : 'object',
    };
  }

  if (refs.target === 'openApi3') {
    return {
      type: parsedType === 'bigint' ? 'integer' : parsedType,
      enum: [def.value],
    } as any;
  }

  return {
    type: parsedType === 'bigint' ? 'integer' : parsedType,
    const: def.value,
  };
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **parseLiteralDef**: Function defined at character position 265

### Types/Interfaces

- **JsonSchema7LiteralType**: Type/Interface defined at character position 73

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`
- `../Refs`

## Notes

No specific performance or security notes detected.
