# chatCompletionUtils.ts - Documentation

## File Metadata
- **Path**: `src/lib/chatCompletionUtils.ts`
- **Size**: 614 bytes
- **Lines**: 22
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.543457

## Original Source

```typescript
import {
  type ChatCompletionAssistantMessageParam,
  type ChatCompletionMessageParam,
  type ChatCompletionToolMessageParam,
} from '../resources';

export const isAssistantMessage = (
  message: ChatCompletionMessageParam | null | undefined,
): message is ChatCompletionAssistantMessageParam => {
  return message?.role === 'assistant';
};

export const isToolMessage = (
  message: ChatCompletionMessageParam | null | undefined,
): message is ChatCompletionToolMessageParam => {
  return message?.role === 'tool';
};

export function isPresent<T>(obj: T | null | undefined): obj is T {
  return obj != null;
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough


### Types/Interfaces

- **ChatCompletionAssistantMessageParam**: Type/Interface defined at character position 11
- **ChatCompletionMessageParam**: Type/Interface defined at character position 55
- **ChatCompletionToolMessageParam**: Type/Interface defined at character position 90

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
