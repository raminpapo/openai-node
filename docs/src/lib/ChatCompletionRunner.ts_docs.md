# ChatCompletionRunner.ts - Documentation

## File Metadata
- **Path**: `src/lib/ChatCompletionRunner.ts`
- **Size**: 1710 bytes
- **Lines**: 55
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.541457

## Original Source

```typescript
import {
  type ChatCompletionMessageParam,
  type ChatCompletionCreateParamsNonStreaming,
} from '../resources/chat/completions';
import { type BaseFunctionsArgs, RunnableTools } from './RunnableFunction';
import {
  AbstractChatCompletionRunner,
  AbstractChatCompletionRunnerEvents,
  RunnerOptions,
} from './AbstractChatCompletionRunner';
import { isAssistantMessage } from './chatCompletionUtils';
import OpenAI from '../index';
import { AutoParseableTool } from '../lib/parser';

export interface ChatCompletionRunnerEvents extends AbstractChatCompletionRunnerEvents {
  content: (content: string) => void;
}

export type ChatCompletionToolRunnerParams<FunctionsArgs extends BaseFunctionsArgs> = Omit<
  ChatCompletionCreateParamsNonStreaming,
  'tools'
> & {
  tools: RunnableTools<FunctionsArgs> | AutoParseableTool<any, true>[];
};

export class ChatCompletionRunner<ParsedT = null> extends AbstractChatCompletionRunner<
  ChatCompletionRunnerEvents,
  ParsedT
> {
  static runTools<ParsedT>(
    client: OpenAI,
    params: ChatCompletionToolRunnerParams<any[]>,
    options?: RunnerOptions,
  ): ChatCompletionRunner<ParsedT> {
    const runner = new ChatCompletionRunner<ParsedT>();
    const opts = {
      ...options,
      headers: { ...options?.headers, 'X-Stainless-Helper-Method': 'runTools' },
    };
    runner._run(() => runner._runTools(client, params, opts));
    return runner;
  }

  override _addMessage(
    this: ChatCompletionRunner<ParsedT>,
    message: ChatCompletionMessageParam,
    emit: boolean = true,
  ) {
    super._addMessage(message, emit);
    if (isAssistantMessage(message) && message.content) {
      this._emit('content', message.content as string);
    }
  }
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough


### Classes

- **ChatCompletionRunner**: Class defined at character position 843

### Types/Interfaces

- **ChatCompletionMessageParam**: Type/Interface defined at character position 11
- **ChatCompletionCreateParamsNonStreaming**: Type/Interface defined at character position 46
- **BaseFunctionsArgs**: Type/Interface defined at character position 140
- **ChatCompletionRunnerEvents**: Type/Interface defined at character position 487
- **ChatCompletionToolRunnerParams**: Type/Interface defined at character position 617

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `./RunnableFunction`
- `./chatCompletionUtils`
- `../index`
- `../lib/parser`

## Notes

No specific performance or security notes detected.
