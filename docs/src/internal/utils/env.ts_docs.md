# env.ts - Documentation

## File Metadata
- **Path**: `src/internal/utils/env.ts`
- **Size**: 612 bytes
- **Lines**: 19
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.538457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

/**
 * Read an environment variable.
 *
 * Trims beginning and trailing whitespace.
 *
 * Will return undefined if the environment variable doesn't exist or cannot be accessed.
 */
export const readEnv = (env: string): string | undefined => {
  if (typeof (globalThis as any).process !== 'undefined') {
    return (globalThis as any).process.env?.[env]?.trim() ?? undefined;
  }
  if (typeof (globalThis as any).Deno !== 'undefined') {
    return (globalThis as any).Deno.env?.get?.(env)?.trim();
  }
  return undefined;
};

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.
/**
* Read an environment variable.
*
* Trims beginning and trailing whitespace.
*
* Will return undefined if the environment variable doesn't exist or cannot be accessed.
*/

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
