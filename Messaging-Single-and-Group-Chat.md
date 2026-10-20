# Messaging: Single & Group Chat

[中文](消息能力：单聊与群聊) | **English**

This page covers client-side message send/receive, delivery feedback (delivered / read / recall), online status, and friend/group notifications. All messages are built with `PacketCodec`, sent via `GimImService.send`, and parsed on the receiving side inside `ImEventListener`.

## Single Chat

```kotlin
val packet = PacketCodec.buildSingleChatMsg(
    requestId = UUID.randomUUID().toString(),   // idempotent: matches ServerAck
    senderId = myUserId,
    receiverId = peerUserId,
    contentType = ContentType.TEXT.value,
    content = "Hello",
    conversationId = "conv_$myUserId$peerUserId",  // optional
    ext = mapOf("nick" to "Alice"),                // optional
)
service.send(packet)   // chatType is fixed to 1 internally
```

A message from the peer triggers `onMessageReceived`:

```kotlin
override fun onMessageReceived(packet: ImProto.Packet) {
    val msg = PacketCodec.parseChatMessage(packet)
    // msg.senderId / receiverId / contentType / content / msgId / conversationId / ext
}
```

## Group Chat

```kotlin
val packet = PacketCodec.buildGroupChatMsg(
    requestId = UUID.randomUUID().toString(),
    senderId = myUserId,
    receiverId = groupId,          // group ID
    contentType = ContentType.TEXT.value,
    content = "Hi everyone",
    conversationId = groupId,
)
service.send(packet)   // chatType is fixed to 2 internally
```

Received the same way in `onMessageReceived`; single vs. group is distinguished by `msg`'s `chatType` (1/2).

## Content Types (ContentType)

| value | Type | Push text |
|-------|------|---------|
| 1 | TEXT | [Message] |
| 2 | IMAGE | [Image] |
| 3 | AUDIO | [Voice] |
| 4 | VIDEO | [Video] |
| 5 | FILE | [File] |
| 6 | LOCATION | [Location] |
| 7 | CUSTOM | [Custom message] |
| 8 | CALL_RECORD | [Call record] |

For rich media (image/voice/file): `content` carries a URL or resource identifier, while dimensions/duration etc. go into `ext` (`Map<String,String>`).

## Delivery Feedback

### SERVER_ACK (sent successfully)

The server immediately replies with a `ServerAck` (allocating a `serverMsgId`) upon receiving a message, triggering `onMessageSent`. The client can idempotently match its pending message by `requestId` and move its state from "sending" to "sent".

### DELIVERY_ACK (delivered)

The receiver can send back a delivery confirmation:

```kotlin
service.send(PacketCodec.buildDeliveryAck(msgId = msg.msgId, senderId = msg.senderId))
```

The original sender receives it in `onMessageDelivered` and shows "delivered".

### READ_RECEIPT (read)

```kotlin
// single chat must pass receiverId (server forwards directly to the peer); leave empty for group chat
service.send(PacketCodec.buildReadReceipt(conversationId, lastReadMsgId, receiverId = peerUserId))
```

The peer receives the read receipt in `onMessageRead`.

### Recall (MSG_RECALL)

```kotlin
// single chat must pass receiverId; leave empty for group chat (server broadcasts to the whole group)
service.send(PacketCodec.buildMsgRecallReq(
    msgId = msgId,
    conversationId = conversationId,
    chatType = 1,            // 1 single chat, 2 group chat
    requestId = UUID.randomUUID().toString(),
    receiverId = peerUserId,
))
```

Involved parties receive `MSG_RECALL_NOTIFY` in `onMessageRecalled` and remove the local message by `msgId`.

## Online Status

The server pushes `ONLINE_STATUS_NOTIFY`; the client dispatches by `status` (1=online, 0=offline) to `onUserOnline` / `onUserOffline`:

```kotlin
override fun onUserOnline(packet: ImProto.Packet) {
    val notify = PacketCodec.parseOnlineStatusNotify(packet)
    // notify.userId / status ...
}
```

## Friend & Group Notifications

| Event | Callback | Payload parsing |
|------|------|-------------|
| Friend request | `onFriendRequest` | `parseFriendRequestNotify` |
| Friend status change | `onFriendStatusChanged` | `parseFriendStatusNotify` |
| Group member change | `onGroupMemberChanged` | `parseGroupMemberNotify` |
| Group info/event | `onGroupNotify` | `parseGroupNotify` |
| Group join request | `onGroupJoinRequest` | `parseGroupJoinRequestNotify` |

These notifications only convey "what happened"; the actual friend/group data is fetched back from source and persisted by the business layer based on the notification.

## Design Boundaries

- **The SDK does not persist**: how received messages are stored, deduplicated, ordered, and counted for unread is implemented by the integrating app.
- **Reliable delivery lives on the server**: auto-resend and offline messages are guaranteed by the server (gim-sdk-java); the client focuses on send/receive and status display.
- **Idempotency**: use `requestId` (sending) and `msgId` (receiving) as idempotency keys to avoid duplicate processing.

## Related Docs

- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- [Core Concept: Event Listening & Messaging](Core-Concept-Event-Listener-and-Messaging)
- [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)

---

Previous: [Core Concept: Event Listening & Messaging](Core-Concept-Event-Listener-and-Messaging) · Next: [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
