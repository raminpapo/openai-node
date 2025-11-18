# stream_background.ts - Documentation

## File Metadata
- **Path**: `examples/responses/stream_background.ts`
- **Size**: 804 bytes
- **Lines**: 43
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.508457

## Original Source

```typescript
#!/usr/bin/env -S npm run tsn -T

import OpenAI from 'openai';

const openai = new OpenAI();

async function main() {
  const runner = openai.responses.stream({
    model: 'gpt-4o-2024-08-06',
    input: 'solve 8x + 31 = 2',
    background: true,
  });

  let id: string | null = null;

  for await (const event of runner) {
    if (event.type == 'response.created') {
      id = event.response.id;
    }

    console.log('event', event);
    if (event.sequence_number == 10) {
      break;
    }
  }

  console.log('Interrupted. Continuing...');

  const runner2 = openai.responses.stream({
    response_id: id!,
    starting_after: 10,
  });

  for await (const event of runner2) {
    console.log('event', event);
  }

  const result = await runner2.finalResponse();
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
