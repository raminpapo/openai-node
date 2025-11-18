# set.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/parsers/set.ts`
- **Size**: 970 bytes
- **Lines**: 37
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.525457

## Original Source

```typescript
import { ZodSetDef } from 'zod/v3';
import { ErrorMessages, setResponseValueAndErrors } from '../errorMessages';
import { JsonSchema7Type, parseDef } from '../parseDef';
import { Refs } from '../Refs';

export type JsonSchema7SetType = {
  type: 'array';
  uniqueItems: true;
  items?: JsonSchema7Type | undefined;
  minItems?: number;
  maxItems?: number;
  errorMessage?: ErrorMessages<JsonSchema7SetType>;
};

export function parseSetDef(def: ZodSetDef, refs: Refs): JsonSchema7SetType {
  const items = parseDef(def.valueType._def, {
    ...refs,
    currentPath: [...refs.currentPath, 'items'],
  });

  const schema: JsonSchema7SetType = {
    type: 'array',
    uniqueItems: true,
    items,
  };

  if (def.minSize) {
    setResponseValueAndErrors(schema, 'minItems', def.minSize.value, def.minSize.message, refs);
  }

  if (def.maxSize) {
    setResponseValueAndErrors(schema, 'maxItems', def.maxSize.value, def.maxSize.message, refs);
  }

  return schema;
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **parseSetDef**: Function defined at character position 413

### Types/Interfaces

- **JsonSchema7SetType**: Type/Interface defined at character position 203

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`
- `../errorMessages`
- `../parseDef`
- `../Refs`

## Notes

No specific performance or security notes detected.
