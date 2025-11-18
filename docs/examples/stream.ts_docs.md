# stream.ts - Documentation

## File Metadata
- **Path**: `examples/stream.ts`
- **Size**: 545 bytes
- **Lines**: 25
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.509457

## Original Source

```typescript
#!/usr/bin/env -S npm run tsn -T

import OpenAI from 'openai';

const openai = new OpenAI();

async function main() {
  const runner = openai.chat.completions
    .stream({
      model: 'gpt-3.5-turbo',
      messages: [{ role: 'user', content: 'Say this is a test' }],
    })
    .on('message', (msg) => console.log(msg))
    .on('content', (diff) => process.stdout.write(diff));

  for await (const chunk of runner) {
    console.log('chunk', chunk);
  }

  const result = await runner.finalChatCompletion();
  console.log(result);
}

main();

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 94

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`

## Notes

⚡ **Performance**: File uses async/await patterns.
