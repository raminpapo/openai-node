# transcriptions.test.ts - Documentation

## File Metadata
- **Path**: `tests/api-resources/audio/transcriptions.test.ts`
- **Size**: 1483 bytes
- **Lines**: 42
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.586458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import OpenAI, { toFile } from 'openai';

const client = new OpenAI({
  apiKey: 'My API Key',
  baseURL: process.env['TEST_API_BASE_URL'] ?? 'http://127.0.0.1:4010',
});

describe('resource transcriptions', () => {
  test('create: only required params', async () => {
    const responsePromise = client.audio.transcriptions.create({
      file: await toFile(Buffer.from('# my file contents'), 'README.md'),
      model: 'gpt-4o-transcribe',
    });
    const rawResponse = await responsePromise.asResponse();
    expect(rawResponse).toBeInstanceOf(Response);
    const response = await responsePromise;
    expect(response).not.toBeInstanceOf(Response);
    const dataAndResponse = await responsePromise.withResponse();
    expect(dataAndResponse.data).toBe(response);
    expect(dataAndResponse.response).toBe(rawResponse);
  });

  test('create: required and optional params', async () => {
    const response = await client.audio.transcriptions.create({
      file: await toFile(Buffer.from('# my file contents'), 'README.md'),
      model: 'gpt-4o-transcribe',
      chunking_strategy: 'auto',
      include: ['logprobs'],
      known_speaker_names: ['string'],
      known_speaker_references: ['string'],
      language: 'language',
      prompt: 'prompt',
      response_format: 'json',
      stream: false,
      temperature: 0,
      timestamp_granularities: ['word'],
    });
  });
});

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`

## Notes

⚡ **Performance**: File uses async/await patterns.
