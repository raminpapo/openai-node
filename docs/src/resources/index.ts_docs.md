# index.ts - Documentation

## File Metadata
- **Path**: `src/resources/index.ts`
- **Size**: 3775 bytes
- **Lines**: 136
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.576458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

export * from './chat/index';
export * from './shared';
export { Audio, type AudioModel, type AudioResponseFormat } from './audio/audio';
export {
  Batches,
  type Batch,
  type BatchError,
  type BatchRequestCounts,
  type BatchUsage,
  type BatchCreateParams,
  type BatchListParams,
  type BatchesPage,
} from './batches';
export { Beta } from './beta/beta';
export {
  Completions,
  type Completion,
  type CompletionChoice,
  type CompletionUsage,
  type CompletionCreateParams,
  type CompletionCreateParamsNonStreaming,
  type CompletionCreateParamsStreaming,
} from './completions';
export {
  Containers,
  type ContainerCreateResponse,
  type ContainerRetrieveResponse,
  type ContainerListResponse,
  type ContainerCreateParams,
  type ContainerListParams,
  type ContainerListResponsesPage,
} from './containers/containers';
export { Conversations } from './conversations/conversations';
export {
  Embeddings,
  type CreateEmbeddingResponse,
  type Embedding,
  type EmbeddingModel,
  type EmbeddingCreateParams,
} from './embeddings';
export {
  Evals,
  type EvalCustomDataSourceConfig,
  type EvalStoredCompletionsDataSourceConfig,
  type EvalCreateResponse,
  type EvalRetrieveResponse,
  type EvalUpdateResponse,
  type EvalListResponse,
  type EvalDeleteResponse,
  type EvalCreateParams,
  type EvalUpdateParams,
  type EvalListParams,
  type EvalListResponsesPage,
} from './evals/evals';
export {
  Files,
  type FileContent,
  type FileDeleted,
  type FileObject,
  type FilePurpose,
  type FileCreateParams,
  type FileListParams,
  type FileObjectsPage,
} from './files';
export { FineTuning } from './fine-tuning/fine-tuning';
export { Graders } from './graders/graders';
export {
  Images,
  type Image,
  type ImageEditCompletedEvent,
  type ImageEditPartialImageEvent,
  type ImageEditStreamEvent,
  type ImageGenCompletedEvent,
  type ImageGenPartialImageEvent,
  type ImageGenStreamEvent,
  type ImageModel,
  type ImagesResponse,
  type ImageCreateVariationParams,
  type ImageEditParams,
  type ImageEditParamsNonStreaming,
  type ImageEditParamsStreaming,
  type ImageGenerateParams,
  type ImageGenerateParamsNonStreaming,
  type ImageGenerateParamsStreaming,
} from './images';
export { Models, type Model, type ModelDeleted, type ModelsPage } from './models';
export {
  Moderations,
  type Moderation,
  type ModerationImageURLInput,
  type ModerationModel,
  type ModerationMultiModalInput,
  type ModerationTextInput,
  type ModerationCreateResponse,
  type ModerationCreateParams,
} from './moderations';
export { Realtime } from './realtime/realtime';
export { Responses } from './responses/responses';
export { Uploads, type Upload, type UploadCreateParams, type UploadCompleteParams } from './uploads/uploads';
export {
  VectorStores,
  type AutoFileChunkingStrategyParam,
  type FileChunkingStrategy,
  type FileChunkingStrategyParam,
  type OtherFileChunkingStrategyObject,
  type StaticFileChunkingStrategy,
  type StaticFileChunkingStrategyObject,
  type StaticFileChunkingStrategyObjectParam,
  type VectorStore,
  type VectorStoreDeleted,
  type VectorStoreSearchResponse,
  type VectorStoreCreateParams,
  type VectorStoreUpdateParams,
  type VectorStoreListParams,
  type VectorStoreSearchParams,
  type VectorStoresPage,
  type VectorStoreSearchResponsesPage,
} from './vector-stores/vector-stores';
export {
  Videos,
  type Video,
  type VideoCreateError,
  type VideoModel,
  type VideoSeconds,
  type VideoSize,
  type VideoDeleteResponse,
  type VideoCreateParams,
  type VideoListParams,
  type VideoDownloadContentParams,
  type VideoRemixParams,
  type VideosPage,
} from './videos';
export { Webhooks } from './webhooks';

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Types/Interfaces

- **AudioModel**: Type/Interface defined at character position 160
- **AudioResponseFormat**: Type/Interface defined at character position 177
- **Batch**: Type/Interface defined at character position 248
- **BatchError**: Type/Interface defined at character position 262
- **BatchRequestCounts**: Type/Interface defined at character position 281
- **BatchUsage**: Type/Interface defined at character position 308
- **BatchCreateParams**: Type/Interface defined at character position 327
- **BatchListParams**: Type/Interface defined at character position 353
- **BatchesPage**: Type/Interface defined at character position 377
- **Completion**: Type/Interface defined at character position 477
- **CompletionChoice**: Type/Interface defined at character position 496
- **CompletionUsage**: Type/Interface defined at character position 521
- **CompletionCreateParams**: Type/Interface defined at character position 545
- **CompletionCreateParamsNonStreaming**: Type/Interface defined at character position 576
- **CompletionCreateParamsStreaming**: Type/Interface defined at character position 619
- **ContainerCreateResponse**: Type/Interface defined at character position 706
- **ContainerRetrieveResponse**: Type/Interface defined at character position 738
- **ContainerListResponse**: Type/Interface defined at character position 772
- **ContainerCreateParams**: Type/Interface defined at character position 802
- **ContainerListParams**: Type/Interface defined at character position 832

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
