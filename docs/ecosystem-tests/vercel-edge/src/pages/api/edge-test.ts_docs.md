# edge-test.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/src/pages/api/edge-test.ts`
- **Size**: 2368 bytes
- **Lines**: 80
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.497457

## Original Source

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { distance } from 'fastest-levenshtein';
import OpenAI from 'openai';
import { uploadWebApiTestCases } from '../../uploadWebApiTestCases';

export const config = {
  runtime: 'edge',
  unstable_allowDynamic: [
    // This is currently required because `qs` uses `side-channel` which depends on this.
    //
    // Warning: Some features may be broken at runtime because of this.
    '/node_modules/function-bind/**',
  ],
};

type Test = { description: string; handler: () => Promise<void> };

const tests: Test[] = [];
function it(description: string, handler: () => Promise<void>) {
  tests.push({ description, handler });
}
function expectEqual(a: any, b: any) {
  if (!Object.is(a, b)) {
    throw new Error(`expected values to be equal: ${JSON.stringify({ a, b })}`);
  }
}
function expectSimilar(received: string, expected: string, maxDistance: number) {
  const receivedDistance = distance(received, expected);
  if (receivedDistance < maxDistance) {
    return;
  }

  const message = [
    `Received: ${JSON.stringify(received)}`,
    `Expected: ${JSON.stringify(expected)}`,
    `Max distance: ${maxDistance}`,
    `Received distance: ${receivedDistance}`,
  ].join('\n');

  throw new Error(message);
}

export default async (request: NextRequest) => {
  try {
    console.error('creating client');
    const client = new OpenAI();
    console.error('created client');

    uploadWebApiTestCases({
      client: client as any,
      it,
      expectEqual,
      expectSimilar,
      runtime: 'edge',
    });

    let allPassed = true;
    const results = [];

    for (const { description, handler } of tests) {
      console.error('running', description);
      let result;
      try {
        result = await handler();
        console.error('passed ', description);
      } catch (error) {
        console.error('failed ', description, error);
        allPassed = false;
        result = error instanceof Error ? error.stack : String(error);
      }
      results.push(`${description}\n\n${String(result)}`);
    }

    return new NextResponse(allPassed ? 'Passed!' : results.join('\n\n'));
  } catch (error) {
    console.error(error instanceof Error ? error.stack : String(error));
    return new NextResponse(error instanceof Error ? error.stack : String(error), { status: 500 });
  }
};

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **it**: Function defined at character position 584
- **expectEqual**: Function defined at character position 691
- **expectSimilar**: Function defined at character position 843

### Types/Interfaces

- **Test**: Type/Interface defined at character position 490

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `next/server`
- `fastest-levenshtein`
- `openai`
- `../../uploadWebApiTestCases`

## Notes

⚡ **Performance**: File uses async/await patterns.
