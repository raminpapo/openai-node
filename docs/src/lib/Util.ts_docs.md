# Util.ts - Documentation

## File Metadata
- **Path**: `src/lib/Util.ts`
- **Size**: 780 bytes
- **Lines**: 24
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.543457

## Original Source

```typescript
/**
 * Like `Promise.allSettled()` but throws an error if any promises are rejected.
 */
export const allSettledWithThrow = async <R>(promises: Promise<R>[]): Promise<R[]> => {
  const results = await Promise.allSettled(promises);
  const rejected = results.filter((result): result is PromiseRejectedResult => result.status === 'rejected');
  if (rejected.length) {
    for (const result of rejected) {
      console.error(result.reason);
    }

    throw new Error(`${rejected.length} promise(s) failed - see the above errors`);
  }

  // Note: TS was complaining about using `.filter().map()` here for some reason
  const values: R[] = [];
  for (const result of results) {
    if (result.status === 'fulfilled') {
      values.push(result.value);
    }
  }
  return values;
};

```

## High-Level Overview

/**
* Like `Promise.allSettled()` but throws an error if any promises are rejected.
*/

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

⚡ **Performance**: File uses async/await patterns.
