# graders.ts - Documentation

## File Metadata
- **Path**: `src/resources/graders/graders.ts`
- **Size**: 899 bytes
- **Lines**: 32
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.575458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../core/resource';
import * as GraderModelsAPI from './grader-models';
import {
  GraderModels,
  LabelModelGrader,
  MultiGrader,
  PythonGrader,
  ScoreModelGrader,
  StringCheckGrader,
  TextSimilarityGrader,
} from './grader-models';

export class Graders extends APIResource {
  graderModels: GraderModelsAPI.GraderModels = new GraderModelsAPI.GraderModels(this._client);
}

Graders.GraderModels = GraderModels;

export declare namespace Graders {
  export {
    GraderModels as GraderModels,
    type LabelModelGrader as LabelModelGrader,
    type MultiGrader as MultiGrader,
    type PythonGrader as PythonGrader,
    type ScoreModelGrader as ScoreModelGrader,
    type StringCheckGrader as StringCheckGrader,
    type TextSimilarityGrader as TextSimilarityGrader,
  };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Classes

- **Graders**: Class defined at character position 359

### Types/Interfaces

- **LabelModelGrader**: Type/Interface defined at character position 622
- **MultiGrader**: Type/Interface defined at character position 669
- **PythonGrader**: Type/Interface defined at character position 706
- **ScoreModelGrader**: Type/Interface defined at character position 745
- **StringCheckGrader**: Type/Interface defined at character position 792
- **TextSimilarityGrader**: Type/Interface defined at character position 841

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../core/resource`
- `./grader-models`

## Notes

No specific performance or security notes detected.
