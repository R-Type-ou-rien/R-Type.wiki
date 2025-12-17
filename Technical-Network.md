# Technical Documentation: Network Protocol

This document provides the complete technical specification for the R-Type Game Network Protocol (RGNP). For high-level architecture overview, refer to [Home](Home).

---

## Document Information

| Metadata | Details |
| --- | --- |
| **Document** | Technical Specification |
| **Project** | R-Type |
| **Protocol Version** | 2.0 |
| **Date** | 19/11/2025 |
| **Status** | To Validate |
| **TCP Port** | 8000 |
| **UDP Port** | 7777 |

---

## 1. Protocol Overview

### 1.1. Transport Architecture

The protocol uses a **hybrid architecture** with two distinct communication channels:

| Channel | Port | Protocol | Use Case | Characteristics |
| --- | --- | --- | --- | --- |
| **Control Channel** | 8000 | TCP | Auth, Lobby, Chat, Critical Events | Reliable, Ordered |
| **Real-Time Channel** | 7777 | UDP | Gameplay, VoIP | Fast, Loss-Tolerant |

### 1.2. Data Conventions

| Convention | Specification |
| --- | --- |
| **Byte Order** | Big Endian (Network Byte Order) |
| **Text Encoding** | UTF-8 |
| **String Format** | Length-prefixed or engine-defined |

---

## 2. Packet Structure

### 2.1. Header Format

Every packet (TCP and UDP) **MUST** begin with this 10-byte header:

| Field | Size | Description |
| --- | --- | --- |
| **Magic Number** | 4 bytes | Protocol identifier (constant) |
| **Packet ID** | 2 bytes | Message type identifier (see section 3) |
| **Sequence ID** | 2 bytes | Incremental packet counter |
| **Payload Length** | 2 bytes | Size of payload in bytes |

---

## 3. Message Dictionary

### 3.1. Packet ID Ranges

| Range | Category | Channel |
| --- | --- | --- |
| `0x0001 - 0x00FF` | Connection & Authentication | TCP |
| `0x0100 - 0x01FF` | Lobby & Room Management | TCP |
| `0x0200 - 0x02FF` | Game Launch | TCP |
| `0x1000 - 0x1FFF` | Gameplay (Real-time) | UDP |
| `0x3000 - 0x3FFF` | Text Chat | TCP |
| `0x4000 - 0x4FFF` | Voice Chat (VoIP) | UDP |
| `0x5000 - 0x5FFF` | Critical Game Events | TCP |

---

## 4. Phase 1: Connection & Authentication (TCP)

### 4.1. Connection Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x0001` | C_REGISTER | Client → Server | Account creation request |
| `0x0002` | S_REGISTER_OK | Server → Client | Registration successful |
| `0x0003` | S_REGISTER_KO | Server → Client | Registration failed |
| `0x0004` | C_LOGIN | Client → Server | Login request |
| `0x0005` | S_LOGIN_OK | Server → Client | Login successful |
| `0x0006` | S_LOGIN_KO | Server → Client | Login failed |
| `0x0007` | C_DISCONNECT | Client → Server | Voluntary disconnection |
| `0x0009` | C_REJOIN | Client → Server | Quick reconnection via token |
| `0x000A` | S_REJOIN_OK | Server → Client | Reconnection accepted |
| `0x000B` | S_REJOIN_KO | Server → Client | Reconnection refused |

---

## 5. Phase 2: Lobby & Room Management (TCP)

### 5.1. Lobby Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x0101` | C_LIST_ROOMS | Client → Server | Request room list |
| `0x0102` | S_ROOMS_LIST | Server → Client | Room list response |
| `0x0103` | C_JOIN_ROOM | Client → Server | Join specific room |
| `0x0104` | S_ROOM_JOINED | Server → Client | Join confirmation |
| `0x0105` | S_PLAYER_JOINED | Server → Broadcast | New player notification |
| `0x0106` | S_ROOM_NOT_JOINED | Server → Client | Join refused |
| `0x0107` | C_ROOM_LEAVE | Client → Server | Leave room |
| `0x0108` | S_PLAYER_LEAVE | Server → Broadcast | Player left notification |
| `0x010E` | C_KICK_PLAYER | Client → Server | Host kicks player |
| `0x010F` | S_PLAYER_KICKED | Server → Broadcast | Player kicked notification |
| `0x0110` | C_PROMOTE_HOST | Client → Server | Transfer host role |
| `0x0111` | S_HOST_CHANGED | Server → Broadcast | Host changed notification |
| `0x0115` | C_QUICK_MATCH | Client → Server | Auto-join game |
| `0x0116` | S_QUICK_MATCH_FOUND | Server → Client | Match found |
| `0x0117` | S_QUICK_MATCH_FAILED | Server → Client | No match found |

