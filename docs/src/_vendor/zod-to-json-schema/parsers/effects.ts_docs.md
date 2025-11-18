# effects.ts - Documentation

## File Metadata
- **Path**: `src/_vendor/zod-to-json-schema/parsers/effects.ts`
- **Size**: 362 bytes
- **Lines**: 12
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.521457

## Original Source

```typescript
import { ZodEffectsDef } from 'zod/v3';
import { JsonSchema7Type, parseDef } from '../parseDef';
import { Refs } from '../Refs';

export function parseEffectsDef(
  _def: ZodEffectsDef,
  refs: Refs,
  forceResolution: boolean,
): JsonSchema7Type | undefined {
  return refs.effectStrategy === 'input' ? parseDef(_def.schema._def, refs, forceResolution) : {};
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **parseEffectsDef**: Function defined at character position 130

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `zod/v3`
- `../parseDef`
- `../Refs`

## Notes

No specific performance or security notes detected.
