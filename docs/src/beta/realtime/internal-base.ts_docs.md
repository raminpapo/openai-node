# internal-base.ts - Documentation

## File Metadata
- **Path**: `src/beta/realtime/internal-base.ts`
- **Size**: 2904 bytes
- **Lines**: 94
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.528457

## Original Source

```typescript
import { RealtimeClientEvent, RealtimeServerEvent, ErrorEvent } from '../../resources/beta/realtime/realtime';
import { EventEmitter } from '../../lib/EventEmitter';
import { OpenAIError } from '../../error';
import OpenAI, { AzureOpenAI } from '../../index';

export class OpenAIRealtimeError extends OpenAIError {
  /**
   * The error data that the API sent back in an `error` event.
   */
  error?: ErrorEvent.Error | undefined;

  /**
   * The unique ID of the server event.
   */
  event_id?: string | undefined;

  constructor(message: string, event: ErrorEvent | null) {
    super(message);

    this.error = event?.error;
    this.event_id = event?.event_id;
  }
}

type Simplify<T> = { [KeyType in keyof T]: T[KeyType] } & {};

type RealtimeEvents = Simplify<
  {
    event: (event: RealtimeServerEvent) => void;
    error: (error: OpenAIRealtimeError) => void;
  } & {
    [EventType in Exclude<RealtimeServerEvent['type'], 'error'>]: (
      event: Extract<RealtimeServerEvent, { type: EventType }>,
    ) => unknown;
  }
>;

export abstract class OpenAIRealtimeEmitter extends EventEmitter<RealtimeEvents> {
  /**
   * Send an event to the API.
   */
  abstract send(event: RealtimeClientEvent): void;

  /**
   * Close the websocket connection.
   */
  abstract close(props?: { code: number; reason: string }): void;

  protected _onError(event: null, message: string, cause: any): void;
  protected _onError(event: ErrorEvent, message?: string | undefined): void;
  protected _onError(event: ErrorEvent | null, message?: string | undefined, cause?: any): void {
    message =
      event?.error ?
        `${event.error.message} code=${event.error.code} param=${event.error.param} type=${event.error.type} event_id=${event.error.event_id}`
      : message ?? 'unknown error';

    if (!this._hasListener('error')) {
      const error = new OpenAIRealtimeError(
        message +
          `\n\nTo resolve these unhandled rejection errors you should bind an \`error\` callback, e.g. \`rt.on('error', (error) => ...)\` `,
        event,
      );
      // @ts-ignore
      error.cause = cause;
      Promise.reject(error);
      return;
    }

    const error = new OpenAIRealtimeError(message, event);
    // @ts-ignore
    error.cause = cause;

    this._emit('error', error);
  }
}

export function isAzure(client: Pick<OpenAI, 'apiKey' | 'baseURL'>): client is AzureOpenAI {
  return client instanceof AzureOpenAI;
}

export function buildRealtimeURL(client: Pick<OpenAI, 'apiKey' | 'baseURL'>, model: string): URL {
  const path = '/realtime';
  const baseURL = client.baseURL;
  const url = new URL(baseURL + (baseURL.endsWith('/') ? path.slice(1) : path));
  url.protocol = 'wss';
  if (isAzure(client)) {
    url.searchParams.set('api-version', client.apiVersion);
    url.searchParams.set('deployment', model);
  } else {
    url.searchParams.set('model', model);
  }
  return url;
}

```

## High-Level Overview

/**
* The error data that the API sent back in an `error` event.
*/

## Detailed Walkthrough

### Functions

- **isAzure**: Function defined at character position 2297
- **buildRealtimeURL**: Function defined at character position 2433

### Classes

- **OpenAIRealtimeError**: Class defined at character position 261
- **OpenAIRealtimeEmitter**: Class defined at character position 1053

### Types/Interfaces

- **Simplify**: Type/Interface defined at character position 674
- **RealtimeEvents**: Type/Interface defined at character position 737

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `../../resources/beta/realtime/realtime`
- `../../lib/EventEmitter`
- `../../error`
- `../../index`

## Notes

No specific performance or security notes detected.
