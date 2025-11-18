# speech-to-text.ts - Documentation

## File Metadata
- **Path**: `examples/speech-to-text.ts`
- **Size**: 484 bytes
- **Lines**: 20
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.508457

## Original Source

```typescript
import OpenAI from 'openai';
import { recordAudio } from 'openai/helpers/audio';

const openai = new OpenAI();

async function main(): Promise<void> {
  console.log('Recording for 5 seconds...');
  const response = await recordAudio({ timeout: 5000, device: 4 });

  console.log('Transcribing...');
  const transcription = await openai.audio.transcriptions.create({
    file: response,
    model: 'whisper-1',
  });

  console.log(transcription.text);
}

main().catch(console.error);

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 112

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`
- `openai/helpers/audio`

## Notes

⚡ **Performance**: File uses async/await patterns.
