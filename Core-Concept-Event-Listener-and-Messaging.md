# Core Concept: Event Listening & Messaging

[中文](核心概念：事件监听与消息收发) | **English**

`GimImService` is the single public entry point: it wraps `ImClient`, dispatches received `Packet`s to `ImEventListener` callbacks by `cmd`, and exposes `StateFlow` for UI observation. The SDK only owns the communication layer — persistence and UI are implemented by the integrating app.

## GimImService API

| Method | Description |
|------|------|
| `addEventListener(listener)` / `removeEventListener(listener)` | Register / remove an event listener |
| `suspend connect(config: ImConfig)` | Connect and run first-packet auth |
| `suspend disconnect()` | Explicit disconnect |
| `suspend reconnectIfNeeded()` | Foreground/manual reconnect probe |
| `pauseForBackground()` | Enter background, pause high-frequency reconnect |
| `send(packet: ImProto.Packet)` | Send any Packet |
| `val isAuthenticated: Boolean` | Whether connected and authenticated |
| `val userId / serverId: String?` | Current user ID / server node ID |
| `val connectionState: StateFlow<ImConnectionState>` | Connection state flow |
| `dispose()` | Release resources and clear listeners |

A single `GimImService` can register multiple `ImEventListener`s; events are fanned out to all of them.

## Event Dispatch Mapping

`GimImService.dispatchToListener` invokes the corresponding callback based on `packet.cmd`:

| cmd | Callback | Suggested parsing |
|-----|------|---------|
| `SINGLE_CHAT_MSG` / `GROUP_CHAT_MSG` | `onMessageReceived` | `parseChatMessage` |
| `SERVER_ACK` | `onMessageSent` | `parseServerAck` |
| `DELIVERY_ACK` | `onMessageDelivered` | `parseDeliveryAck` |
| `READ_RECEIPT` | `onMessageRead` | `parseReadReceipt` |
| `MSG_RECALL_NOTIFY` | `onMessageRecalled` | `parseMsgRecallNotify` |
| `ONLINE_STATUS_NOTIFY` (status=1/0) | `onUserOnline` / `onUserOffline` | `parseOnlineStatusNotify` |
| `FRIEND_REQUEST_NOTIFY` | `onFriendRequest` | `parseFriendRequestNotify` |
| `FRIEND_STATUS_NOTIFY` | `onFriendStatusChanged` | `parseFriendStatusNotify` |
| `GROUP_MEMBER_NOTIFY` | `onGroupMemberChanged` | `parseGroupMemberNotify` |
| `GROUP_NOTIFY` | `onGroupNotify` | `parseGroupNotify` |
| `GROUP_JOIN_REQUEST_NOTIFY` | `onGroupJoinRequest` | `parseGroupJoinRequestNotify` |
| `RTC_SIGNAL` | `onRtcSignal` | `parseRtcSignal` |
| `RTC_GROUP` | `onRtcGroupSignal` | `parseRtcGroup` |

Connection-class events fire directly: `onConnectionStateChanged`, `onKicked`, `onBindFailed`.

> `BIND_RESP`, `HEARTBEAT_RESP`, and `KICK_NOTIFY` are consumed internally by `ImClient` and are not passed through as ordinary messages (the heartbeat response only resets the timeout window; `KICK_NOTIFY` is turned into `onKicked`).

## ImEventListener

`ImEventListener` is an `open class`; every callback has an empty default implementation, so you override only what you need:

```kotlin
class MyListener : ImEventListener() {
    override fun onMessageReceived(packet: ImProto.Packet) {
        val msg = PacketCodec.parseChatMessage(packet)
        // persist / refresh conversation list / unread count
        // to acknowledge "delivered":
        service.send(PacketCodec.buildDeliveryAck(msg.msgId, msg.senderId))
    }

    override fun onMessageSent(packet: ImProto.Packet) {
        val ack = PacketCodec.parseServerAck(packet)
        // update local message state by requestId / serverMsgId
    }

    override fun onConnectionStateChanged(state: ImConnectionState) {
        // update the connection indicator
    }

    override fun onKicked(code: Int, message: String) {
        // taken over by another device: prompt and return to the login page
    }
}
```

## Observing Connection State (Coroutines / Compose)

```kotlin
// View: lifecycleScope
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        service.connectionState.collect { render(it) }
    }
}

// Compose
val state by service.connectionState.collectAsStateWithLifecycle()
```

## Sending Pattern

The SDK only exposes `send(packet)`; the business layer builds a `Packet` via `PacketCodec` and then sends it. This keeps the communication layer a thin shell and centralizes protocol construction for testability.

```kotlin
val packet = PacketCodec.buildGroupChatMsg(
    requestId = UUID.randomUUID().toString(),
    senderId = service.userId!!,
    receiverId = groupId,
    contentType = ContentType.IMAGE.value,
    content = imageUrl,
    ext = mapOf("w" to "1080", "h" to "1920"),
)
service.send(packet)
```

## Threading Model

- `send` is **thread-safe** (`synchronized`) and non-blocking; when the socket is unavailable it only logs and drops (matching the Flutter `Socket.add` behavior). Disconnection is detected naturally by the read thread, which then triggers reconnect.
- Event callbacks fire on the **read thread**; UI updates must switch to the main thread themselves (or rely on `StateFlow` + `repeatOnLifecycle`).
- `connect` / `disconnect` / `reconnectIfNeeded` are `suspend` and internally dispatch blocking I/O to `Dispatchers.IO`.

## Related Docs

- [Messaging: Single & Group Chat](Messaging-Single-and-Group-Chat)
- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- [Android Integration & Lifecycle](Android-Integration-and-Lifecycle)

---

Previous: [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth) · Next: [Messaging: Single & Group Chat](Messaging-Single-and-Group-Chat)
