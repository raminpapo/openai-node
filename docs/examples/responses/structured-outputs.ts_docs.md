# structured-outputs.ts - Documentation

## File Metadata
- **Path**: `examples/responses/structured-outputs.ts`
- **Size**: 717 bytes
- **Lines**: 33
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.508457

## Original Source

```typescript
#!/usr/bin/env -S npm run tsn -T

import { OpenAI } from 'openai';
import { zodTextFormat } from 'openai/helpers/zod';
import { z } from 'zod/v4'; // Also works for 'zod/v3'

const Step = z.object({
  explanation: z.string(),
  output: z.string(),
});

const MathResponse = z.object({
  steps: z.array(Step),
  final_answer: z.string(),
});

const client = new OpenAI();

async function main() {
  const rsp = await client.responses.parse({
    input: 'solve 8x + 31 = 2',
    model: 'gpt-4o-2024-08-06',
    text: {
      format: zodTextFormat(MathResponse, 'math_response'),
    },
  });

  console.log(rsp.output_parsed);
  console.log('answer: ', rsp.output_parsed?.final_answer);
}

main().catch(console.error);

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 372

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai`
- `openai/helpers/zod`
- `zod/v4`

## Notes

⚡ **Performance**: File uses async/await patterns.
