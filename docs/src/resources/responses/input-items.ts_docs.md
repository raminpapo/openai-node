# input-items.ts - Documentation

## File Metadata
- **Path**: `src/resources/responses/input-items.ts`
- **Size**: 2288 bytes
- **Lines**: 88
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.580458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../core/resource';
import * as ResponsesAPI from './responses';
import { ResponseItemsPage } from './responses';
import { CursorPage, type CursorPageParams, PagePromise } from '../../core/pagination';
import { RequestOptions } from '../../internal/request-options';
import { path } from '../../internal/utils/path';

export class InputItems extends APIResource {
  /**
   * Returns a list of input items for a given response.
   *
   * @example
   * ```ts
   * // Automatically fetches more pages as needed.
   * for await (const responseItem of client.responses.inputItems.list(
   *   'response_id',
   * )) {
   *   // ...
   * }
   * ```
   */
  list(
    responseID: string,
    query: InputItemListParams | null | undefined = {},
    options?: RequestOptions,
  ): PagePromise<ResponseItemsPage, ResponsesAPI.ResponseItem> {
    return this._client.getAPIList(
      path`/responses/${responseID}/input_items`,
      CursorPage<ResponsesAPI.ResponseItem>,
      { query, ...options },
    );
  }
}

/**
 * A list of Response items.
 */
export interface ResponseItemList {
  /**
   * A list of items used to generate this response.
   */
  data: Array<ResponsesAPI.ResponseItem>;

  /**
   * The ID of the first item in the list.
   */
  first_id: string;

  /**
   * Whether there are more items available.
   */
  has_more: boolean;

  /**
   * The ID of the last item in the list.
   */
  last_id: string;

  /**
   * The type of object returned, must be `list`.
   */
  object: 'list';
}

export interface InputItemListParams extends CursorPageParams {
  /**
   * Additional fields to include in the response. See the `include` parameter for
   * Response creation above for more information.
   */
  include?: Array<ResponsesAPI.ResponseIncludable>;

  /**
   * The order to return the input items in. Default is `desc`.
   *
   * - `asc`: Return the input items in ascending order.
   * - `desc`: Return the input items in descending order.
   */
  order?: 'asc' | 'desc';
}

export declare namespace InputItems {
  export { type ResponseItemList as ResponseItemList, type InputItemListParams as InputItemListParams };
}

export { type ResponseItemsPage };

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.
/**
* Returns a list of input items for a given response.
*
* @example
* ```ts
* // Automatically fetches more pages as needed.
* for await (const responseItem of client.responses.inputItems.list(
*   'response_id',
* )) {
*   // ...
* }
* ```
*/

## Detailed Walkthrough


### Classes

- **InputItems**: Class defined at character position 437

### Types/Interfaces

- **CursorPageParams**: Type/Interface defined at character position 254
- **ResponseItemList**: Type/Interface defined at character position 1162
- **InputItemListParams**: Type/Interface defined at character position 1618
- **ResponseItemList**: Type/Interface defined at character position 2156
- **InputItemListParams**: Type/Interface defined at character position 2199
- **ResponseItemsPage**: Type/Interface defined at character position 2262

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../core/resource`
- `./responses`
- `./responses`
- `../../core/pagination`
- `../../internal/request-options`
- `../../internal/utils/path`

## Notes

⚡ **Performance**: File uses async/await patterns.
