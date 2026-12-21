# @woven-ecs/canvas-store

## 3.0.1

### Patch Changes

- 5ae4e45: Apply component and singleton migrations to initialState snapshots when persistence is disabled.

## 3.0.0

### Major Changes

- c948a7d: Replace the websocket `token` option and `setToken()` methods with `getCredentials: () => Promise<WebsocketCredentials>`.

  Return `{ token, expiresAt? }`, where `expiresAt` is Unix seconds. The store fetches credentials before each connection, refreshes expiring credentials on an open socket, and retries failures with backoff. Throw `WebsocketCredentialError(message, retryAfterMs)` to specify a minimum retry delay. Call `disconnect()` explicitly to stop connection attempts; late credential responses and socket events cannot restart a disconnected connection.

  Migrate static tokens to `getCredentials: async () => ({ token })`. For expiring tokens, fetch fresh credentials in the callback and include `expiresAt` instead of calling `setToken()` from application timers. After an identity change, call `connect()` to request credentials again.

## 2.0.1

### Patch Changes

- 92ae45c: Stop dropping document writes that are sent but never acknowledged, and stop a lost write from corrupting the room.

  **`canvas-store`** — `inFlight` was the only record of writes that had left the client without an ack, and `connectWs()` cleared it on every reconnect. `flush()` has already drained those patches out of `documentSendBuffer`, and the `reconnect` frame carries `offlineBuffer`, not `inFlight` — so a socket that died mid-flight (a sleeping machine, a network blip, a server restart, an auth-driven reconnect) lost them silently, with no error on either side.

  The damage outlives the missing edit. The ECS adapter advances `prevState` optimistically at pull time, so after the loss it still believes the server holds the component: every later edit to it ships as a _partial_ diff against a key the server has never seen. Lose an entity's create this way and the entity is unrecoverable — the client can never be talked into re-sending a full record for it, and the loss only surfaces on the next reload, when the entity silently fails to come back.

  In-flight patches are now folded back into `offlineBuffer` on disconnect, which persists to IndexedDB and replays on the next connect. Document delivery is at-least-once; re-delivery is safe because field writes are last-writer-wins and buffer deltas address absolute indices (see `applyBufferDelta`), so applying one twice is idempotent.

  `flush()` now also clears the _persisted_ offline buffer when it drains it, not just the in-memory copy. `init()` reloads that buffer, so leaving it behind replayed those writes on every future session — tolerable when it only ever held offline edits, but not once it can hold a real create, which would resurrect entities deleted since.

  **`canvas-store-server`** — `applyPatch` no longer lets a partial field update bring a record into being. Landing on a missing or tombstoned key, a value without `_exists: true` is now dropped instead of becoming the whole record.

  Materializing it produced a record with no `_exists`, which no client can ever load: `push()` pass 1 only creates entities for `_exists: true` and routes everything else to a partial update that requires the entity to already be there. Such a row was invisible to every client yet counted as state on the server — present in `getSnapshot()`, shipped in `buildDiff`, written to storage. It also silently resurrected deleted entities as fragments holding only whatever fields happened to be in flight, which is reachable through ordinary concurrent editing: one client deletes a component while another, which has not applied that deletion yet, patches a single field on it.

  Only a full add creates a record now, so server and client agree on what exists. Note this path is shared with ephemeral state, whose first write after a session is removed already carries `_exists: true`.

## 1.4.1

### Patch Changes

- cdb14b7: Fix the first patch send being delayed when editing within the first second of page load. `WebsocketAdapter` gated its first flush on `performance.now() - lastSendTime >= sendInterval`, but `lastSendTime` started at `0` and `performance.now()` is relative to page/process start — so an edit made in the first second after load sat buffered until a later send. `lastSendTime` now starts at `-Infinity`, so the first push always flushes immediately; throttling resumes as before afterward.

## 1.4.0

### Minor Changes

- 392cf9d: Add a sync signal and graceful-shutdown persistence.

  - The server now sends a `synced` message right after delivering a client's initial state — even for an empty room — so clients can distinguish "still loading" from "genuinely empty". Older clients ignore the unknown message type.
  - `CanvasStore` exposes `isSynced` (latches `true` once the initial document is applied, immediately for local-only stores) and a `websocket.onSync` callback.
  - `Room.flush()` awaits a final write to storage, and `RoomManager.closeAll()` is now async — close sockets first, then flush every room in parallel. Await it from a SIGTERM/SIGINT handler so in-flight state survives a restart.

## 1.3.1

### Patch Changes

