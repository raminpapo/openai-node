# vercel-ai-streaming.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/src/pages/api/vercel-ai-streaming.ts`
- **Size**: 873 bytes
- **Lines**: 33
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.499457

## Original Source

```typescript
import OpenAI from 'openai';
import { OpenAIStream, StreamingTextResponse } from 'ai';
import { NextRequest } from 'next/server';

export const config = {
  runtime: 'edge',
  unstable_allowDynamic: [
    // This is currently required because `qs` uses `side-channel` which depends on this.
    '/node_modules/function-bind/**',
  ],
};

export default async (request: NextRequest) => {
  const openai = new OpenAI();

  // Extract the `messages` from the body of the request
  const { messages } = await request.json();

  // Ask OpenAI for a streaming chat completion given the prompt
  const streamResponse = await openai.chat.completions
    .create({
      model: 'gpt-3.5-turbo',
      stream: true,
      messages,
    })
    .asResponse();

  const stream = OpenAIStream(streamResponse);

  // Respond with the stream
  return new StreamingTextResponse(stream);
};

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`
- `ai`
- `next/server`

## Notes

⚡ **Performance**: File uses async/await patterns.
