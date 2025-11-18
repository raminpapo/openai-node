# nativeEnum.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/parsers/nativeEnum.ts`
- **Size**: 786 bytes
- **Lines**: 28
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.522457

## Original Source

```typescript
import { ZodNativeEnumDef } from 'zod/v3';

export type JsonSchema7NativeEnumType = {
  type: 'string' | 'number' | ['string', 'number'];
  enum: (string | number)[];
};

export function parseNativeEnumDef(def: ZodNativeEnumDef): JsonSchema7NativeEnumType {
  const object = def.values;
  const actualKeys = Object.keys(def.values).filter((key: string) => {
    return typeof object[object[key]!] !== 'number';
  });

  const actualValues = actualKeys.map((key: string) => object[key]!);

  const parsedTypes = Array.from(new Set(actualValues.map((values: string | number) => typeof values)));

  return {
    type:
      parsedTypes.length === 1 ?
        parsedTypes[0] === 'string' ?
          'string'
        : 'number'
      : ['string', 'number'],
    enum: actualValues,
  };
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **parseNativeEnumDef**: Function defined at character position 171

### Types/Interfaces

- **JsonSchema7NativeEnumType**: Type/Interface defined at character position 44

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`

## Notes

No specific performance or security notes detected.
