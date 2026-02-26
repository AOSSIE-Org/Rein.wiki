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