# response.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/src/pages/api/response.ts`
- **Size**: 621 bytes
- **Lines**: 23
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.498457

## Original Source

```typescript
import { NextRequest, NextResponse } from 'next/server';
import OpenAI from 'openai';

export const config = {
  runtime: 'edge',
  unstable_allowDynamic: [
    // This is currently required because `qs` uses `side-channel` which depends on this.
    //
    // Warning: Some features may be broken at runtime because of this.
    '/node_modules/function-bind/**',
  ],
};

export default async (request: NextRequest) => {
  const openai = new OpenAI();

  const result = await openai.completions.create({
    prompt: 'Say this is a test',
    model: 'gpt-3.5-turbo-instruct',
  });
  return NextResponse.json(result);
};

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `next/server`
- `openai`

## Notes

⚡ **Performance**: File uses async/await patterns.
