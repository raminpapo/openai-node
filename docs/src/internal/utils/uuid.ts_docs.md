# uuid.ts - Documentation

## File Metadata
- **Path**: `src/internal/utils/uuid.ts`
- **Size**: 594 bytes
- **Lines**: 18
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.539457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

/**
 * https://stackoverflow.com/a/2117523
 */
export let uuid4 = function () {
  const { crypto } = globalThis as any;
  if (crypto?.randomUUID) {
    uuid4 = crypto.randomUUID.bind(crypto);
    return crypto.randomUUID();
  }
  const u8 = new Uint8Array(1);
  const randomByte = crypto ? () => crypto.getRandomValues(u8)[0]! : () => (Math.random() * 0xff) & 0xff;
  return '10000000-1000-4000-8000-100000000000'.replace(/[018]/g, (c) =>
    (+c ^ (randomByte() & (15 >> (+c / 4)))).toString(16),
  );
};

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.
/**
* https://stackoverflow.com/a/2117523
*/

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
