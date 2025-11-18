# websocket.ts - Documentation

## File Metadata
- **Path**: `examples/azure/realtime/websocket.ts`
- **Size**: 1842 bytes
- **Lines**: 62
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.502457

## Original Source

```typescript
import { OpenAIRealtimeWebSocket } from 'openai/realtime/websocket';
import { AzureOpenAI } from 'openai';
import { DefaultAzureCredential, getBearerTokenProvider } from '@azure/identity';
import 'dotenv/config';

async function main() {
  const cred = new DefaultAzureCredential();
  const scope = 'https://cognitiveservices.azure.com/.default';
  const deploymentName = 'gpt-4o-realtime-preview-1001';
  const azureADTokenProvider = getBearerTokenProvider(cred, scope);
  const client = new AzureOpenAI({
    azureADTokenProvider,
    apiVersion: '2024-10-01-preview',
    deployment: deploymentName,
  });
  const rt = await OpenAIRealtimeWebSocket.azure(client);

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

- **main**: Function defined at character position 214

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai/realtime/websocket`
- `openai`
- `@azure/identity`

## Notes

⚡ **Performance**: File uses async/await patterns.
