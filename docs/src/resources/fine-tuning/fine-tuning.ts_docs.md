# fine-tuning.ts - Documentation

## File Metadata
- **Path**: `src/resources/fine-tuning/fine-tuning.ts`
- **Size**: 2400 bytes
- **Lines**: 74
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.572458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../core/resource';
import * as MethodsAPI from './methods';
import {
  DpoHyperparameters,
  DpoMethod,
  Methods,
  ReinforcementHyperparameters,
  ReinforcementMethod,
  SupervisedHyperparameters,
  SupervisedMethod,
} from './methods';
import * as AlphaAPI from './alpha/alpha';
import { Alpha } from './alpha/alpha';
import * as CheckpointsAPI from './checkpoints/checkpoints';
import { Checkpoints } from './checkpoints/checkpoints';
import * as JobsAPI from './jobs/jobs';
import {
  FineTuningJob,
  FineTuningJobEvent,
  FineTuningJobEventsPage,
  FineTuningJobIntegration,
  FineTuningJobWandbIntegration,
  FineTuningJobWandbIntegrationObject,
  FineTuningJobsPage,
  JobCreateParams,
  JobListEventsParams,
  JobListParams,
  Jobs,
} from './jobs/jobs';

export class FineTuning extends APIResource {
  methods: MethodsAPI.Methods = new MethodsAPI.Methods(this._client);
  jobs: JobsAPI.Jobs = new JobsAPI.Jobs(this._client);
  checkpoints: CheckpointsAPI.Checkpoints = new CheckpointsAPI.Checkpoints(this._client);
  alpha: AlphaAPI.Alpha = new AlphaAPI.Alpha(this._client);
}

FineTuning.Methods = Methods;
FineTuning.Jobs = Jobs;
FineTuning.Checkpoints = Checkpoints;
FineTuning.Alpha = Alpha;

export declare namespace FineTuning {
  export {
    Methods as Methods,
    type DpoHyperparameters as DpoHyperparameters,
    type DpoMethod as DpoMethod,
    type ReinforcementHyperparameters as ReinforcementHyperparameters,
    type ReinforcementMethod as ReinforcementMethod,
    type SupervisedHyperparameters as SupervisedHyperparameters,
    type SupervisedMethod as SupervisedMethod,
  };

  export {
    Jobs as Jobs,
    type FineTuningJob as FineTuningJob,
    type FineTuningJobEvent as FineTuningJobEvent,
    type FineTuningJobWandbIntegration as FineTuningJobWandbIntegration,
    type FineTuningJobWandbIntegrationObject as FineTuningJobWandbIntegrationObject,
    type FineTuningJobIntegration as FineTuningJobIntegration,
    type FineTuningJobsPage as FineTuningJobsPage,
    type FineTuningJobEventsPage as FineTuningJobEventsPage,
    type JobCreateParams as JobCreateParams,
    type JobListParams as JobListParams,
    type JobListEventsParams as JobListEventsParams,
  };

  export { Checkpoints as Checkpoints };

  export { Alpha as Alpha };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Classes

- **FineTuning**: Class defined at character position 886

### Types/Interfaces

- **DpoHyperparameters**: Type/Interface defined at character position 1406
- **DpoMethod**: Type/Interface defined at character position 1457
- **ReinforcementHyperparameters**: Type/Interface defined at character position 1490
- **ReinforcementMethod**: Type/Interface defined at character position 1561
- **SupervisedHyperparameters**: Type/Interface defined at character position 1614
- **SupervisedMethod**: Type/Interface defined at character position 1679
- **FineTuningJob**: Type/Interface defined at character position 1761
- **FineTuningJobEvent**: Type/Interface defined at character position 1802
- **FineTuningJobWandbIntegration**: Type/Interface defined at character position 1853
- **FineTuningJobWandbIntegrationObject**: Type/Interface defined at character position 1926
- **FineTuningJobIntegration**: Type/Interface defined at character position 2011
- **FineTuningJobsPage**: Type/Interface defined at character position 2074
- **FineTuningJobEventsPage**: Type/Interface defined at character position 2125
- **JobCreateParams**: Type/Interface defined at character position 2186
- **JobListParams**: Type/Interface defined at character position 2231
- **JobListEventsParams**: Type/Interface defined at character position 2272

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../core/resource`
- `./methods`
- `./alpha/alpha`
- `./alpha/alpha`
- `./checkpoints/checkpoints`
- `./checkpoints/checkpoints`
- `./jobs/jobs`

## Notes

No specific performance or security notes detected.
