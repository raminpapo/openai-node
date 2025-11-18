# test.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/tests/test.ts`
- **Size**: 428 bytes
- **Lines**: 22
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.500457

## Original Source

```typescript
const baseUrl = process.env.TEST_BASE_URL || 'http://localhost:3000';
console.log(baseUrl);

it(
  'node runtime',
  async () => {
    expect(await (await fetch(`${baseUrl}/api/node-test`)).text()).toEqual('Passed!');
  },
  3 * 60000,
);

it(
  'edge runtime',
  async () => {
    expect(await (await fetch(`${baseUrl}/api/edge-test`)).text()).toEqual('Passed!');
  },
  3 * 60000,
);

// make isolatedModules happy
export {};

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

🔐 **Security**: File accesses environment variables.
⚡ **Performance**: File uses async/await patterns.
