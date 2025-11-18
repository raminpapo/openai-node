# parsing-stream.ts - Documentation

## File Metadata
- **Path**: `examples/parsing-stream.ts`
- **Size**: 1416 bytes
- **Lines**: 58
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

  const stream = client.chat.completions
    .stream({
      model: 'gpt-4o-2024-08-06',
      messages: [
        {
          role: 'user',
          content: `What's the weather like in SF?`,
        },
      ],
      response_format: zodResponseFormat(MathResponse, 'math_response'),
    })
    .on('refusal.delta', ({ delta }) => {
      process.stdout.write(delta);
    })
    .on('refusal.done', () => console.log('\n\nrequest refused 😱'))
    .on('content.delta', ({ snapshot, parsed }) => {
      console.log('content:', snapshot);
      console.log('parsed:', parsed);
      console.log();
    })
    .on('content.done', (props) => {
      if (props.parsed) {
        console.log('\n\nfinished parsing!');
        console.log(`answer: ${props.parsed.final_answer}`);
      }
    });

  await stream.done();

  const completion = await stream.finalChatCompletion();

  console.dir(completion, { depth: 5 });

  const message = completion.choices[0]?.message;
  if (message?.parsed) {
    console.log(message.parsed.steps);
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
