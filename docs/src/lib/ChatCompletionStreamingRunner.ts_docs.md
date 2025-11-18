# ChatCompletionStreamingRunner.ts - Documentation

## File Metadata
- **Path**: `src/lib/ChatCompletionStreamingRunner.ts`
- **Size**: 1973 bytes
- **Lines**: 51
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.541457

## Original Source

```typescript
import {
  type ChatCompletionChunk,
  type ChatCompletionCreateParamsStreaming,
} from '../resources/chat/completions';
import { RunnerOptions, type AbstractChatCompletionRunnerEvents } from './AbstractChatCompletionRunner';
import { type ReadableStream } from '../internal/shim-types';
import { RunnableTools, type BaseFunctionsArgs } from './RunnableFunction';
import { ChatCompletionSnapshot, ChatCompletionStream } from './ChatCompletionStream';
import OpenAI from '../index';
import { AutoParseableTool } from '../lib/parser';

export interface ChatCompletionStreamEvents extends AbstractChatCompletionRunnerEvents {
  content: (contentDelta: string, contentSnapshot: string) => void;
  chunk: (chunk: ChatCompletionChunk, snapshot: ChatCompletionSnapshot) => void;
}

export type ChatCompletionStreamingToolRunnerParams<FunctionsArgs extends BaseFunctionsArgs> = Omit<
  ChatCompletionCreateParamsStreaming,
  'tools'
> & {
  tools: RunnableTools<FunctionsArgs> | AutoParseableTool<any, true>[];
};

export class ChatCompletionStreamingRunner<ParsedT = null>
  extends ChatCompletionStream<ParsedT>
  implements AsyncIterable<ChatCompletionChunk>
{
  static override fromReadableStream(stream: ReadableStream): ChatCompletionStreamingRunner<null> {
    const runner = new ChatCompletionStreamingRunner(null);
    runner._run(() => runner._fromReadableStream(stream));
    return runner;
  }

  static runTools<T extends (string | object)[], ParsedT = null>(
    client: OpenAI,
    params: ChatCompletionStreamingToolRunnerParams<T>,
    options?: RunnerOptions,
  ): ChatCompletionStreamingRunner<ParsedT> {
    const runner = new ChatCompletionStreamingRunner<ParsedT>(
      // @ts-expect-error TODO these types are incompatible
      params,
    );
    const opts = {
      ...options,
      headers: { ...options?.headers, 'X-Stainless-Helper-Method': 'runTools' },
    };
    runner._run(() => runner._runTools(client, params, opts));
    return runner;
  }
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough


### Classes

- **ChatCompletionStreamingRunner**: Class defined at character position 1007

### Types/Interfaces

- **ChatCompletionChunk**: Type/Interface defined at character position 11
- **ChatCompletionCreateParamsStreaming**: Type/Interface defined at character position 39
- **AbstractChatCompletionRunnerEvents**: Type/Interface defined at character position 145
- **ReadableStream**: Type/Interface defined at character position 235
- **BaseFunctionsArgs**: Type/Interface defined at character position 312
- **ChatCompletionStreamEvents**: Type/Interface defined at character position 534
- **ChatCompletionStreamingToolRunnerParams**: Type/Interface defined at character position 775

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `./AbstractChatCompletionRunner`
- `../internal/shim-types`
- `./RunnableFunction`
- `./ChatCompletionStream`
- `../index`
- `../lib/parser`

## Notes

No specific performance or security notes detected.
