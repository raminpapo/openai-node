# ai-streaming.tsx - Documentation

## File Metadata
- **Path**: `ecosystem-tests/vercel-edge/src/pages/ai-streaming.tsx`
- **Size**: 821 bytes
- **Lines**: 30
- **Extension**: `.tsx`
- **Last Modified**: 2025-11-18T22:38:18.497457

## Original Source

```typescript
import { useChat } from 'ai/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat({ api: '/api/vercel-ai-streaming' });
  console.log({ messages });

  return (
    <div className="mx-auto w-full max-w-md py-24 flex flex-col stretch">
      {messages.map((m) => (
        <div key={m.id}>
          {m.role === 'user' ? 'User: ' : 'AI: '}
          {m.content}
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <label>
          Say something...
          <input
            className="fixed w-full max-w-md bottom-0 border border-gray-300 rounded mb-8 shadow-xl p-2"
            value={input}
            onChange={handleInputChange}
          />
        </label>
        <button type="submit">Send</button>
      </form>
    </div>
  );
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **Chat**: Function defined at character position 52

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `ai/react`

## Notes

No specific performance or security notes detected.
