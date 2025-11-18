# responses.test.ts - Documentation

## File Metadata
- **Path**: `tests/responses.test.ts`
- **Size**: 4502 bytes
- **Lines**: 138
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.607458

## Original Source

```typescript
import { APIPromise } from 'openai/api-promise';
import OpenAI from 'openai/index';
import { compareType } from './utils/typing';

const client = new OpenAI({ apiKey: 'example-api-key' });

describe('request id', () => {
  test('types', () => {
    compareType<Awaited<APIPromise<string>>, string>(true);
    compareType<Awaited<APIPromise<number>>, number>(true);
    compareType<Awaited<APIPromise<null>>, null>(true);
    compareType<Awaited<APIPromise<void>>, void>(true);
    compareType<Awaited<APIPromise<Response>>, Response>(true);
    compareType<Awaited<APIPromise<Response>>, Response>(true);
    compareType<Awaited<APIPromise<{ foo: string }>>, { foo: string } & { _request_id?: string | null }>(
      true,
    );
    compareType<Awaited<APIPromise<Array<{ foo: string }>>>, Array<{ foo: string }>>(true);
  });

  test('withResponse', async () => {
    const client = new OpenAI({
      apiKey: 'dummy',
      fetch: async () =>
        new Response(JSON.stringify({ id: 'bar' }), {
          headers: { 'x-request-id': 'req_id_xxx', 'content-type': 'application/json' },
        }),
    });

    const {
      data: completion,
      response,
      request_id,
    } = await client.chat.completions.create({ messages: [], model: 'gpt-4' }).withResponse();

    expect(request_id).toBe('req_id_xxx');
    expect(response.headers.get('x-request-id')).toBe('req_id_xxx');
    expect(completion.id).toBe('bar');
    expect(JSON.stringify(completion)).toBe('{"id":"bar"}');
  });

  test('object response', async () => {
    const client = new OpenAI({
      apiKey: 'dummy',
      fetch: async () =>
        new Response(JSON.stringify({ id: 'bar' }), {
          headers: { 'x-request-id': 'req_id_xxx', 'content-type': 'application/json' },
        }),
    });

    const rsp = await client.chat.completions.create({ messages: [], model: 'gpt-4' });
    expect(rsp.id).toBe('bar');
    expect(rsp._request_id).toBe('req_id_xxx');
    expect(JSON.stringify(rsp)).toBe('{"id":"bar"}');
  });

  test('envelope response', async () => {
    const promise = new APIPromise<{ data: { foo: string } }>(
      client,
      (async () => {
        return {
          response: new Response(JSON.stringify({ data: { foo: 'bar' } }), {
            headers: { 'x-request-id': 'req_id_xxx', 'content-type': 'application/json' },
          }),
          controller: {} as any,
          options: {} as any,
          requestLogID: 'log_...',
          retryOfRequestLogID: undefined,
          startTime: Date.now(),
        };
      })(),
    )._thenUnwrap((d) => d.data);

    const rsp = await promise;
    expect(rsp.foo).toBe('bar');
    expect(rsp._request_id).toBe('req_id_xxx');
  });

  test('page response', async () => {
    const client = new OpenAI({
      apiKey: 'dummy',
      fetch: async () =>
        new Response(JSON.stringify({ data: [{ foo: 'bar' }] }), {
          headers: { 'x-request-id': 'req_id_xxx', 'content-type': 'application/json' },
        }),
    });

    const page = await client.fineTuning.jobs.list();
    expect(page.data).toMatchObject([{ foo: 'bar' }]);
    expect((page as any)._request_id).toBeUndefined();
  });

  test('array response', async () => {
    const promise = new APIPromise<Array<{ foo: string }>>(
      client,
      (async () => {
        return {
          response: new Response(JSON.stringify([{ foo: 'bar' }]), {
            headers: { 'x-request-id': 'req_id_xxx', 'content-type': 'application/json' },
          }),
          controller: {} as any,
          options: {} as any,
          requestLogID: 'log_...',
          retryOfRequestLogID: undefined,
          startTime: Date.now(),
        };
      })(),
    );

    const rsp = await promise;
    expect(rsp.length).toBe(1);
    expect(rsp[0]).toMatchObject({ foo: 'bar' });
    expect((rsp as any)._request_id).toBeUndefined();
  });

  test('string response', async () => {
    const promise = new APIPromise<string>(
      client,
      (async () => {
        return {
          response: new Response('hello world', {
            headers: { 'x-request-id': 'req_id_xxx', 'content-type': 'application/text' },
          }),
          controller: {} as any,
          options: {} as any,
          requestLogID: 'log_...',
          retryOfRequestLogID: undefined,
          startTime: Date.now(),
        };
      })(),
    );

    const result = await promise;
    expect(result).toBe('hello world');
    expect((result as any)._request_id).toBeUndefined();
  });
});

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `openai/api-promise`
- `openai/index`
- `./utils/typing`

## Notes

⚡ **Performance**: File uses async/await patterns.
