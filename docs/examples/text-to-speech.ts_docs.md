# text-to-speech.ts - Documentation

## File Metadata
- **Path**: `examples/text-to-speech.ts`
- **Size**: 500 bytes
- **Lines**: 24
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.509457

## Original Source

```typescript
import OpenAI from 'openai';
import { playAudio } from 'openai/helpers/audio';

const openai = new OpenAI();

const exampleText = `
I see skies of blue and clouds of white
The bright blessed days, the dark sacred nights
And I think to myself
What a wonderful world
`.trim();

async function main(): Promise<void> {
  const response = await openai.audio.speech.create({
    model: 'tts-1',
    voice: 'nova',
    input: exampleText,
  });

  await playAudio(response);
}

main().catch(console.error);

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 276

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`
- `openai/helpers/audio`

## Notes

⚡ **Performance**: File uses async/await patterns.
