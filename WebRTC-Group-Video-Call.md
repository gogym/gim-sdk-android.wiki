# WebRTC: Group Video Call (Mesh + SFU)

[中文](WebRTC：群视频通话) | **English**

`GroupRtcEngine` handles the **lifecycle signaling** of group calls (`cmd=51 RTC_GROUP`); the media transport layer selects a **Mesh (P2P multipath)** or **SFU (LiveKit)** implementation via a factory based on `roomState.mode` (`cmd=50` is only used for Mesh peer-to-peer media signaling).

## Core Types (GroupRtcTypes.kt)

```kotlin
object GroupSignalType {          // signalType (cmd=51)
    const val GROUP_CALL_REQUEST = 20   // client -> server  initiate
    const val GROUP_CALL_INVITE  = 21   // server -> invitee
    const val GROUP_CALL_JOIN    = 22   // client -> server  join
    const val GROUP_CALL_REJECT  = 23
    const val GROUP_CALL_LEAVE   = 24
    const val GROUP_CALL_END     = 25   // initiator only
    const val PARTICIPANT_NOTIFY = 26   // server -> members  change notify
    const val ROOM_STATE         = 27   // server -> initiator/joiner  room snapshot
    const val MEDIA_STATE        = 100  // media toggle (shared numbering with 1:1)
}

enum class GroupCallMode { MESH, SFU }                 // RtcGroup.mode 0-Mesh 1-SFU
enum class GroupMemberStatus { INVITED, JOINED, LEFT, REJECTED }
enum class GroupParticipantAction { JOIN, LEAVE, REJECT, ENDED, MEDIA }
enum class GroupCallState { IDLE, CALLING, RINGING, CONNECTING, CONNECTED, ENDED }
enum class GroupCallEndReason { NONE, NORMAL, REJECTED, TIMEOUT, ENDED, FAILED }
```

## Create the Engine & Bridge

```kotlin
val group = GroupRtcEngine(appContext, { currentUserId }, object : GroupRtcEngineCallback {
    override fun onSendGroupSignal(packet: ImProto.Packet) = service.send(packet)  // cmd=51
    override fun onSendMediaSignal(packet: ImProto.Packet) = service.send(packet)   // cmd=50 (Mesh)
    override fun onCallStateChanged(state: GroupCallState) {}
    override fun onIncomingGroupCall(invite: GroupCallInvite, roomId: String) {}
    override fun onRoomStateChanged(roomState: GroupRoomState) {}
    override fun onLocalStreamReady(audio: AudioTrack?, video: VideoTrack?) {}   // Mesh local tracks
    override fun onLocalVideoTrack(track: io.livekit.android.room.track.Track?) {} // SFU local track
    override fun onRemoteMemberMedia(media: GroupRemoteMemberMedia) {}
    override fun onRemoteMemberRemoved(userId: String) {}
    override fun onMemberMediaStateChanged(userId: String, camera: Boolean?, mic: Boolean?) {}
    override fun onMembersUpdated() {}
    override fun onCallEnded(reason: GroupCallEndReason) {}
    override fun onCallDurationTick(seconds: Int) {}
    override fun onError(message: String) {}
})

// hand off IM events
override fun onRtcGroupSignal(packet: ImProto.Packet) {
    group.handleGroupSignal(PacketCodec.parseRtcGroup(packet))
}
override fun onRtcSignal(packet: ImProto.Packet) {
    val s = PacketCodec.parseRtcSignal(packet)
    if (group.canHandleMediaCallId(s.callId)) group.handleMediaSignal(s)  // Mesh media over cmd=50
    else rtc?.handleSignal(s)                                            // otherwise hand to the 1:1 engine
}
```

## Sequence (mirrors the server's GroupCallService)

```
1. initiator startGroupCall(groupId, type, inviteeIds?)  --groupCallRequest(20)--> server builds room
      initiator <--roomState(27)--   members <--invite(21)--
2. invitee acceptGroupCall() --groupCallJoin(22)--> server --roomState(27)--> self
      members in room <--participantNotify(26, join)--
3. media:
      Mesh: members connect per snapshot, offer/answer/ICE over cmd=50 peer-to-peer
      SFU : client uses roomState.sfuUrl + sfuToken to connect LiveKit and send/receive media
4. mediaState(100) reports toggle -> server broadcasts participantNotify(26, media)
5. leave(24) / end(25) -> server broadcasts member change / ended
```