---

## 6. Phase 3: Game Launch (TCP)

### 6.1. Game Launch Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x0201` | C_READY | Client → Server | Player is ready |
| `0x0202` | S_GAME_START | Server → Broadcast | Game is starting |
| `0x0203` | C_READY_TO_PLAY | Client → Server | Loading complete |
| `0x0204` | S_READY_RETURN | Server → Broadcast | Player ready notification |
| `0x0205` | C_CANCEL_READY | Client → Server | Player cancels ready |

---

## 7. Phase 4: Gameplay (UDP)

### 7.1. Gameplay Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x1001` | C_INPUT | Client → Server | Player input (30/60 Hz) |
| `0x1002` | S_SNAPSHOT | Server → Broadcast | Authoritative game state |
| `0x1003` | S_POSITION_CORRECTION | Server → Client | Anti-cheat position fix |
| `0x1004` | C_SHOOT | Client → Server | Fire weapon |
| `0x1005` | S_ENTITY_SPAWN | Server → Broadcast | New entity created |
| `0x1006` | S_ENTITY_DESTROY | Server → Broadcast | Entity removed |
| `0x1007` | S_DAMAGE | Server → Broadcast | Damage dealt |
| `0x1009` | S_WAVE_START | Server → Broadcast | New enemy wave |
| `0x100A` | S_SCORE_UPDATE | Server → Broadcast | Score change |
| `0x100B` | C_CHARGE_SHOT | Client → Server | Charge attack |
| `0x100C` | S_CHARGE_READY | Server → Broadcast | Charge complete |
| `0x100D` | C_RELEASE_SHOT | Client → Server | Release charged shot |
| `0x100E` | S_POWERUP_PICKUP | Server → Broadcast | Power-up collected |
| `0x1011` | S_COLLISION | Server → Broadcast | Collision notification |

---

## 8. Phase 5: Communication (Mixed)

### 8.1. Text Chat (TCP)

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x3001` | C_CHAT_MSG | Client → Server | Send chat message |
| `0x3002` | S_CHAT_MSG | Server → Broadcast | Relay chat message |
| `0x3003` | C_TEAM_CHAT | Client → Server | Team-only message |
| `0x3004` | S_TEAM_CHAT | Server → Team | Relay team message |

### 8.2. Voice Chat (UDP/TCP)

| Packet ID | Name | Direction | Protocol | Description |
| --- | --- | --- | --- | --- |
| `0x4001` | C_VOICE_PACKET | Client → Server | UDP | Audio data (Opus) |
| `0x4002` | S_VOICE_RELAY | Server → Broadcast | UDP | Relay audio |
| `0x4003` | C_VOICE_MUTE | Client → Server | TCP | Mute player |
| `0x4005` | S_VOICE_ACTIVITY | Server → Broadcast | UDP | Speaking indicator |

---

## 9. Phase 6: Critical Game Events (TCP)

### 9.1. Critical Events Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x5001` | S_PLAYER_DEATH | Server → Broadcast | Player died |
| `0x5002` | S_CHECKPOINT | Server → Broadcast | Checkpoint reached |
| `0x5003` | S_BOSS_SPAWN | Server → Broadcast | Boss appeared |
| `0x5004` | S_GAME_OVER | Server → Broadcast | Game ended |
| `0x5006` | S_LEVEL_COMPLETE | Server → Broadcast | Level finished |
| `0x5007` | S_BOSS_PHASE_CHANGE | Server → Broadcast | Boss phase change |
| `0x5008` | S_BOSS_DEFEATED | Server → Broadcast | Boss killed |
| `0x5009` | C_RESPAWN_REQUEST | Client → Server | Request respawn |
| `0x500A` | S_RESPAWN | Server → Broadcast | Player respawned |
| `0x5013` | S_PAUSE_GAME | Server → Broadcast | Game paused |
| `0x5014` | C_RESUME_GAME | Client → Server | Request resume |
| `0x5015` | S_RESUME_GAME | Server → Broadcast | Game resuming |
| `0x5020` | S_SYNC_CHECK | Server → Broadcast | Sync verification |
| `0x5021` | C_SYNC_RESPONSE | Client → Server | Sync response |
| `0x5022` | S_FORCE_RESYNC | Server → Client | Force resync |

