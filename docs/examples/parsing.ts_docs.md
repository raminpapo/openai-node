# parsing.ts - Documentation

## File Metadata
- **Path**: `examples/parsing.ts`
- **Size**: 914 bytes
- **Lines**: 37
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.506457

## Original Source

```typescript
import { zodResponseFormat } from 'openai/helpers/zod';
import OpenAI from 'openai/index';
import { z } from 'zod/v4'; // Also works for 'zod/v3'

const Step = z.object({
  explanation: z.string(),
  output: z.string(),
});

const MathResponse = z.object({
  steps: z.array(Step),
  final_answer: z.string(),
});

async function main() {
  const client = new OpenAI();

  const completion = await client.chat.completions.parse({
    model: 'gpt-4o-2024-08-06',
    messages: [
      { role: 'system', content: 'You are a helpful math tutor.' },
      { role: 'user', content: 'solve 8x + 31 = 2' },
    ],
    response_format: zodResponseFormat(MathResponse, 'math_response'),
  });

  console.dir(completion, { depth: 5 });

  const message = completion.choices[0]?.message;
  if (message?.parsed) {
    console.log(message.parsed.steps);
    console.log(`answer: ${message.parsed.final_answer}`);
  }
}

main();

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 314

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai/helpers/zod`
- `openai/index`
- `zod/v4`

## Notes

⚡ **Performance**: File uses async/await patterns.
