# Messaging: Heartbeat & Auto-Reconnect

[中文](消息能力：心跳与自动重连) | **English**

Long-connection reliability rests on three parts: **heartbeat keep-alive**, **timeout probing**, and **exponential-backoff auto-reconnect**, plus **foreground/background battery-saving** handling tailored for mobile. The core implementation lives in `HeartbeatManager` and `ImClient`.

## HeartbeatManager

After authentication (`AUTHENTICATED`), `ImClient` creates and starts a `HeartbeatManager`:

```kotlin
HeartbeatManager(
    intervalMs = heartbeatIntervalMs,   // heartbeat interval, default 15s
    timeoutMs  = heartbeatTimeoutMs,    // response timeout, default 20s
    onSend = { packet -> send(packet) },// sends HEARTBEAT_REQ
    onTimeout = { onHeartbeatTimeout() },// timeout -> close socket -> trigger reconnect
)
```

### Why a single thread + wait/notify instead of Timer

`java.util.Timer.cancel()` cannot cancel a `TimerTask` that the Timer thread has already dequeued and is about to run, which lets an old timer "come back to life" and multiple timeout timers coexist — ultimately firing a false heartbeat timeout and disconnecting.

`HeartbeatManager` uses a **single daemon thread** that serially runs "send -> wait for response (`lock.wait(timeoutMs)`) -> sleep until the next scheduled tick", guaranteeing that only one "awaiting-response" window exists at any moment, so an old timer can never misfire.

```
loop (single thread):
  synchronized(lock) {
    respReceived = false
    onSend(HeartbeatReq)
    lock.wait(timeoutMs)         // woken by notify on response, or returns on timeout
    ok = respReceived
  }
  if (!ok) onTimeout(); break     // timeout -> disconnect & reconnect
  sleep(interval - elapsed)       // keep a fixed heartbeat interval
```

When `HEARTBEAT_RESP` arrives, `ImClient` calls `heartbeatManager.onHeartbeatResponse()`: it sets `respReceived = true` and calls `notifyAll()` to wake the heartbeat thread, resetting the timeout window.

## Aligning the Interval with the Server Timeout

The heartbeat interval must be **≤ half of the server's read-idle timeout**, leaving room for network jitter. The defaults (15s heartbeat / 20s timeout) suit common server configurations; adjust `ImConfig.heartbeatIntervalMs` / `heartbeatTimeoutMs` to match the server's `IdleStateHandler`.

## Timeout & Disconnect

On heartbeat timeout, `onHeartbeatTimeout()` stops the heartbeat, closes the socket, and calls `handleDisconnect()` to enter the reconnect flow. When the read thread hits EOF or an exception, it likewise triggers `handleDisconnect()`.

## Auto-Reconnect: Exponential Backoff

`scheduleReconnect(generation)` computes the next reconnect delay:

```kotlin
val delay = (reconnectBaseDelayMs * 2.0.pow(attempts)).coerceAtMost(reconnectMaxDelayMs)
```

| Parameter | Default | Description |
|------|------|------|
| `reconnectBaseDelayMs` | 2000 | Base interval; the n-th backoff = base × 2^n |
| `reconnectMaxDelayMs` | 60000 | Backoff ceiling |
| `maxReconnectAttempts` | null | Max attempts; null means unlimited reconnects |

Backoff example (base=2s, max=60s): 2s → 4s → 8s → 16s → 32s → 60s → 60s …

After the max attempts are reached it stops and sets `DISCONNECTED`; on a successful connection `attempts` resets to zero.

## Concurrency & Race Protection

| Flag | Purpose |
|------|------|
| `connectGeneration` | Incremented on every `connect()`; a stale read-thread exit / `disconnect()` / queued reconnect that finds a generation mismatch skips itself, avoiding harm to the new connection |
| `reconnectScheduled` | Allows only one queued reconnect at a time, preventing concurrent connections from triggering the server's **same-device mutual kick** and forming an infinite reconnect loop |
| `connecting` | Mutex for `doConnect`/`doConnectSync`, ensuring only one connection attempt at a time |
| `disposed` | Once disposed, no more reconnects |
| `kicked` | After being kicked offline, auto-reconnect is disabled (an explicit user `reconnectIfNeeded` resets it) |

## Mobile Battery Saving: Foreground/Background

```kotlin
fun pauseForBackground()   // set backgrounded: reconnect switches to a fixed 5-minute interval
suspend fun reconnectIfNeeded()  // foreground: if disconnected, close the old socket immediately and doConnect
```

- In the background it stops retrying at high frequency, reducing battery and data usage.
- On returning to the foreground, `reconnectIfNeeded` first checks the state: `AUTHENTICATED`/`CONNECTED`/`CONNECTING` are skipped directly; otherwise it resets counters and sequence numbers and reconnects immediately.
- If previously kicked (`kicked`), `reconnectIfNeeded` resets `kicked` to allow the user to reconnect deliberately.

## Practical Advice

1. Observe `connectionState` to show the user "connecting / connected / reconnecting".
2. On `onBindFailed`, distinguish token expiry (go to login) from network errors (wait for reconnect).
3. On `onKicked`, prompt "signed in on another device" and stop background retries until the user confirms.
4. Call `pauseForBackground()` and `reconnectIfNeeded()` from the `Application`/foreground-service lifecycle callbacks.

## Related Docs

- [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
- [Config Reference: ImConfig](Configuration-Reference-ImConfig)
- [Android Integration & Lifecycle](Android-Integration-and-Lifecycle)

---

Previous: [Messaging: Single & Group Chat](Messaging-Single-and-Group-Chat) · Next: [Config Reference: ImConfig](Configuration-Reference-ImConfig)
