# Core Concept: Connection & Auth

[中文](核心概念：连接与认证) | **English**

`ImClient` owns the full lifecycle of the TCP long connection: connecting, first-packet auth, read-thread framing, heartbeat driving, exponential-backoff reconnect, and device-takeover handling. `GimImService` is its public wrapper.

## Connection State Machine ImConnectionState

```
DISCONNECTED ──connect()──▶ CONNECTING ──TCP up──▶ CONNECTED ──BIND_RESP(code=0)──▶ AUTHENTICATED
      ▲                            │                        │                            │
      └──── max reconnect ─────────┴──── heartbeat timeout/disconnect ──▶ RECONNECTING ─┘
        attempts reached
```

| State | Meaning |
|------|------|
| `DISCONNECTED` | Not connected (explicit disconnect or max reconnect attempts reached) |
| `CONNECTING` | TCP connection in progress |
| `CONNECTED` | TCP established, not yet authenticated |
| `AUTHENTICATED` | Bind succeeded (auth passed) — send/receive allowed |
| `RECONNECTING` | Auto-reconnecting after a disconnect |

State changes are delivered both through the `ImClient.onStateChanged` callback and aggregated into `GimImService.connectionState: StateFlow<ImConnectionState>`.

## First-Packet Auth Flow

```kotlin
service.connect(ImConfig(host, port, userId, token, device, deviceId))
```

1. `connect()` saves credentials, resets counters/flags, increments `connectGeneration`, then runs `doConnect()` on `Dispatchers.IO`.
2. TCP established (`CONNECT_TIMEOUT_MS = 10s`), state becomes `CONNECTED`, read thread starts.
3. A `BindRequest` is sent immediately (`cmd=BIND_REQ`, carrying userId/token/device/deviceId).
4. The server replies with `BindResponse`:
   - `code == 0`: record `serverId`, state becomes `AUTHENTICATED`, start `HeartbeatManager`.
   - Otherwise: `onBindFailed(code, message)` fires, state returns to `DISCONNECTED`.

> `deviceId` is a **client-persisted UUID**; the server uses it to tell "same-device reconnect" apart from "other-device takeover".

## Read Thread & Framing

The read thread `ImClient-ReadThread` (daemon) continuously calls `inputStream.read`:

- Bytes from each read are appended to a buffer; `FrameCodec.decode` is looped to extract all complete frames.
- An incomplete remainder is kept until the next read (handling TCP coalescing/splitting).
- Each frame is decoded by `PacketCodec.decode` into a `Packet`, then handed to `handlePacket`.
- On EOF or exception — when not `disposed` and the `generation` matches — `handleDisconnect()` fires.

`handlePacket` internally processes `BIND_RESP`/`KICK_NOTIFY`/`HEARTBEAT_RESP`; all other `Packet`s pass through to `onPacket`.

## Heartbeat

After authentication, `ImClient` creates and starts `HeartbeatManager` (details in [Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)). When `HEARTBEAT_RESP` arrives, `heartbeatManager.onHeartbeatResponse()` resets the timeout window. A heartbeat timeout closes the socket and triggers reconnect.

## Auto-Reconnect (Exponential Backoff)

`handleDisconnect()` calls `scheduleReconnect(generation)` when not `disposed` and not `kicked`:

```kotlin
delay = min(reconnectBaseDelayMs * 2^attempts, reconnectMaxDelayMs)   // foreground
delay = 5 * 60 * 1000L                                                // background (battery saving)
```

- `maxReconnectAttempts == null` means unlimited reconnects.
- Before each reconnect `reconnectAttempts++` and `PacketCodec.resetSequence()`.
- After a successful reconnect `attempts` resets to zero.

**Concurrency protection**: `reconnectScheduled` ensures only one queued reconnect at a time (preventing multiple connections from triggering the server's same-device kick and forming a reconnect storm); the `connecting` mutex ensures only one connection attempt at a time; `connectGeneration` keeps stale disconnect/read-thread exits from harming a new connection.

## Takeover & Kick

When the server sends `KICK_NOTIFY` (e.g. same device-type mutual kick), `handleKickNotify`:

1. Sets `kicked = true`, stops the heartbeat.
2. Fires `onKicked(code, message)` (propagated to `ImEventListener.onKicked`).
3. Closes the socket, state becomes `DISCONNECTED`.

Auto-reconnect is disabled after a kick; the user can explicitly call `reconnectIfNeeded()` (which resets `kicked`) to try again — the server decides acceptance based on token verification.

## Background & Foreground

```kotlin
service.pauseForBackground()          // onStop: set backgrounded, reconnect switches to the 5-min low frequency
lifecycleScope.launch {
    service.reconnectIfNeeded()       // onStart: if disconnected, probe and reconnect immediately
}
```

## Explicit Disconnect & Release

```kotlin
service.disconnect()   // suspend: stop heartbeat, reset sequence, interrupt read thread, close socket, state → DISCONNECTED
service.dispose()      // release client and listener list (when the page is fully destroyed)
```

## Related Docs

- [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
- [Config Reference: ImConfig](Configuration-Reference-ImConfig)
- [Android Integration & Lifecycle](Android-Integration-and-Lifecycle)

---

Previous: [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec) · Next: [Core Concept: Event Listening & Messaging](Core-Concept-Event-Listener-and-Messaging)