---

## 10. Data Types Reference

### 10.1. Primitive Types

| Type | Size | Description |
| --- | --- | --- |
| `uint8` | 1 byte | Unsigned 8-bit integer |
| `uint16` | 2 bytes | Unsigned 16-bit integer (Big Endian) |
| `uint32` | 4 bytes | Unsigned 32-bit integer (Big Endian) |
| `int32` | 4 bytes | Signed 32-bit integer (Big Endian) |
| `float` | 4 bytes | IEEE 754 single precision |
| `bool` | 1 byte | 0 = false, 1 = true |
| `string` | variable | Length-prefixed UTF-8 string |

### 10.2. Composite Types

| Type | Fields | Size |
| --- | --- | --- |
| **vector2** | x (float), y (float) | 8 bytes |
| **player_info** | player_id, player_name, level, is_ready | variable |
| **entity_state** | entity_id, type, position, hp | 15 bytes |
| **room_info** | room_id, room_name, player_count, max_players | variable |

---

## 11. Error Codes

### 11.1. Connection Errors

| Code | Name | Description |
| --- | --- | --- |
| `0x00` | USERNAME_TAKEN | Username already exists |
| `0x01` | INVALID_EMAIL | Email format invalid |
| `0x02` | WEAK_PASSWORD | Password does not meet requirements |
| `0x03` | AUTH_FAILED | Invalid credentials |
| `0x04` | SESSION_EXPIRED | Session token expired |

### 11.2. Room Errors

| Code | Name | Description |
| --- | --- | --- |
| `0x10` | ROOM_FULL | Room at maximum capacity |
| `0x11` | ROOM_NOT_FOUND | Room ID does not exist |
| `0x12` | GAME_IN_PROGRESS | Cannot join active game |
| `0x13` | NOT_HOST | Action requires host privileges |

### 11.3. Gameplay Errors

| Code | Name | Description |
| --- | --- | --- |
| `0x20` | INVALID_INPUT | Input validation failed |
| `0x21` | DESYNC_DETECTED | Client/server state mismatch |
| `0x22` | RATE_LIMITED | Too many requests |

---

## 12. Security Considerations

| Security Measure | Implementation |
| --- | --- |
| **Server Authority** | All game state decisions made server-side |
| **Input Validation** | Server validates all client inputs |
| **Rate Limiting** | Maximum packets per second per client |
| **Position Correction** | Server corrects impossible positions |
| **Hash Verification** | Periodic state hash comparison |
| **Session Tokens** | Time-limited session authentication |

---

## 13. Performance Guidelines

| Parameter | Recommended Value | Description |
| --- | --- | --- |
| **Input Send Rate** | 30-60 Hz | Client input frequency |
| **Snapshot Rate** | 20-30 Hz | Server state broadcast |
| **Max Packet Size** | 1400 bytes | Stay under MTU |
| **Timeout Duration** | 10 seconds | Disconnect threshold |
| **Voice Chunk Size** | Max 4KB | Opus audio data |

---

## Related Documentation

| Document | Description |
| --- | --- |
| [Home](Home) | Project overview and architecture |
| [Technical-ECS](Technical-ECS) | ECS engine specification |
| [How-to-contribute](How-to-contribute) | Contribution guidelines |
| [CI-Documentation](CI-Documentation) | CI/CD pipeline |