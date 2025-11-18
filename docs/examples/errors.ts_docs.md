# errors.ts - Documentation

## File Metadata
- **Path**: `examples/errors.ts`
- **Size**: 698 bytes
- **Lines**: 30
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.503457

## Original Source

```typescript
#!/usr/bin/env -S npm run tsn -T

import OpenAI, { NotFoundError } from 'openai';

// gets API Key from environment variable OPENAI_API_KEY
const client = new OpenAI();

async function main() {
  try {
    await client.completions.create({
      prompt: 'Say this is a test',
      model: 'unknown-model',
    });
  } catch (err) {
    if (err instanceof NotFoundError) {
      console.log(`Caught NotFoundError!`);
      console.log(err);
      console.log(`message: `, err.message);
      console.log(`code: `, err.code);
      console.log(`type: `, err.type);
      console.log(`param: `, err.param);
    } else {
      console.log(`Raised unknown error`);
      throw err;
    }
  }
}

main();

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 170

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`

## Notes

⚡ **Performance**: File uses async/await patterns.
