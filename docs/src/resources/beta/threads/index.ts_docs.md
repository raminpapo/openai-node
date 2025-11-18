# index.ts - Documentation

## File Metadata
- **Path**: `src/resources/beta/threads/index.ts`
- **Size**: 2061 bytes
- **Lines**: 78
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.556458

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

export {
  Messages,
  type Annotation,
  type AnnotationDelta,
  type FileCitationAnnotation,
  type FileCitationDeltaAnnotation,
  type FilePathAnnotation,
  type FilePathDeltaAnnotation,
  type ImageFile,
  type ImageFileContentBlock,
  type ImageFileDelta,
  type ImageFileDeltaBlock,
  type ImageURL,
  type ImageURLContentBlock,
  type ImageURLDelta,
  type ImageURLDeltaBlock,
  type Message,
  type MessageContent,
  type MessageContentDelta,
  type MessageContentPartParam,
  type MessageDeleted,
  type MessageDelta,
  type MessageDeltaEvent,
  type RefusalContentBlock,
  type RefusalDeltaBlock,
  type Text,
  type TextContentBlock,
  type TextContentBlockParam,
  type TextDelta,
  type TextDeltaBlock,
  type MessageCreateParams,
  type MessageRetrieveParams,
  type MessageUpdateParams,
  type MessageListParams,
  type MessageDeleteParams,
  type MessagesPage,
} from './messages';
export {
  Runs,
  type RequiredActionFunctionToolCall,
  type Run,
  type RunStatus,
  type RunCreateParams,
  type RunCreateParamsNonStreaming,
  type RunCreateParamsStreaming,
  type RunRetrieveParams,
  type RunUpdateParams,
  type RunListParams,
  type RunCancelParams,
  type RunSubmitToolOutputsParams,
  type RunSubmitToolOutputsParamsNonStreaming,
  type RunSubmitToolOutputsParamsStreaming,
  type RunsPage,
  type RunCreateAndPollParams,
  type RunCreateAndStreamParams,
  type RunStreamParams,
  type RunSubmitToolOutputsAndPollParams,
  type RunSubmitToolOutputsStreamParams,
} from './runs/index';
export {
  Threads,
  type AssistantResponseFormatOption,
  type AssistantToolChoice,
  type AssistantToolChoiceFunction,
  type AssistantToolChoiceOption,
  type Thread,
  type ThreadDeleted,
  type ThreadCreateParams,
  type ThreadUpdateParams,
  type ThreadCreateAndRunParams,
  type ThreadCreateAndRunParamsNonStreaming,
  type ThreadCreateAndRunParamsStreaming,
  type ThreadCreateAndRunPollParams,
  type ThreadCreateAndRunStreamParams,
} from './threads';

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Types/Interfaces

- **Annotation**: Type/Interface defined at character position 111
- **AnnotationDelta**: Type/Interface defined at character position 130
- **FileCitationAnnotation**: Type/Interface defined at character position 154
- **FileCitationDeltaAnnotation**: Type/Interface defined at character position 185
- **FilePathAnnotation**: Type/Interface defined at character position 221
- **FilePathDeltaAnnotation**: Type/Interface defined at character position 248
- **ImageFile**: Type/Interface defined at character position 280
- **ImageFileContentBlock**: Type/Interface defined at character position 298
- **ImageFileDelta**: Type/Interface defined at character position 328
- **ImageFileDeltaBlock**: Type/Interface defined at character position 351
- **ImageURL**: Type/Interface defined at character position 379
- **ImageURLContentBlock**: Type/Interface defined at character position 396
- **ImageURLDelta**: Type/Interface defined at character position 425
- **ImageURLDeltaBlock**: Type/Interface defined at character position 447
- **Message**: Type/Interface defined at character position 474
- **MessageContent**: Type/Interface defined at character position 490
- **MessageContentDelta**: Type/Interface defined at character position 513
- **MessageContentPartParam**: Type/Interface defined at character position 541
- **MessageDeleted**: Type/Interface defined at character position 573
- **MessageDelta**: Type/Interface defined at character position 596

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
