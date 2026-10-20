# Config Reference: ImConfig

[中文](配置参考：ImConfig) | **English**

`ImConfig` holds all parameters needed to connect to the IM server, and is the argument to `GimImService.connect(config)`.

## Field Overview

```kotlin
data class ImConfig(
    val host: String,                          // IM server address
    val port: Int,                             // IM server port
    val userId: String,                        // current user ID
    val token: String,                         // auth token
    val device: String,                        // device type (mobile/desktop/web/pad)
    val deviceId: String,                      // unique device id (client-persisted UUID)
    val heartbeatIntervalMs: Long = 15_000L,   // heartbeat interval
    val heartbeatTimeoutMs: Long = 20_000L,    // heartbeat response timeout
    val reconnectBaseDelayMs: Long = 2_000L,   // reconnect base delay
    val reconnectMaxDelayMs: Long = 60_000L,   // max reconnect delay
    val maxReconnectAttempts: Int? = null,     // max reconnect attempts (null = unlimited)
)
```

## Required Fields

| Field | Description | Suggested value |
|------|------|---------|
| `host` | IM server address | Corresponds to the server's `gim.netty.host` |
| `port` | IM server port | Defaults to the server's `gim.netty.port` (e.g. 3333) |
| `userId` | Current logged-in user ID | Consistent with the server account system |
| `token` | Auth token | Verified by the server's `ImTokenVerifier`; carried in the first `BindRequest` |
| `device` | Device type string | Use `DeviceType.MOBILE.value` etc.; affects same-type mutual-kick policy |
| `deviceId` | Unique device id | **Client-persisted UUID**, used to tell "same-device reconnect" from "other-device takeover"; must be stable |

## Heartbeat / Reconnect Tuning

| Field | Default | Tuning advice |
|------|------|---------|
| `heartbeatIntervalMs` | 15000 | Must be **≤ half of the server's read-idle timeout**; may increase on weak networks but stay below the server idle timeout |
| `heartbeatTimeoutMs` | 20000 | Should be greater than `heartbeatIntervalMs`, leaving room for one round trip + jitter |
| `reconnectBaseDelayMs` | 2000 | Backoff start; the n-th delay = base × 2^n |
| `reconnectMaxDelayMs` | 60000 | Backoff ceiling, preventing unbounded growth |
| `maxReconnectAttempts` | null | In production generally keep `null` (unlimited); set a finite count when debugging |

> In the background the reconnect interval is forced to a fixed 5 minutes (battery saving), unaffected by `reconnectBaseDelayMs`.

## device and DeviceType

```kotlin
enum class DeviceType(val value: String) {
    MOBILE("mobile")  DESKTOP("desktop")  WEB("web")  PAD("pad")
}
```

`ImConfig.device` takes a string; prefer `DeviceType.MOBILE.value`. The server uses it for "same-type mutual kick, cross-type coexistence": e.g. two mobile logins kick each other, while mobile and desktop can coexist.

## Full Example

```kotlin
val config = ImConfig(
    host = "im.example.com",
    port = 3333,
    userId = currentUserId,
    token = currentJwtToken,
    device = DeviceType.MOBILE.value,
    deviceId = Settings.Secure.getString(contentResolver, "android_id") // or a self-managed persisted UUID
        ?: UUID.randomUUID().toString().also { persist(it) },
    heartbeatIntervalMs = 15_000L,
    heartbeatTimeoutMs = 20_000L,
    reconnectBaseDelayMs = 2_000L,
    reconnectMaxDelayMs = 60_000L,
    maxReconnectAttempts = null,
)

lifecycleScope.launch { service.connect(config) }
```

## Persisting deviceId

`deviceId` must be **stable across app restarts**: recommended to generate a UUID once and store it in `SharedPreferences` / DataStore, then read and reuse it. If it changes on every cold start, the server misjudges it as a new-device takeover and kicks the old connection.

## Related Docs

- [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
- [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)

---

Previous: [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect) · Next: [Android Integration & Lifecycle](Android-Integration-and-Lifecycle)
