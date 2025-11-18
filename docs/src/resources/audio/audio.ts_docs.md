# audio.ts - Documentation

## File Metadata
- **Path**: `src/resources/audio/audio.ts`
- **Size**: 3526 bytes
- **Lines**: 91
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.547457

## Original Source

```typescript
// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

import { APIResource } from '../../core/resource';
import * as SpeechAPI from './speech';
import { Speech, SpeechCreateParams, SpeechModel } from './speech';
import * as TranscriptionsAPI from './transcriptions';
import {
  Transcription,
  TranscriptionCreateParams,
  TranscriptionCreateParamsNonStreaming,
  TranscriptionCreateParamsStreaming,
  TranscriptionCreateResponse,
  TranscriptionDiarized,
  TranscriptionDiarizedSegment,
  TranscriptionInclude,
  TranscriptionSegment,
  TranscriptionStreamEvent,
  TranscriptionTextDeltaEvent,
  TranscriptionTextDoneEvent,
  TranscriptionTextSegmentEvent,
  TranscriptionVerbose,
  TranscriptionWord,
  Transcriptions,
} from './transcriptions';
import * as TranslationsAPI from './translations';
import {
  Translation,
  TranslationCreateParams,
  TranslationCreateResponse,
  TranslationVerbose,
  Translations,
} from './translations';

export class Audio extends APIResource {
  transcriptions: TranscriptionsAPI.Transcriptions = new TranscriptionsAPI.Transcriptions(this._client);
  translations: TranslationsAPI.Translations = new TranslationsAPI.Translations(this._client);
  speech: SpeechAPI.Speech = new SpeechAPI.Speech(this._client);
}

export type AudioModel =
  | 'whisper-1'
  | 'gpt-4o-transcribe'
  | 'gpt-4o-mini-transcribe'
  | 'gpt-4o-transcribe-diarize';

/**
 * The format of the output, in one of these options: `json`, `text`, `srt`,
 * `verbose_json`, `vtt`, or `diarized_json`. For `gpt-4o-transcribe` and
 * `gpt-4o-mini-transcribe`, the only supported format is `json`. For
 * `gpt-4o-transcribe-diarize`, the supported formats are `json`, `text`, and
 * `diarized_json`, with `diarized_json` required to receive speaker annotations.
 */
export type AudioResponseFormat = 'json' | 'text' | 'srt' | 'verbose_json' | 'vtt' | 'diarized_json';

Audio.Transcriptions = Transcriptions;
Audio.Translations = Translations;
Audio.Speech = Speech;

export declare namespace Audio {
  export { type AudioModel as AudioModel, type AudioResponseFormat as AudioResponseFormat };

  export {
    Transcriptions as Transcriptions,
    type Transcription as Transcription,
    type TranscriptionDiarized as TranscriptionDiarized,
    type TranscriptionDiarizedSegment as TranscriptionDiarizedSegment,
    type TranscriptionInclude as TranscriptionInclude,
    type TranscriptionSegment as TranscriptionSegment,
    type TranscriptionStreamEvent as TranscriptionStreamEvent,
    type TranscriptionTextDeltaEvent as TranscriptionTextDeltaEvent,
    type TranscriptionTextDoneEvent as TranscriptionTextDoneEvent,
    type TranscriptionTextSegmentEvent as TranscriptionTextSegmentEvent,
    type TranscriptionVerbose as TranscriptionVerbose,
    type TranscriptionWord as TranscriptionWord,
    type TranscriptionCreateResponse as TranscriptionCreateResponse,
    type TranscriptionCreateParams as TranscriptionCreateParams,
    type TranscriptionCreateParamsNonStreaming as TranscriptionCreateParamsNonStreaming,
    type TranscriptionCreateParamsStreaming as TranscriptionCreateParamsStreaming,
  };

  export {
    Translations as Translations,
    type Translation as Translation,
    type TranslationVerbose as TranslationVerbose,
    type TranslationCreateResponse as TranslationCreateResponse,
    type TranslationCreateParams as TranslationCreateParams,
  };

  export { Speech as Speech, type SpeechModel as SpeechModel, type SpeechCreateParams as SpeechCreateParams };
}

```

## High-Level Overview

// File generated from our OpenAPI spec by Stainless. See CONTRIBUTING.md for details.

## Detailed Walkthrough


### Classes

- **Audio**: Class defined at character position 978

### Types/Interfaces

- **AudioModel**: Type/Interface defined at character position 1287
- **AudioResponseFormat**: Type/Interface defined at character position 1804
- **AudioModel**: Type/Interface defined at character position 2049
- **AudioResponseFormat**: Type/Interface defined at character position 2080
- **Transcription**: Type/Interface defined at character position 2185
- **TranscriptionDiarized**: Type/Interface defined at character position 2226
- **TranscriptionDiarizedSegment**: Type/Interface defined at character position 2283
- **TranscriptionInclude**: Type/Interface defined at character position 2354
- **TranscriptionSegment**: Type/Interface defined at character position 2409
- **TranscriptionStreamEvent**: Type/Interface defined at character position 2464
- **TranscriptionTextDeltaEvent**: Type/Interface defined at character position 2527
- **TranscriptionTextDoneEvent**: Type/Interface defined at character position 2596
- **TranscriptionTextSegmentEvent**: Type/Interface defined at character position 2663
- **TranscriptionVerbose**: Type/Interface defined at character position 2736
- **TranscriptionWord**: Type/Interface defined at character position 2791
- **TranscriptionCreateResponse**: Type/Interface defined at character position 2840
- **TranscriptionCreateParams**: Type/Interface defined at character position 2909
- **TranscriptionCreateParamsNonStreaming**: Type/Interface defined at character position 2974
- **TranscriptionCreateParamsStreaming**: Type/Interface defined at character position 3063
- **Translation**: Type/Interface defined at character position 3197

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../core/resource`
- `./speech`
- `./speech`
- `./transcriptions`
- `./translations`

## Notes

No specific performance or security notes detected.
