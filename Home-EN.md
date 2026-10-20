# GIM IM SDK (Android) Documentation

[中文](Home) | **English**

Welcome to **GIM IM SDK (Android)** — a high-performance, ready-to-use Android IM **client** SDK built on Kotlin + Protobuf + WebRTC, paired with the [gim-sdk-java](https://github.com/gogym/gim-sdk-java) server.

## Introduction

GIM Android SDK sinks the common IM client communication capabilities into the library. Business code only holds a `GimImService` and overrides the `ImEventListener` callbacks it cares about — and gets:

- Long-connection management (TCP socket, first-packet auth, multi-device takeover)
- Heartbeat keep-alive and exponential-backoff auto-reconnect (single-threaded heartbeat, background battery saving)
- Messaging (1:1 chat, group chat, delivery confirmation, read receipts, recall)
- Presence and friend/group event notifications
- WebRTC A/V (1:1 calls + group video, Mesh / SFU dual mode)

> The SDK only owns the **communication layer** — no business logic (local database, conversation management, UUID generation, UI rendering are implemented by the app).

### Packages

| Package | Description |
|----|------|
| **`core`** | `ImClient` (connection/reconnect/takeover), `HeartbeatManager`, `FrameCodec` (Varint32), `ImConnectionState` |
| **`protocol`** | `ImProto` (Protobuf generated), `PacketCodec`, `Cmd`, `ContentType`, `DeviceType` |
| **`service`** | `GimImService` (connect entry, event dispatch, `StateFlow`) |
| **`spi`** | `ImEventListener` (event callback extension point) |
| **`model`** | `ImConfig` (connection & heartbeat/reconnect parameters) |
| **`rtc`** | `RtcEngine` (1:1 calls), `RtcCallType/State/SignalType/EndReason` |
| **`rtc.group`** | `GroupRtcEngine`, `MeshGroupTransport`, `SfuGroupTransport`, group-call DTOs/types |

## Documentation

- [Quick Start](Quick-Start)
- [Architecture Overview](Architecture-Overview)
- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
- [Core Concept: Event Listening & Messaging](Core-Concept-Event-Listener-and-Messaging)
- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat)
- [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
- [Config Reference: ImConfig](Configuration-Reference-ImConfig)
- [Android Integration & Lifecycle](Android-Integration-and-Lifecycle)
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)
- [WebRTC: Group Video Call (Mesh + SFU)](WebRTC-Group-Video-Call)

## Requirements

| Component | Version |
|------|---------|
| **minSdk** | 26 (Android 8.0+) |
| **compileSdk** | 35 |
| **JDK** | 17 |
| **Kotlin** | 2.0.21 |
| **AGP** | 8.6.0 |
| **Coroutines** | 1.9.0 |
| **Protobuf (javalite)** | 4.36.0 |
| **WebRTC** | stream-webrtc-android 1.1.1 |
| **LiveKit** | livekit-android 2.28.2 |

## Maven Installation

SDK coordinate: `io.getbit.gim:gim-sdk-android:1.0.0`.

```bash
# Publish to local mavenLocal
./gradlew publishToMavenLocal
```

```kotlin
// App module build.gradle.kts
dependencies {
    implementation("io.getbit.gim:gim-sdk-android:1.0.0")
}
```

## Minimal Example

```kotlin
val service = GimImService()

service.addEventListener(object : ImEventListener() {
    override fun onMessageReceived(packet: ImProto.Packet) {
        val msg = PacketCodec.parseChatMessage(packet)
        // TODO: display / persist
    }
})

lifecycleScope.launch {
    service.connect(ImConfig(
        host = "192.168.1.100", port = 3333,
        userId = "user_001", token = "jwt_token",
        device = "mobile", deviceId = persistedUuid,
    ))
}

val packet = PacketCodec.buildSingleChatMsg(
    requestId = UUID.randomUUID().toString(),
    senderId = "user_001", receiverId = "user_002",
    contentType = ContentType.TEXT.value, content = "Hello GIM!",
)
service.send(packet)
```

## License

Apache License 2.0, see [LICENSE](https://github.com/gogym/gim-sdk-android/blob/main/LICENSE) in the project root.

## Author

**gogym** · <https://github.com/gogym> · <189155278@qq.com>
