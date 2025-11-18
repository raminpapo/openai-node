# stream.ts - Documentation

## File Metadata
- **Path**: `examples/responses/stream.ts`
- **Size**: 530 bytes
- **Lines**: 25
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.507457

## Original Source

```typescript
#!/usr/bin/env -S npm run tsn -T

import OpenAI from 'openai';

const openai = new OpenAI();

async function main() {
  const runner = openai.responses
    .stream({
      model: 'gpt-4o-2024-08-06',
      input: 'solve 8x + 31 = 2',
    })
    .on('event', (event) => console.log(event))
    .on('response.output_text.delta', (diff) => process.stdout.write(diff.delta));

  for await (const event of runner) {
    console.log('event', event);
  }

  const result = await runner.finalResponse();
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
