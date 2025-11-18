# worker.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/cloudflare-worker/src/worker.ts`
- **Size**: 3577 bytes
- **Lines**: 106
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.463456

## Original Source

```typescript
import { distance } from 'fastest-levenshtein';

/**
 * Welcome to Cloudflare Workers! This is your first worker.
 *
 * - Run `npm run dev` in your terminal to start a development server
 * - Open a browser tab at http://localhost:8787/ to see your worker in action
 * - Run `npm run deploy` to publish your worker
 *
 * Learn more at https://developers.cloudflare.com/workers/
 */

export interface Env {
	// Example binding to KV. Learn more at https://developers.cloudflare.com/workers/runtime-apis/kv/
	// MY_KV_NAMESPACE: KVNamespace;
	//
	// Example binding to Durable Object. Learn more at https://developers.cloudflare.com/workers/runtime-apis/durable-objects/
	// MY_DURABLE_OBJECT: DurableObjectNamespace;
	//
	// Example binding to R2. Learn more at https://developers.cloudflare.com/workers/runtime-apis/r2/
	// MY_BUCKET: R2Bucket;
	//
	// Example binding to a Service. Learn more at https://developers.cloudflare.com/workers/runtime-apis/service-bindings/
	// MY_SERVICE: Fetcher;
	//
	// Example binding to a Queue. Learn more at https://developers.cloudflare.com/queues/javascript-apis/
	// MY_QUEUE: Queue;

	OPENAI_API_KEY: string;
}

type Test = { description: string; handler: () => Promise<void> };

export default {
	async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
		const url = new URL(request.url);
		// start-server-and-test polls / to see if the server is up and running
		if (url.pathname === '/') return new Response();
		// then the test code requests /test
		if (url.pathname !== '/test') return new Response(null, { status: 404 });
		try {
			console.error('importing openai');
			const { default: OpenAI } = await import('openai');
			console.error('importing test cases');
			const { uploadWebApiTestCases } = await import('./uploadWebApiTestCases.js');
			console.error('creating client');
			const client = new OpenAI({ apiKey: env.OPENAI_API_KEY });
			console.error('created client');

			const tests: Test[] = [];
			function it(description: string, handler: () => Promise<void>) {
				tests.push({ description, handler });
			}
			function expectEqual(a: any, b: any) {
				if (!Object.is(a, b)) {
					throw new Error(`expected values to be equal: ${JSON.stringify({ a, b })}`);
				}
			}
			function expectSimilar(received: string, expected: string, maxDistance: number) {
				const receivedDistance = distance(received, expected);
				if (receivedDistance < maxDistance) {
					return;
				}

				const message = [
					`Received: ${JSON.stringify(received)}`,
					`Expected: ${JSON.stringify(expected)}`,
					`Max distance: ${maxDistance}`,
					`Received distance: ${receivedDistance}`,
				].join('\n');

				throw new Error(message);
			}

			uploadWebApiTestCases({
				client: client as any,
				it,
				expectEqual,
				expectSimilar,
			});

			let allPassed = true;
			const results = [];

			for (const { description, handler } of tests) {
				console.error('running', description);
				let result;
				try {
					result = await handler();
					console.error('passed ', description);
				} catch (error) {
					console.error('failed ', description, error);
					allPassed = false;
					result = error instanceof Error ? error.stack : String(error);
				}
				results.push(`${description}\n\n${String(result)}`);
			}

			return new Response(allPassed ? 'Passed!' : results.join('\n\n'));
		} catch (error) {
			console.error(error instanceof Error ? error.stack : String(error));
			return new Response(error instanceof Error ? error.stack : String(error), { status: 500 });
		}
	},
};

```

## High-Level Overview

/**
* Welcome to Cloudflare Workers! This is your first worker.
*
* - Run `npm run dev` in your terminal to start a development server
* - Open a browser tab at http://localhost:8787/ to see your worker in action
* - Run `npm run deploy` to publish your worker
*
* Learn more at https://developers.cloudflare.com/workers/
*/
// Example binding to KV. Learn more at https://developers.cloudflare.com/workers/runtime-apis/kv/
// MY_KV_NAMESPACE: KVNamespace;
//
// Example binding to Durable Object. Learn more at https://developers.cloudflare.com/workers/runtime-apis/durable-objects/
// MY_DURABLE_OBJECT: DurableObjectNamespace;
//
// Example binding to R2. Learn more at https://developers.cloudflare.com/workers/runtime-apis/r2/
// MY_BUCKET: R2Bucket;
//
// Example binding to a Service. Learn more at https://developers.cloudflare.com/workers/runtime-apis/service-bindings/
// MY_SERVICE: Fetcher;
//
// Example binding to a Queue. Learn more at https://developers.cloudflare.com/queues/javascript-apis/
// MY_QUEUE: Queue;

## Detailed Walkthrough

### Functions

- **it**: Function defined at character position 1991
- **expectEqual**: Function defined at character position 2106
- **expectSimilar**: Function defined at character position 2269

### Types/Interfaces

- **Env**: Type/Interface defined at character position 383
- **Test**: Type/Interface defined at character position 1153

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `fastest-levenshtein`

## Notes

⚡ **Performance**: File uses async/await patterns.
