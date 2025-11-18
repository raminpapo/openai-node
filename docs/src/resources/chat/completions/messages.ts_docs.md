# messages.ts - Documentation

## File Metadata
- **Path**: `src/resources/chat/completions/messages.ts`
- **Size**: 1709 bytes
- **Lines**: 51
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.561457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../../core/resource';
import * as CompletionsAPI from './completions';
import { ChatCompletionStoreMessagesPage } from './completions';
import { CursorPage, type CursorPageParams, PagePromise } from '../../../core/pagination';
import { RequestOptions } from '../../../internal/request-options';
import { path } from '../../../internal/utils/path';

export class Messages extends APIResource {
  /**
   * Get the messages in a stored chat completion. Only Chat Completions that have
   * been created with the `store` parameter set to `true` will be returned.
   *
   * @example
   * ```ts
   * // Automatically fetches more pages as needed.
   * for await (const chatCompletionStoreMessage of client.chat.completions.messages.list(
   *   'completion_id',
   * )) {
   *   // ...
   * }
   * ```
   */
  list(
    completionID: string,
    query: MessageListParams | null | undefined = {},
    options?: RequestOptions,
  ): PagePromise<ChatCompletionStoreMessagesPage, CompletionsAPI.ChatCompletionStoreMessage> {
    return this._client.getAPIList(
      path`/chat/completions/${completionID}/messages`,
      CursorPage<CompletionsAPI.ChatCompletionStoreMessage>,
      { query, ...options },
    );
  }
}

export interface MessageListParams extends CursorPageParams {
  /**
   * Sort order for messages by timestamp. Use `asc` for ascending order or `desc`
   * for descending order. Defaults to `asc`.
   */
  order?: 'asc' | 'desc';
}

export declare namespace Messages {
  export { type MessageListParams as MessageListParams };
}

export { type ChatCompletionStoreMessagesPage };

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.
/**
* Get the messages in a stored chat completion. Only Chat Completions that have
* been created with the `store` parameter set to `true` will be returned.
*
* @example
* ```ts
* // Automatically fetches more pages as needed.
* for await (const chatCompletionStoreMessage of client.chat.completions.messages.list(
*   'completion_id',
* )) {
*   // ...
* }
* ```
*/

## Detailed Walkthrough


### Classes

- **Messages**: Class defined at character position 469

### Types/Interfaces

- **CursorPageParams**: Type/Interface defined at character position 277
- **MessageListParams**: Type/Interface defined at character position 1331
- **MessageListParams**: Type/Interface defined at character position 1610
- **ChatCompletionStoreMessagesPage**: Type/Interface defined at character position 1669

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../../core/resource`
- `./completions`
- `./completions`
- `../../../core/pagination`
- `../../../internal/request-options`
- `../../../internal/utils/path`

## Notes

⚡ **Performance**: File uses async/await patterns.
