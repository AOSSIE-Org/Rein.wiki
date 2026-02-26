# Issue: Latency Improvements

Low-complexity fixes ordered by impact.

---

### 1. Remove `logger.info` on every message

**File:** `src/server/websocket.ts:124`

```ts
logger.info(`Received message (${raw.length} bytes)`)  // disk write on every event
```

Delete this line. `move` events fire at 60fps — this is 60 disk writes/sec on the hot path.

---

### 2. Remove `console.log/error` overrides

**File:** `src/utils/logger.ts:61-67`

`console.log` and `console.error` are monkey-patched to write to disk via Winston. `InputHandler.ts` calls `console.log` on every keypress and `console.log` inside key/combo handling.

Delete the two override blocks in `logger.ts` and remove the debug `console.log` calls in `InputHandler.ts`.

---

### 3. Cache mouse position — remove `getPosition()` per move

**File:** `src/server/InputHandler.ts:107`

```ts
const currentPos = await mouse.getPosition()  // async OS call on every move
```

This adds a full native round-trip before each cursor move. Cache the last known position in a class field and update it locally:

```ts
private cachedPos = new Point(0, 0)
private posInit = false

// In move case:
if (!this.posInit) {
  this.cachedPos = await mouse.getPosition()
  this.posInit = true
}
const next = new Point(Math.round(this.cachedPos.x + msg.dx), Math.round(this.cachedPos.y + msg.dy))
this.cachedPos = next
await mouse.setPosition(next)
```

---

### 4. Reduce `DUPLICATE_WINDOW_MS` from 100 → 10

**File:** `src/server/websocket.ts:109`

```ts
const DUPLICATE_WINDOW_MS = 100
```

100ms dedup means slow swipes with the same `dx`/`dy` are silently dropped, capping responsiveness to 10fps for those events. Change to `10`.

---

### 5. Throttle `touchToken` to once per second

**File:** `src/server/websocket.ts:134`

`touchToken` runs a `crypto.timingSafeEqual` comparison on every input event. The token `lastUsed` timestamp only needs to update at minute-level granularity (for 10-day expiry). Throttle to once per second per connection:

```ts
let lastTokenTouch = 0
// in message handler:
const now = Date.now()
if (token && now - lastTokenTouch > 1000) {
  lastTokenTouch = now
  touchToken(token)
}
```

---

### Summary

| # | File | Change | Complexity |
|---|---|---|---|
| 1 | `websocket.ts:124` | Delete 1 log line | Trivial |
| 2 | `logger.ts:61-67`, `InputHandler.ts` | Remove console overrides + debug logs | Trivial |
| 3 | `InputHandler.ts:107` | Cache mouse position | Easy |
| 4 | `websocket.ts:109` | `100` → `10` | Trivial |
| 5 | `websocket.ts:134` | Throttle `touchToken` | Easy |
