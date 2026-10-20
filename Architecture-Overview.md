# Architecture Overview

[中文](架构概览) | **English**

GIM Android SDK is the **client-side communication layer** of the GIM IM system, mapping one-to-one to the [gim-sdk-java](https://github.com/gogym/gim-sdk-java) server protocol. This page describes the SDK's layering, data flow, and key design trade-offs.

## Layer Structure

```
┌──────────────────────────────────────────────────────────────┐
│                    Integrating App's Code                     │
│   GimImService.connect(...) / send(...)  ·  ImEventListener   │
├──────────────────────────────────────────────────────────────┤
│               Public Service & Event Layer                    │
│   GimImService (connect entry · StateFlow · dispatch)         │
│   ImEventListener (message/notification/signal/state cbs)    │
├──────────────────────────────────────────────────────────────┤
│               A/V Capability Layer                            │
│   RtcEngine (1:1 call state machine + offer/answer/ICE)      │
│   GroupRtcEngine (group lifecycle signaling cmd=51)          │
│   MeshGroupTransport (multi P2P) · SfuGroupTransport (LiveKit)│
├──────────────────────────────────────────────────────────────┤
│               Connection & Transport Layer                    │
│   ImClient (TCP Socket · read thread · backoff reconnect ·   │
│             device takeover)                                 │
│   HeartbeatManager (single-thread heartbeat + timeout)       │
│   FrameCodec (Varint32 coalescing/splitting)                 │
├──────────────────────────────────────────────────────────────┤
│               Protocol & Model Layer                          │
│   ImProto (Protobuf Lite generated) · PacketCodec · Cmd      │
│   ContentType · DeviceType · ImConfig                        │
└──────────────────────────────────────────────────────────────┘
```

## Package Responsibilities

| Package | Key classes | Responsibility |
|----|--------|------|
| `core` | `ImClient`, `HeartbeatManager`, `FrameCodec`, `ImConnectionState` | TCP long connection, read-thread framing, heartbeat scheduling, exponential-backoff reconnect, device takeover |
| `protocol` | `ImProto`, `PacketCodec`, `Cmd`, `ContentType`, `DeviceType` | Protobuf envelope building/parsing, command-number and content-type constants |
| `service` | `GimImService` | The single public entry, wraps `ImClient`, dispatches events by `cmd`, exposes `StateFlow` |
| `spi` | `ImEventListener` | Event callback extension point (open class, override what you care about) |
| `model` | `ImConfig` | Connection address, credentials, heartbeat/reconnect parameters |
| `rtc` | `RtcEngine`, `RtcTypes` | 1:1 WebRTC call signaling state machine and media management |
| `rtc.group` | `GroupRtcEngine`, `GroupMediaTransport`, `MeshGroupTransport`, `SfuGroupTransport`, `GroupRtcDto`, `GroupRtcTypes` | Group-call lifecycle signaling + Mesh/SFU media transport factory |

## Data Flow

### Receiving

```
Socket read thread → FrameCodec.decode (Varint32 framing) → PacketCodec.decode (Protobuf)
   → ImClient.handlePacket (BIND_RESP/KICK/HEARTBEAT_RESP handled internally)
   → GimImService.dispatchToListener (dispatch by cmd)
   → ImEventListener.onXxx(packet)
```

### Sending

```
PacketCodec.buildXxx(...) → GimImService.send → ImClient.send
   → PacketCodec.encode (Protobuf serialization) → FrameCodec.encode (prepend Varint32 length)
   → Socket.getOutputStream().write
```

### A/V Signaling

```
IM events onRtcSignal/onRtcGroupSignal → RtcEngine.handleSignal / GroupRtcEngine.handleGroupSignal
Engine needs to send signaling → callback.onSendSignal / onSendGroupSignal → service.send(...)
Mesh point-to-point media signaling: onRtcSignal → GroupRtcEngine.handleMediaSignal → MeshGroupTransport
```

## Key Design Trade-offs

- **Pure communication layer**: the SDK never persists, never generates UUIDs, never renders UI — business and transport are fully decoupled.
- **Single-threaded heartbeat**: `HeartbeatManager` serially runs "send → wait for response → sleep" on one `wait/notify` thread, avoiding false timeouts caused by `java.util.Timer` task resurrection.
- **Generation-isolated concurrency**: `connectGeneration` + `reconnectScheduled` + `connecting` flags cooperate to prevent concurrent connections from triggering the server's same-device kick and forming a reconnect storm.
- **Background battery saving**: background reconnect switches to a fixed 5-minute interval; liveness is checked immediately on resume.
- **Global WebRTC reuse**: `PeerConnectionFactory` and `EglBase` are created globally and not released per call; hardware codec factories are mounted — avoiding negotiation failures and EGL fragmentation.
- **Mesh/SFU factory**: `GroupRtcEngine` picks the transport implementation from `roomState.mode`, fully separating lifecycle signaling from the media channel.
- **Signaling buffering**: peer offer/answer/ICE arriving before the transport is ready are buffered and replayed afterwards, preventing "both sides waiting for each other" stalls at connecting.

## Related Docs

- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
- [Core Concept: Event Listening & Messaging](Core-Concept-Event-Listener-and-Messaging)

---

Previous: [Quick Start](Quick-Start) · Next: [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
