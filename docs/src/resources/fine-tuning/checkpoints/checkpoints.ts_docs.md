# checkpoints.ts - Documentation

## File Metadata
- **Path**: `src/resources/fine-tuning/checkpoints/checkpoints.ts`
- **Size**: 1155 bytes
- **Lines**: 34
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.572458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../../core/resource';
import * as PermissionsAPI from './permissions';
import {
  PermissionCreateParams,
  PermissionCreateResponse,
  PermissionCreateResponsesPage,
  PermissionDeleteParams,
  PermissionDeleteResponse,
  PermissionRetrieveParams,
  PermissionRetrieveResponse,
  Permissions,
} from './permissions';

export class Checkpoints extends APIResource {
  permissions: PermissionsAPI.Permissions = new PermissionsAPI.Permissions(this._client);
}

Checkpoints.Permissions = Permissions;

export declare namespace Checkpoints {
  export {
    Permissions as Permissions,
    type PermissionCreateResponse as PermissionCreateResponse,
    type PermissionRetrieveResponse as PermissionRetrieveResponse,
    type PermissionDeleteResponse as PermissionDeleteResponse,
    type PermissionCreateResponsesPage as PermissionCreateResponsesPage,
    type PermissionCreateParams as PermissionCreateParams,
    type PermissionRetrieveParams as PermissionRetrieveParams,
    type PermissionDeleteParams as PermissionDeleteParams,
  };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Classes

- **Checkpoints**: Class defined at character position 439

### Types/Interfaces

- **PermissionCreateResponse**: Type/Interface defined at character position 705
- **PermissionRetrieveResponse**: Type/Interface defined at character position 768
- **PermissionDeleteResponse**: Type/Interface defined at character position 835
- **PermissionCreateResponsesPage**: Type/Interface defined at character position 898
- **PermissionCreateParams**: Type/Interface defined at character position 971
- **PermissionRetrieveParams**: Type/Interface defined at character position 1030
- **PermissionDeleteParams**: Type/Interface defined at character position 1093

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../../core/resource`
- `./permissions`

## Notes

No specific performance or security notes detected.
