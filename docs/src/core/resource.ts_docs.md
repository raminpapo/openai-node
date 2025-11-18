# resource.ts - Documentation

## File Metadata
- **Path**: `src/core/resource.ts`
- **Size**: 261 bytes
- **Lines**: 12
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.530457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import type { OpenAI } from '../client';

export abstract class APIResource {
  protected _client: OpenAI;

  constructor(client: OpenAI) {
    this._client = client;
  }
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Classes

- **APIResource**: Class defined at character position 146

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../client`

## Notes

No specific performance or security notes detected.
