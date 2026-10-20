# Quick Start

[中文](快速开始) | **English**

This guide gets the GIM Android IM client SDK integrated in 5 minutes.

## 1. Add the Dependency

This project is a flat single-module Android Library, published as `io.getbit.gim:gim-sdk-android:1.0.0`.

**Option A: publish to your local repository, then depend on it**

```bash
./gradlew publishToMavenLocal
```

```kotlin
// App module build.gradle.kts
repositories {
    mavenLocal()
    google()
    mavenCentral()
    maven { url = uri("https://jitpack.io") }   // prebuilt WebRTC package required by LiveKit
}

dependencies {
    implementation("io.getbit.gim:gim-sdk-android:1.0.0")
}
```

**Option B: source module dependency**

Include this project as a submodule, then in `settings.gradle.kts` include it and use `implementation(project(":gim-sdk-android"))`.

> The SDK passes WebRTC / Coroutines / Protobuf-javalite / LiveKit through `api` — no need to redeclare them in the app.

## 2. Declare Permissions

In the app's `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!-- For voice/video calls as needed -->
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

## 3. Create the Service and Register a Listener

```kotlin
val service = GimImService()

service.addEventListener(object : ImEventListener() {
    override fun onMessageReceived(packet: ImProto.Packet) {
        val msg = PacketCodec.parseChatMessage(packet)
        // Display / persist
    }

    override fun onConnectionStateChanged(state: ImConnectionState) {
        // Update connection status indicator
    }

    override fun onKicked(code: Int, message: String) {
        // Kicked by another device — prompt and go to login
    }
})
```

All `ImEventListener` methods are empty implementations — override only the callbacks you care about.

## 4. Connect (First-Packet Auth)

```kotlin
lifecycleScope.launch {
    service.connect(ImConfig(
        host = "192.168.1.100",
        port = 3333,
        userId = "user_001",
        token = "jwt_token",
        device = DeviceType.MOBILE.value,   // "mobile"
        deviceId = persistedDeviceUuid,     // client-persisted UUID, distinguishes same-device reconnect from other-device takeover
    ))
}
```

Connection state is observable via `StateFlow`:

```kotlin
lifecycleScope.launch {
    service.connectionState.collect { state ->
        // DISCONNECTED / CONNECTING / CONNECTED / AUTHENTICATED / RECONNECTING
    }
}
```

## 5. Send a Message

```kotlin
val packet = PacketCodec.buildSingleChatMsg(
    requestId = UUID.randomUUID().toString(),   // idempotent ServerAck matching
    senderId = "user_001",
    receiverId = "user_002",
    contentType = ContentType.TEXT.value,
    content = "Hello GIM!",
    conversationId = "conv_1001_1002",          // optional
    ext = mapOf("nick" to "Alice"),             // optional
)
service.send(packet)
```

For group chat, swap `buildSingleChatMsg` with `buildGroupChatMsg` (pass the group ID as `receiverId`).

## 6. Lifecycle Integration

```kotlin
override fun onStart(owner: LifecycleOwner) {
    lifecycleScope.launch { service.reconnectIfNeeded() }
}

override fun onStop(owner: LifecycleOwner) {
    service.pauseForBackground()   // Background: switch to low-frequency reconnect, saves battery
}
```

## 7. Disconnect and Release

```kotlin
lifecycleScope.launch { service.disconnect() }
// When the page is fully destroyed
service.dispose()
```

## Next Steps

- Protocol details → [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- Adding A/V calls → [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)
- Parameter tuning → [Config Reference: ImConfig](Configuration-Reference-ImConfig)

---

Previous: [Home](Home-EN) · Next: [Architecture Overview](Architecture-Overview)