## Public API

```kotlin
group.startGroupCall(groupId, RtcCallType.VIDEO, inviteeIds = listOf("u2","u3")) // empty invitee list -> server invites all active members
group.acceptGroupCall()     // invitee accepts
group.rejectGroupCall()     // invitee rejects
group.leaveGroupCall()      // non-initiator leaves
group.endGroupCall()        // initiator ends for everyone (non-initiators degrade to leave)
group.toggleCamera(); group.toggleMicrophone(); group.switchCamera()

group.getMembers(): List<GroupMemberInfo>   // current member snapshot (sorted by userId)
group.getMember(userId): GroupMemberInfo?
group.joinedMemberIds(): Set<String>
group.eglBaseContext                        // Mesh rendering shared EGL
group.meshLocalVideoTrack                   // Mesh local preview track
```

## Mesh Transport (MeshGroupTransport)

- Peer-to-peer direct connections between members; the server only fans out signaling. Suits small groups (default ≤ 8 people).
- **Offer-initiation rule**: `isMeshOfferer(local, peer)` picks the lexicographically smaller userId to initiate; both ends compute consistently, avoiding simultaneous-offer conflicts.
- offer/answer/ICE go point-to-point over `cmd=50 RtcSignal`, carrying `callId` so the peer can filter cross-talk.
- `syncRemoteMembers` adds/closes connections based on the server's latest snapshot: newly joined members are added (including a late-joining initiator), leaving members' connections are closed; **excludes self** to avoid building an empty connection.
- UNIFIED_PLAN semantics; remote media arrives via `onTrack`.

## SFU Transport (SfuGroupTransport)

- Media is carried by LiveKit, suiting large groups (20+ people); the `cmd=50` media signaling is a no-op in this mode.
- `start` connects to the room with `sfuUrl + sfuToken`, and `setMicrophoneEnabled/setCameraEnabled` publishes local media (audio calls do not publish a video track).
- Member join/leave is driven by **room events** (`ParticipantConnected/Disconnected`, `TrackSubscribed/Unsubscribed`), reported via `onRemoteMemberMedia` (`sfuVideoTrack`).
- Room disconnect / connection failure -> `onTransportBroken` -> the engine proactively leaves with `FAILED`.

## Unified Media Carrier GroupRemoteMemberMedia

```kotlin
data class GroupRemoteMemberMedia(
    val userId: String,
    val meshVideoTrack: org.webrtc.VideoTrack? = null,   // Mesh: SurfaceViewRenderer.addSink
    val sfuVideoTrack: io.livekit.android.room.track.Track? = null, // SFU: LiveKit VideoView
    val hasVideo: Boolean = true,
) { val isSfu get() = sfuVideoTrack != null }            // UI picks the renderer component accordingly
```

## Robustness Design

| Scenario | Handling |
|------|------|
| Offer received before transport ready | `pendingMediaSignals` buffers (cap 50), replayed after `startTransport`, preventing "both sides waiting" |
| Connect timeout | `connectTimeoutMs` (default 30s) with no media ready at expiry -> proactively leave with `FAILED` |
| Busy | an `invite` received in a non-IDLE state is ignored |
| TURN/STUN | Mesh uses `roomState.turnInfo`, falling back to Google STUN when absent |
| Member state | `roomState`/`participantNotify` merge snapshots, preserving unreported media toggles |

## TURN Credentials & payload DTOs (GroupRtcDto.kt)

The JSON payloads the client parses/builds (fields map one-to-one to the server's `gim-im-webrtc` dtos, using `org.json`): `TurnCredentials`, `GroupMemberInfo`, `GroupRoomState`, `GroupCallInvite`, `GroupParticipant`, `GroupCallRequestPayload`, `GroupMediaStatePayload`, `GroupReasonPayload`. All have `fromJson`/`toJson` and are covered by pure JVM unit tests.

## Related Docs

- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)
- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- [Android Integration & Lifecycle](Android-Integration-and-Lifecycle)

---

Previous: [WebRTC: 1:1 Call](WebRTC-One-to-One-Call) · [Home](Home-EN)
