# alpha.ts - Documentation

## File Metadata
- **Path**: `src/resources/fine-tuning/alpha/alpha.ts`
- **Size**: 737 bytes
- **Lines**: 28
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.570458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../../core/resource';
import * as GradersAPI from './graders';
import {
  GraderRunParams,
  GraderRunResponse,
  GraderValidateParams,
  GraderValidateResponse,
  Graders,
} from './graders';

export class Alpha extends APIResource {
  graders: GradersAPI.Graders = new GradersAPI.Graders(this._client);
}

Alpha.Graders = Graders;

export declare namespace Alpha {
  export {
    Graders as Graders,
    type GraderRunResponse as GraderRunResponse,
    type GraderValidateResponse as GraderValidateResponse,
    type GraderRunParams as GraderRunParams,
    type GraderValidateParams as GraderValidateParams,
  };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Classes

- **Alpha**: Class defined at character position 314

### Types/Interfaces

- **GraderRunResponse**: Type/Interface defined at character position 526
- **GraderValidateResponse**: Type/Interface defined at character position 575
- **GraderRunParams**: Type/Interface defined at character position 634
- **GraderValidateParams**: Type/Interface defined at character position 679

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../../core/resource`
- `./graders`

## Notes

No specific performance or security notes detected.
