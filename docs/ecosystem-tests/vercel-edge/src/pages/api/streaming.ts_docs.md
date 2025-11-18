# streaming.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/src/pages/api/streaming.ts`
- **Size**: 773 bytes
- **Lines**: 31
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.499457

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

  const text: string[] = [];

  const stream = await openai.completions.create({
    prompt: 'Say this is a test',
    model: 'gpt-3.5-turbo-instruct',
    stream: true,
  });

  for await (const part of stream) {
    text.push(part.choices[0]?.text || '');
  }

  return NextResponse.json({ text: text.join('') });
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
