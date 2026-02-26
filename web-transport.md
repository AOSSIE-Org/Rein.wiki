# Issue: Upgrade from WebSocket to WebTransport

## Why

[WebTransport](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) (QUIC/HTTP3) provides:
- **Unreliable datagrams** — ideal for `move`/`scroll` where stale packets can be dropped
- Lower head-of-line blocking than TCP
- Built-in multiplexing

Browser support: Chrome 97+, Edge 97+, Safari 17+.

---

## What Changes

### Client (`useRemoteConnection.ts`)

Replace `WebSocket` with `WebTransport`. Send `move`/`scroll` as **unreliable datagrams**; send `click`/`key`/`text`/`combo` over a **reliable unidirectional stream** (guaranteed delivery).

```ts
const transport = new WebTransport(`https://${host}/webtransport?token=${token}`)
await transport.ready

// Unreliable — fire-and-forget for move/scroll
const writer = transport.datagrams.writable.getWriter()
writer.write(encodeMove(dx, dy))

// Reliable — for clicks, keys, text
const stream = await transport.createUnidirectionalStream()
const streamWriter = stream.getWriter()
streamWriter.write(encodeKey(key))
```

### Server (`websocket.ts` or new `webtransport.ts`)

Add an HTTP/3-capable server or proxy. Node.js does not natively support HTTP/3 yet. Options:

| Option | Notes |
|---|---|
| **Caddy** as reverse proxy | Simplest — forward QUIC → existing Vite dev server |
| **`@fails-components/h3`** npm package | Node.js HTTP/3 server, experimental |
| **`node-quic`** | Low-level, more control |

The server reads datagrams for `move`/`scroll` and streams for other input types, then passes to the existing `InputHandler` unchanged.

---

## What Stays the Same

- `InputHandler.ts` — no changes needed
- `useTrackpadGesture.ts` — no changes needed
- Auth token flow — pass token as query param on the WebTransport URL

---

## Scope

| File | Change |
|---|---|
| `src/hooks/useRemoteConnection.ts` | Replace `WebSocket` with `WebTransport` API |
| `src/server/websocket.ts` | Keep for fallback or replace with WebTransport handler |
| `package.json` | Add HTTP/3 server dependency |
| `vite.config` / server config | Configure HTTPS (required for WebTransport) |

> **Note:** WebTransport requires HTTPS. The dev server must run with TLS (self-signed cert is fine for LAN).

---

## Fallback

Keep the existing WebSocket path as a fallback for browsers that don't support WebTransport. `useRemoteConnection` can detect support and choose:

```ts
if ('WebTransport' in window) {
  // use WebTransport
} else {
  // fall back to WebSocket
}
```
