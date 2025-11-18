# transcribe.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/src/pages/api/transcribe.ts`
- **Size**: 1442 bytes
- **Lines**: 37
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.499457

## Original Source

```typescript
import { NextRequest, NextResponse } from 'next/server';
import OpenAI, { toFile } from 'openai';
import { TranscriptionCreateParams } from 'openai/resources/audio';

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

  async function typeTests() {
    // @ts-expect-error this should error if the `Uploadable` type was resolved correctly
    await openai.audio.transcriptions.create({ file: { foo: true }, model: 'whisper-1' });
    // @ts-expect-error this should error if the `Uploadable` type was resolved correctly
    await openai.audio.transcriptions.create({ file: null, model: 'whisper-1' });
    // @ts-expect-error this should error if the `Uploadable` type was resolved correctly
    await openai.audio.transcriptions.create({ file: 'test', model: 'whisper-1' });
  }

  const rsp = await fetch('https://audio-samples.github.io/samples/mp3/blizzard_biased/sample-1.mp3');

  const params: TranscriptionCreateParams = {
    model: 'whisper-1',
    file: await toFile(rsp, 'sample-1.mp3'),
  };
  const transcription = await openai.audio.transcriptions.create(params);

  return NextResponse.json(transcription);
};

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **typeTests**: Function defined at character position 536

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `next/server`
- `openai`
- `openai/resources/audio`

## Notes

⚡ **Performance**: File uses async/await patterns.
