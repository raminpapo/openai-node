# models.ts - Documentation

## File Metadata
- **Path**: `src/resources/models.ts`
- **Size**: 2016 bytes
- **Lines**: 74
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.576458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../core/resource';
import { APIPromise } from '../core/api-promise';
import { Page, PagePromise } from '../core/pagination';
import { RequestOptions } from '../internal/request-options';
import { path } from '../internal/utils/path';

export class Models extends APIResource {
  /**
   * Retrieves a model instance, providing basic information about the model such as
   * the owner and permissioning.
   */
  retrieve(model: string, options?: RequestOptions): APIPromise<Model> {
    return this._client.get(path`/models/${model}`, options);
  }

  /**
   * Lists the currently available models, and provides basic information about each
   * one such as the owner and availability.
   */
  list(options?: RequestOptions): PagePromise<ModelsPage, Model> {
    return this._client.getAPIList('/models', Page<Model>, options);
  }

  /**
   * Delete a fine-tuned model. You must have the Owner role in your organization to
   * delete a model.
   */
  delete(model: string, options?: RequestOptions): APIPromise<ModelDeleted> {
    return this._client.delete(path`/models/${model}`, options);
  }
}

// Note: no pagination actually occurs yet, this is for forwards-compatibility.
export type ModelsPage = Page<Model>;

/**
 * Describes an OpenAI model offering that can be used with the API.
 */
export interface Model {
  /**
   * The model identifier, which can be referenced in the API endpoints.
   */
  id: string;

  /**
   * The Unix timestamp (in seconds) when the model was created.
   */
  created: number;

  /**
   * The object type, which is always "model".
   */
  object: 'model';

  /**
   * The organization that owns the model.
   */
  owned_by: string;
}

export interface ModelDeleted {
  id: string;

  deleted: boolean;

  object: string;
}

export declare namespace Models {
  export { type Model as Model, type ModelDeleted as ModelDeleted, type ModelsPage as ModelsPage };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.
/**
* Retrieves a model instance, providing basic information about the model such as
* the owner and permissioning.
*/

## Detailed Walkthrough


### Classes

- **Models**: Class defined at character position 352

### Types/Interfaces

- **ModelsPage**: Type/Interface defined at character position 1296
- **Model**: Type/Interface defined at character position 1412
- **ModelDeleted**: Type/Interface defined at character position 1791
- **Model**: Type/Interface defined at character position 1925
- **ModelDeleted**: Type/Interface defined at character position 1946
- **ModelsPage**: Type/Interface defined at character position 1981

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../core/resource`
- `../core/api-promise`
- `../core/pagination`
- `../internal/request-options`
- `../internal/utils/path`

## Notes

No specific performance or security notes detected.
