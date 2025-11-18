# index.ts - Documentation

## File Metadata
- **Path**: `src/index.ts`
- **Size**: 719 bytes
- **Lines**: 27
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.531457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

export { OpenAI as default } from './client';

export { type Uploadable, toFile } from './core/uploads';
export { APIPromise } from './core/api-promise';
export { OpenAI, type ClientOptions } from './client';
export { PagePromise } from './core/pagination';
export {
  OpenAIError,
  APIError,
  APIConnectionError,
  APIConnectionTimeoutError,
  APIUserAbortError,
  NotFoundError,
  ConflictError,
  RateLimitError,
  BadRequestError,
  AuthenticationError,
  InternalServerError,
  PermissionDeniedError,
  UnprocessableEntityError,
  InvalidWebhookSignatureError,
} from './core/error';

export { AzureOpenAI } from './azure';

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Types/Interfaces

- **Uploadable**: Type/Interface defined at character position 144
- **ClientOptions**: Type/Interface defined at character position 259

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
