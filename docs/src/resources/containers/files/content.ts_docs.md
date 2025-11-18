# content.ts - Documentation

## File Metadata
- **Path**: `src/resources/containers/files/content.ts`
- **Size**: 1021 bytes
- **Lines**: 30
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.563457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../../core/resource';
import { APIPromise } from '../../../core/api-promise';
import { buildHeaders } from '../../../internal/headers';
import { RequestOptions } from '../../../internal/request-options';
import { path } from '../../../internal/utils/path';

export class Content extends APIResource {
  /**
   * Retrieve Container File Content
   */
  retrieve(fileID: string, params: ContentRetrieveParams, options?: RequestOptions): APIPromise<Response> {
    const { container_id } = params;
    return this._client.get(path`/containers/${container_id}/files/${fileID}/content`, {
      ...options,
      headers: buildHeaders([{ Accept: 'application/binary' }, options?.headers]),
      __binaryResponse: true,
    });
  }
}

export interface ContentRetrieveParams {
  container_id: string;
}

export declare namespace Content {
  export { type ContentRetrieveParams as ContentRetrieveParams };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.
/**
* Retrieve Container File Content
*/

## Detailed Walkthrough


### Classes

- **Content**: Class defined at character position 378

### Types/Interfaces

- **ContentRetrieveParams**: Type/Interface defined at character position 850
- **ContentRetrieveParams**: Type/Interface defined at character position 964

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../../core/resource`
- `../../../core/api-promise`
- `../../../internal/headers`
- `../../../internal/request-options`
- `../../../internal/utils/path`

## Notes

No specific performance or security notes detected.
