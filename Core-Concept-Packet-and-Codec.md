# Core Concept: Packet & Protocol Codec

[中文](核心概念：Packet与协议编解码) | **English**

The GIM client and server share a unified Protobuf binary envelope, `Packet`. This page covers the envelope structure, command-number conventions, frame format, and the usage of `PacketCodec` / `FrameCodec`.

## The Unified Envelope Packet

Every message's outer layer is `ImProto.Packet` (generated from `ImProto.proto`, see `protocol/ImProto.java`):

| Field | Type | Description |
|------|------|------|
| `cmd` | int32 | Command type (see `Cmd` constants) |
| `sequence` | int64 | Client message sequence (dedup + ACK correlation), auto-incremented by `PacketCodec.nextSequence()` |
| `requestId` | string | Unique request ID (client UUID, idempotent matching) |
| `timestamp` | int64 | Timestamp in milliseconds |
| `body` | bytes | Business message body, deserialized per `cmd` into the corresponding message |

**Why a unified envelope?** Routing and the protocol layer only care about `cmd` and never need to understand the business `body`; adding new semantics only requires a new cmd + message, with zero changes to the client core.

## Command Numbers Cmd

```
1 ~ 9     Connection: BIND_REQ(1) BIND_RESP(2) HEARTBEAT_REQ(3) HEARTBEAT_RESP(4) KICK_NOTIFY(5)
10 ~ 19   Chat: SINGLE_CHAT_MSG(10) GROUP_CHAT_MSG(11) SERVER_ACK(12) DELIVERY_ACK(13)
          READ_RECEIPT(14) MSG_RECALL_REQ(15) MSG_RECALL_NOTIFY(16)
20 ~ 29   Presence: ONLINE_STATUS_NOTIFY(20)
30 ~ 39   Friends: FRIEND_REQUEST_NOTIFY(30) FRIEND_STATUS_NOTIFY(31)
40 ~ 49   Groups: GROUP_MEMBER_NOTIFY(40) GROUP_NOTIFY(41) GROUP_JOIN_REQUEST_NOTIFY(42)
50 ~ 59   WebRTC: RTC_SIGNAL(50) RTC_GROUP(51)
```

For debugging, `Cmd.nameOf(cmd)` returns a readable name.

## Frame Format: Varint32 (FrameCodec)

TCP is a byte stream, so a length prefix is needed to delimit messages. `FrameCodec` reproduces the server's Netty `ProtobufVarint32FrameDecoder/Encoder`:

```
[ length (varint32) ][ payload (length bytes) ]
```

- `length`: payload byte count (excluding the length field itself), protobuf Varint32 encoding
- `payload`: the Protobuf-serialized bytes of a `Packet`

`FrameCodec.decode(buffer, offset)` handles TCP coalescing/splitting: it returns `null` when less than one frame is available (keeping the remainder for the next read); on success it returns `FrameDecodeResult(payload, bytesConsumed)`. The `ImClient` read thread loops the decoder — a single read may contain multiple frames.

## PacketCodec: Building

```kotlin
// Connection & heartbeat (normally invoked inside ImClient)
PacketCodec.buildBindReq(userId, token, device, deviceId)
PacketCodec.buildHeartbeatReq()

// Messages
PacketCodec.buildSingleChatMsg(requestId, senderId, receiverId, contentType, content, conversationId?, ext?)
PacketCodec.buildGroupChatMsg(requestId, senderId, receiverId, contentType, content, conversationId?, ext?)

// Delivery feedback
PacketCodec.buildDeliveryAck(msgId, senderId)
PacketCodec.buildReadReceipt(conversationId, lastReadMsgId, receiverId = "")   // receiverId required for 1:1 chat
PacketCodec.buildMsgRecallReq(msgId, conversationId, chatType, requestId?, receiverId = "")

// Group-call lifecycle signaling (cmd=51)
PacketCodec.buildRtcGroup(signalType, senderId, groupId, payload, callId, roomId, mode)

// Generic: build a Packet from any cmd + body
PacketCodec.create(cmd, seq?, requestId?, body?, chatType?)
```

`ChatMessage.chatType` is fixed at build time: `1` for 1:1, `2` for group.

## PacketCodec: Parsing

After receiving a `Packet`, choose the matching `parseXxx` by `cmd`:

```kotlin
PacketCodec.parseBindResponse(packet)
PacketCodec.parseChatMessage(packet)
PacketCodec.parseServerAck(packet)
PacketCodec.parseDeliveryAck(packet)
PacketCodec.parseReadReceipt(packet)
PacketCodec.parseMsgRecallNotify(packet)
PacketCodec.parseOnlineStatusNotify(packet)
PacketCodec.parseFriendRequestNotify(packet)
PacketCodec.parseFriendStatusNotify(packet)
PacketCodec.parseGroupMemberNotify(packet)
PacketCodec.parseGroupNotify(packet)
PacketCodec.parseGroupJoinRequestNotify(packet)
PacketCodec.parseRtcSignal(packet)
PacketCodec.parseRtcGroup(packet)
PacketCodec.parseKickNotify(packet)
```

## Content Types and Device Types

```kotlin
enum class ContentType(val value: Int, val label: String, val pushText: String) {
    TEXT(1)  IMAGE(2)  AUDIO(3)  VIDEO(4)  FILE(5)  LOCATION(6)  CUSTOM(7)  CALL_RECORD(8)
}

enum class DeviceType(val value: String) {
    MOBILE("mobile")  DESKTOP("desktop")  WEB("web")  PAD("pad")
}
```

Numbering stays identical to the server's `ContentType.java` / `DeviceType.java`.

## Serialization Entry Points

```kotlin
PacketCodec.encode(packet): ByteArray   // Packet → bytes (before writing to the socket)
PacketCodec.decode(data): ImProto.Packet // bytes → Packet (after reading)
```

On the wire: `encode` first, then `FrameCodec.encode` to prepend the length prefix; on receipt: `FrameCodec.decode` to slice frames, then `PacketCodec.decode` to restore the Packet.

## Related Docs

- [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat)

---

Previous: [Architecture Overview](Architecture-Overview) · Next: [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
