# proxy.ts - Documentation

## File Metadata
- **Path**: `ecosystem-tests/proxy.ts`
- **Size**: 707 bytes
- **Lines**: 28
- **Extension**: `.ts`
- **Last Modified**: 2025-11-18T22:38:18.490457

## Original Source

```typescript
import { createServer } from 'http';
import { connect } from 'net';

async function startProxy() {
  const proxy = createServer((_req, res) => {
    res.end();
  });

  proxy.on('connect', (req, clientSocket, head) => {
    const serverSocket = connect(443, 'api.openai.com', () => {
      clientSocket.write(
        'HTTP/1.1 200 Connection Established\r\n' + 'Proxy-agent: Node.js-Proxy\r\n' + '\r\n',
      );
      serverSocket.write(head);
      serverSocket.pipe(clientSocket);
      clientSocket.pipe(serverSocket);
    });
  });

  await new Promise<void>((resolve) => proxy.listen(0, '127.0.0.1', resolve));

  console.log(proxy.address()!.toString());

  return () => {
    proxy.close();
  };
}

```

## High-Level Overview

This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library.

## Detailed Walkthrough

### Functions

- **startProxy**: Function defined at character position 69

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `http`
- `net`

## Notes

⚡ **Performance**: File uses async/await patterns.
