# websocket.ts - Documentation

## File Metadata
- **Path**: `examples/realtime/websocket.ts`
- **Size**: 1338 bytes
- **Lines**: 50
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.507457

## Original Source

```typescript
import { OpenAIRealtimeWebSocket } from 'openai/realtime/websocket';

async function main() {
  const rt = new OpenAIRealtimeWebSocket({ model: 'gpt-realtime' });

  // access the underlying `ws.WebSocket` instance
  rt.socket.addEventListener('open', () => {
    console.log('Connection opened!');
    rt.send({
      type: 'session.update',
      session: {
        output_modalities: ['text'],
        model: 'gpt-4o-realtime-preview',
        type: 'realtime',
      },
    });

    rt.send({
      type: 'conversation.item.create',
      item: {
        type: 'message',
        role: 'user',
        content: [{ type: 'input_text', text: 'Say a couple paragraphs!' }],
      },
    });

    rt.send({ type: 'response.create' });
  });

  rt.on('error', (err) => {
    // in a real world scenario this should be logged somewhere as you
    // likely want to continue processing events regardless of any errors
    throw err;
  });

  rt.on('session.created', (event) => {
    console.log('session created!', event.session);
    console.log();
  });

  rt.on('response.output_text.delta', (event) => process.stdout.write(event.delta));
  rt.on('response.output_text.done', () => console.log());

  rt.on('response.done', () => rt.close());

  rt.socket.addEventListener('close', () => console.log('\nConnection closed!'));
}

main();

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **main**: Function defined at character position 70

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai/realtime/websocket`

## Notes

⚡ **Performance**: File uses async/await patterns.
