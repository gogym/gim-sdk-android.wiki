# Android Integration & Lifecycle

[中文](Android集成与生命周期) | **English**

This page explains how to hold `GimImService` in an Android app, tie it to the lifecycle, keep the process alive, and configure dependencies/obfuscation.

## Holding Pattern: Singleton Service

`GimImService` is a pure in-memory object (no Android dependencies); the recommended approach is an application-level singleton so the same connection is shared across Activities/Fragments:

```kotlin
object ImHolder {
    val service = GimImService()

    fun init(context: Context) {
        // optional: initialize WebRTC (needed for A/V calls, once globally)
        RtcEngine.initialize(context.applicationContext)
    }
}

// Application
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        ImHolder.init(this)
    }
}
```

Observing `connectionState`:

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        ImHolder.service.connectionState.collect { state ->
            when (state) {
                ImConnectionState.AUTHENTICATED -> hideConnecting()
                ImConnectionState.RECONNECTING -> showReconnecting()
                ImConnectionState.DISCONNECTED -> showDisconnected()
                else -> {}
            }
        }
    }
}
```

## Lifecycle Binding

Drive it from `ProcessLifecycleOwner` (app-level foreground/background), which is more accurate than a single Activity:

```kotlin
ProcessLifecycleOwner.get().lifecycle.addObserver(
    object : DefaultLifecycleObserver {
        override fun onStop(owner: LifecycleOwner) {
            ImHolder.service.pauseForBackground()   // background: reconnect switches to low frequency
        }
        override fun onStart(owner: LifecycleOwner) {
            appScope.launch { ImHolder.service.reconnectIfNeeded() }  // foreground: probe & reconnect
        }
    }
)
```

Connect after login succeeds, disconnect on logout:

```kotlin
// login
scope.launch { ImHolder.service.connect(imConfig) }

// logout
scope.launch { ImHolder.service.disconnect() }
// if the whole session ends and is no longer needed: ImHolder.service.dispose()
```

## Persistent Send/Receive: Foreground Service

Once the system reclaims the app process, the TCP connection breaks. To keep receiving messages in the background, the industry practice is to pair with **push** (the server retains offline messages + push wakes the device, then `reconnectIfNeeded` on returning to the foreground to catch up), or use a foreground keep-alive service (subject to Android version limits; use cautiously). The SDK itself provides no keep-alive and focuses on the communication layer.

## Coroutines & Threads

- `connect` / `disconnect` / `reconnectIfNeeded` are `suspend`, called from `lifecycleScope` / `appScope`; internally they already dispatch blocking socket I/O to `Dispatchers.IO`.
- `send` is thread-safe and non-blocking, callable from any thread.
- `ImEventListener` callbacks run on the read thread; UI updates must switch to the main thread. Prefer observing state via `StateFlow` + `repeatOnLifecycle`.

## Permission Manifest

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- A/V calls -->
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />

<!-- If using LiveKit keep-alive / Bluetooth audio (SFU) -->
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

Dangerous permissions (CAMERA/RECORD_AUDIO) require a runtime request. `minSdk = 26`.

## Network Security (cleartext / self-signed)

Debugging often connects to a local cleartext TCP server; if the target is cleartext, allow it in `network_security_config.xml`, or relax it only in debug builds. In production, prefer TLS or a trusted network environment for the IM channel.

## Repositories & Dependencies

The dependency-resolution repositories of this project (`settings.gradle.kts`):

```kotlin
repositories {
    google()
    mavenCentral()
    maven { url = uri("https://jitpack.io") }   // the WebRTC prebuilt package LiveKit depends on
}
```

The SDK exposes `stream-webrtc-android`, `kotlinx-coroutines`, `protobuf-javalite`, `livekit-android` via `api`. Once the app pulls in the SDK it gets them transitively, with no need to redeclare; if they conflict with existing dependencies, `exclude` as needed in the app module.

## Obfuscation (ProGuard / R8)

The SDK ships `consumer-rules.pro`, which is auto-merged with the AAR. Protobuf Lite generated classes and WebRTC/LiveKit must be kept:

```pro
# see consumer-rules.pro; if minify is enabled, keep protobuf and webrtc
-keep class io.getbit.gim.sdk.protocol.ImProto$* { *; }
-keep class org.webrtc.** { *; }
-keep class io.livekit.android.** { *; }
```

This project's `release` defaults to `isMinifyEnabled = false` (a library does not inline-obfuscate; that is left to the app).

## Unit Tests

The group-call DTOs and protocol codecs are pure JVM unit tests (`org.json` overrides the Android stub with the real implementation):

```bash
./gradlew test
```

## Related Docs

- [Quick Start](Quick-Start)
- [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)

---

Previous: [Config Reference: ImConfig](Configuration-Reference-ImConfig) · Next: [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)