- fa42914: Fix documents sometimes loading blank after an interrupted or laggy initial sync.

  The websocket resume cursor (`lastTimestamp`) now advances when document patches are **applied** (in `pull()`), not when they're received, and it no longer advances on the ack of an ephemeral (cursor/presence) send. Previously either could push the persisted cursor ahead of the stored document, so a reload or reconnect mid-load would request an empty diff from the server and never recover the document.

  Ephemeral state now travels without a timestamp: `PatchBroadcast.timestamp` is present only alongside `documentPatches`, so ephemeral changes can never be mistaken for document progress.

## 1.3.0

### Minor Changes

- c1c711d: Add server-rollback recovery so clients can heal a server that restarts from a stale (throttled) snapshot and loses acked ops.

  - Server (`Room`): on reconnect, if a client reports a higher `lastTimestamp` than the server holds, it sends a `resync` request; the client replies with a normal patch through the usual apply/broadcast path.
  - Client (`WebsocketAdapter`): mirrors the server's per-field timestamp map and its own document state, and answers `resync` with a precise reverse diff (only fields newer than the server's cutoff, plus any unconfirmed local edits). The timestamp map is persisted, so healing also works across a page reload.
  - `PersistenceAdapter` now retains tombstones instead of hard-deleting, so windowed deletions are re-asserted across a reload instead of being resurrected.
  - `FileStorage` writes are now crash-safe (temp file + atomic rename) and serialized, so a mid-write crash can't truncate the snapshot and concurrent saves can't race.

  The protocol change is additive (`resync`); older clients simply ignore it.

## 1.2.0

### Minor Changes

- 3efcc67: Add `seedRoom` and `readPersistedDocument` for one-shot seeding of a server room from a local/offline document — e.g. adopting an anonymous, IndexedDB-only draft into a server-backed room on sign-in. `seedRoom` connects, sends the document as a single `patch`, and resolves once the server acks it; `readPersistedDocument` reads the persisted document for an id without standing up a `CanvasStore`.

## 1.1.2

### Patch Changes

- 5757600: Serialize `PersistenceAdapter` writes so concurrent persists can't drop a buffer delta

  `push()` fired `persistMutations()` fire-and-forget, and each call did an async read-modify-write per key (`get` → materialize buffer deltas → `put`). Under rapid mutations — e.g. dragging a brush or nudge tool, which persists on every pointer move — two calls overlapped: both read the same stored base before either wrote back, and the second `put` clobbered the first, silently dropping a buffer delta.

  Because deltas are encoded against the ECS adapter's advancing `prevState`, a dropped delta left the stored base behind the delta baseline. The next `applyBufferDelta` then zero-filled the indices the lost delta had grown into and never restored them, persisting stray `0` values (e.g. a pen stroke springing a vertex at the world origin) that only surfaced on reload.

  `push()` now chains each `persistMutations` on a `writeChain` promise, so the get → materialize → put sequence stays atomic and in order.

## 1.1.1

### Patch Changes

- d668bfe: Fix refs to same-tick entities serializing as `null` in `EcsAdapter.pull`

  When a synced ref field (e.g. a block's `layerId`) pointed at an entity created later in the **same tick**, the outbound patch serialized the ref as `null` — the target wasn't in the `entityId → stableId` map yet, since the map was built incrementally in event order. A follow-up partial diff for that ref then overwrote the full create-patch, so the component was never persisted/synced (it reappeared missing on reload).

  `pull()` now resolves refs in two passes: pass 1 registers a stable id for every synced entity touched in the batch, then pass 2 builds patches with ref translation as an order-independent pure map lookup. As a side effect the per-event `Synced` read in the main loop is gone (the stable id comes from the pass-1 map), so refs serialize correctly regardless of creation order with fewer ECS reads overall.

## 1.1.0

### Minor Changes

- e796270: Sync `field.buffer` components as sparse deltas instead of resending the whole array.

  Buffer fields (e.g. pen-stroke point arrays) now sync only their changed runs over the websocket — appends and tail edits ship a compact `{ __buf, len, runs }` delta rather than the full array on every change, turning per-stroke traffic from roughly O(N²) to O(N). Patches buffered between sends are also coalesced into a single merged patch.

  Deltas are a transport optimization only: server room state, IndexedDB persistence, and undo history all materialize them back into full arrays, so snapshots, reconnects, and existing persisted documents are unaffected (no data migration needed).

  This bumps the wire protocol (`PROTOCOL_VERSION` 1 → 2). A v2 client and a v1 server (or vice versa) are **not** interoperable — the version handshake disconnects mismatched peers — so upgrade and deploy `@woven-ecs/canvas-store` and `@woven-ecs/canvas-store-server` together. The two packages are now `linked` so their versions stay in lockstep.
