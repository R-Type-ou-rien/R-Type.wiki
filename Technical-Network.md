# Technical Documentation: Network Protocol

This document provides the complete technical specification for the R-Type Game Network Protocol (RGNP). For high-level architecture overview, refer to [[Architecture|Architecture]].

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

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT                                   │
├─────────────────────────────┬───────────────────────────────────┤
│      TCP Channel            │         UDP Channel               │
│      (Port 8000)            │         (Port 7777)               │
│                             │                                   │
│  • Authentication           │  • Player Input                   │
│  • Lobby Management         │  • Game State Snapshots           │
│  • Room Operations          │  • Entity Updates                 │
│  • Chat Messages            │  • Voice Chat (VoIP)              │
│  • Critical Events          │  • Position Corrections           │
│                             │                                   │
│  Reliable, Ordered          │  Fast, Tolerates Loss             │
└─────────────────────────────┴───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         SERVER                                   │
│                                                                  │
│  TCP Listener (8000)  ←→  Game Logic  ←→  UDP Listener (7777)   │
└─────────────────────────────────────────────────────────────────┘
```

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

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+---------------------------------------------------------------+
|                        Magic Number (4 bytes)                 |
+-------------------------------+-------------------------------+
|       Packet ID (2 bytes)     |      Sequence ID (2 bytes)    |
+-------------------------------+-------------------------------+
|     Payload Length (2 bytes)  |
+-------------------------------+
```

| Field | Size | Description |
| --- | --- | --- |
| **Magic Number** | 4 bytes | Protocol identifier (constant) |
| **Packet ID** | 2 bytes | Message type identifier (see section 3) |
| **Sequence ID** | 2 bytes | Incremental packet counter |
| **Payload Length** | 2 bytes | Size of payload in bytes |

### 2.2. Complete Packet Structure

```
+------------------+------------------+
|     Header       |     Payload      |
|    (10 bytes)    |   (variable)     |
+------------------+------------------+
```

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

### 4.1. Sequence Diagram - Registration

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_REGISTER (0x0001)                        │
    │  [username, email, password_hash]           │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Validate credentials │
    │                      │ Check username/email │
    │                      │ Create account       │
    │                      └──────────────────────┤
    │                                             │
    │  S_REGISTER_OK (0x0002)                     │
    │  [user_id, verification_token]              │
    │<────────────────────────────────────────────│
    │                                             │
    │         OR if error:                        │
    │                                             │
    │  S_REGISTER_KO (0x0003)                     │
    │  [error_code, reason]                       │
    │<────────────────────────────────────────────│
    │                                             │
```

### 4.2. Sequence Diagram - Login

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_LOGIN (0x0004)                           │
    │  [username, password]                       │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Authenticate user    │
    │                      │ Generate session     │
    │                      │ Load user profile    │
    │                      └──────────────────────┤
    │                                             │
    │  S_LOGIN_OK (0x0005)                        │
    │  [session_id, user_profile]                 │
    │<────────────────────────────────────────────│
    │                                             │
    │         OR if error:                        │
    │                                             │
    │  S_LOGIN_KO (0x0006)                        │
    │  [reason]                                   │
    │<────────────────────────────────────────────│
    │                                             │
```

### 4.3. Sequence Diagram - Reconnection

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_REJOIN (0x0009)                          │
    │  [session_id]                               │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Validate session     │
    │                      │ Check game state     │
    │                      │ Prepare sync data    │
    │                      └──────────────────────┤
    │                                             │
    │  S_REJOIN_OK (0x000A)                       │
    │  [game_state_blob]                          │
    │<────────────────────────────────────────────│
    │                                             │
    │         OR if invalid:                      │
    │                                             │
    │  S_REJOIN_KO (0x000B)                       │
    │  [reason: 0=expired, 1=ended, 2=slot_taken] │
    │<────────────────────────────────────────────│
    │                                             │
```

### 4.4. Connection Messages Reference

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
| `0x000F` | C_PASSWORD_RESET_REQUEST | Client → Server | Password reset request |
| `0x0010` | S_PASSWORD_RESET_SENT | Server → Client | Reset email sent |
| `0x0011` | C_VERIFY_EMAIL | Client → Server | Email verification |
| `0x0012` | S_EMAIL_VERIFIED | Server → Client | Email verified |

### 4.5. Connection Payload Specifications

#### C_REGISTER (0x0001)
```
+------------------+--------+--------------------------------+
| Field            | Type   | Description                    |
+------------------+--------+--------------------------------+
| username         | string | 3-20 characters                |
| email            | string | Valid email address            |
| password         | string | Client-side hashed password    |
+------------------+--------+--------------------------------+
```

#### S_REGISTER_OK (0x0002)
```
+--------------------+--------+--------------------------------+
| Field              | Type   | Description                    |
+--------------------+--------+--------------------------------+
| user_id            | uint32 | Unique user identifier         |
| verification_token | string | Email verification token (opt) |
+--------------------+--------+--------------------------------+
```

#### S_REGISTER_KO (0x0003)
```
+------------+--------+----------------------------------------+
| Field      | Type   | Description                            |
+------------+--------+----------------------------------------+
| error_code | uint8  | 0=username taken, 1=invalid email,     |
|            |        | 2=weak password                        |
| reason     | string | Detailed error message                 |
+------------+--------+----------------------------------------+
```

#### S_LOGIN_OK (0x0005)
```
+--------------+--------+--------------------------------------+
| Field        | Type   | Description                          |
+--------------+--------+--------------------------------------+
| session_id   | uint32 | Session token (valid 10 days)        |
| user_profile | struct | Level, stats, achievements           |
+--------------+--------+--------------------------------------+
```

#### S_REJOIN_KO (0x000B)
```
+--------+-------+---------------------------------------------+
| Field  | Type  | Description                                 |
+--------+-------+---------------------------------------------+
| reason | uint8 | 0=session expired, 1=game ended, 2=slot taken|
+--------+-------+---------------------------------------------+
```

---

## 5. Phase 2: Lobby & Room Management (TCP)

### 5.1. Sequence Diagram - Room List & Join

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_LIST_ROOMS (0x0101)                      │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_ROOMS_LIST (0x0102)                      │
    │  [count, room_array]                        │
    │<────────────────────────────────────────────│
    │                                             │
    │  C_JOIN_ROOM (0x0103)                       │
    │  [room_id]                                  │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Validate room        │
    │                      │ Check availability   │
    │                      │ Add player to room   │
    │                      └──────────────────────┤
    │                                             │
    │  S_ROOM_JOINED (0x0104)                     │
    │  [player_count, player_list]                │
    │<────────────────────────────────────────────│
    │                                             │
    │                                             │──┐
    │                                             │  │ Notify other
    │                                             │  │ players in room
    │                                             │<─┘
    │                                             │
    │              S_PLAYER_JOINED (0x0105)       │
    │              [new_player_info]              │
    │              (broadcast to room)            │
    │                                             │
```

### 5.2. Sequence Diagram - Quick Match

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_QUICK_MATCH (0x0115)                     │
    │  [preferred_difficulty]                     │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Search available     │
    │                      │ rooms with matching  │
    │                      │ criteria             │
    │                      └──────────────────────┤
    │                                             │
    │  S_QUICK_MATCH_FOUND (0x0116)               │
    │  [room_id, room_info]                       │
    │<────────────────────────────────────────────│
    │                                             │
    │         OR if no match:                     │
    │                                             │
    │  S_QUICK_MATCH_FAILED (0x0117)              │
    │  [estimated_wait_time]                      │
    │<────────────────────────────────────────────│
    │                                             │
```

### 5.3. Sequence Diagram - Host Management

```
┌──────┐          ┌────────┐                 ┌────────┐
│ Host │          │ Player │                 │ Server │
└──┬───┘          └───┬────┘                 └───┬────┘
   │                  │                          │
   │  C_KICK_PLAYER (0x010E)                     │
   │  [player_id]                                │
   │────────────────────────────────────────────>│
   │                  │                          │
   │                  │   S_PLAYER_KICKED        │
   │                  │   (0x010F)               │
   │                  │   [player_id, reason]    │
   │<─────────────────│<─────────────────────────│
   │                  │   (broadcast)            │
   │                  │                          │
   │                  │                          │
   │  C_PROMOTE_HOST (0x0110)                    │
   │  [new_host_id]                              │
   │────────────────────────────────────────────>│
   │                  │                          │
   │                  │   S_HOST_CHANGED         │
   │                  │   (0x0111)               │
   │                  │   [new_host_id, reason]  │
   │<─────────────────│<─────────────────────────│
   │                  │   (broadcast)            │
   │                  │                          │
```

### 5.4. Lobby Messages Reference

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
| `0x0109` | C_SOLO | Client → Server | Start solo game |
| `0x010A` | S_SOLO_START | Server → Client | Solo game started |
| `0x010E` | C_KICK_PLAYER | Client → Server | Host kicks player |
| `0x010F` | S_PLAYER_KICKED | Server → Broadcast | Player kicked notification |
| `0x0110` | C_PROMOTE_HOST | Client → Server | Transfer host role |
| `0x0111` | S_HOST_CHANGED | Server → Broadcast | Host changed notification |
| `0x0115` | C_QUICK_MATCH | Client → Server | Auto-join game |
| `0x0116` | S_QUICK_MATCH_FOUND | Server → Client | Match found |
| `0x0117` | S_QUICK_MATCH_FAILED | Server → Client | No match found |
| `0x0118` | C_INVITE_PLAYER | Client → Server | Invite friend to room |

### 5.5. Lobby Payload Specifications

#### S_ROOMS_LIST (0x0102)
```
+--------+----------+------------------------------------------+
| Field  | Type     | Description                              |
+--------+----------+------------------------------------------+
| count  | uint16   | Number of rooms                          |
| rooms  | struct[] | Array of room_info structures            |
+--------+----------+------------------------------------------+

room_info structure:
+---------------+--------+-------------------------------------+
| room_id       | uint32 | Unique room identifier              |
| room_name     | string | Room display name                   |
| player_count  | uint8  | Current players                     |
| max_players   | uint8  | Maximum capacity                    |
+---------------+--------+-------------------------------------+
```

#### S_HOST_CHANGED (0x0111)
```
+-------------+--------+---------------------------------------+
| Field       | Type   | Description                           |
+-------------+--------+---------------------------------------+
| new_host_id | uint32 | ID of the new host                    |
| reason      | uint8  | 0=voluntary transfer, 1=host disconnected |
+-------------+--------+---------------------------------------+
```

---

## 6. Phase 3: Game Launch (TCP)

### 6.1. Sequence Diagram - Game Start

```
┌──────────┐    ┌──────────┐    ┌──────────┐         ┌────────┐
│ Player 1 │    │ Player 2 │    │ Player 3 │         │ Server │
└────┬─────┘    └────┬─────┘    └────┬─────┘         └───┬────┘
     │               │               │                   │
     │  C_READY (0x0201)             │                   │
     │──────────────────────────────────────────────────>│
     │               │               │                   │
     │               │               │  S_READY_RETURN   │
     │               │               │  (0x0204)         │
     │<──────────────│<──────────────│<──────────────────│
     │               │               │  (broadcast)      │
     │               │               │                   │
     │               │  C_READY      │                   │
     │               │──────────────────────────────────>│
     │               │               │                   │
     │               │               │  S_READY_RETURN   │
     │<──────────────│<──────────────│<──────────────────│
     │               │               │                   │
     │               │               │  C_READY          │
     │               │               │─────────────────>│
     │               │               │                   │
     │               │               │                   │
     │               │               │  ┌────────────────┤
     │               │               │  │ All players    │
     │               │               │  │ ready, start   │
     │               │               │  │ game           │
     │               │               │  └────────────────┤
     │               │               │                   │
     │               │               │  S_GAME_START     │
     │               │               │  (0x0202)         │
     │               │               │  [seed, level,    │
     │               │               │   checkpoint]     │
     │<──────────────│<──────────────│<──────────────────│
     │               │               │  (broadcast)      │
     │               │               │                   │
     │  ┌────────────┤               │                   │
     │  │ Load game  │               │                   │
     │  │ assets     │               │                   │
     │  └────────────┤               │                   │
     │               │               │                   │
     │  C_READY_TO_PLAY (0x0203)     │                   │
     │──────────────────────────────────────────────────>│
     │               │               │                   │
     │               │  C_READY_TO_PLAY                  │
     │               │──────────────────────────────────>│
     │               │               │                   │
     │               │               │  C_READY_TO_PLAY  │
     │               │               │─────────────────>│
     │               │               │                   │
     │               │               │  ┌────────────────┤
     │               │               │  │ All loaded,    │
     │               │               │  │ start gameplay │
     │               │               │  └────────────────┤
     │               │               │                   │
     ▼               ▼               ▼                   ▼
    ═══════════════════════════════════════════════════════
                    GAMEPLAY BEGINS (UDP)
    ═══════════════════════════════════════════════════════
```

### 6.2. Game Launch Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x0201` | C_READY | Client → Server | Player is ready |
| `0x0202` | S_GAME_START | Server → Broadcast | Game is starting |
| `0x0203` | C_READY_TO_PLAY | Client → Server | Loading complete, in-game |
| `0x0204` | S_READY_RETURN | Server → Broadcast | Player ready notification |
| `0x0205` | C_CANCEL_READY | Client → Server | Player cancels ready |
| `0x0206` | S_CANCEL_READY_BROADCAST | Server → Broadcast | Ready cancelled notification |
| `0x0207` | S_CANCEL_READY | Server → Client | Ready cancellation confirmed |
| `0x0208` | C_QUIT_LOBBY | Client → Server | Leave lobby |
| `0x0209` | S_QUIT_LOBBY_BROADCAST | Server → Broadcast | Player left lobby |
| `0x020A` | S_QUIT_LOBBY | Server → Client | Lobby exit confirmed |

### 6.3. Game Launch Payload Specifications

#### S_GAME_START (0x0202)
```
+---------------+--------+--------------------------------------+
| Field         | Type   | Description                          |
+---------------+--------+--------------------------------------+
| seed          | uint32 | RNG seed for deterministic spawns    |
| step_number   | uint32 | Starting level number                |
| checkpoint_id | uint32 | Spawn checkpoint ID                  |
+---------------+--------+--------------------------------------+
```

---

## 7. Phase 4: Gameplay (UDP)

### 7.1. Sequence Diagram - Game Loop

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │         ╔═══════════════════════════╗       │
    │         ║   GAME LOOP (60 Hz)       ║       │
    │         ╚═══════════════════════════╝       │
    │                                             │
    │  C_INPUT (0x1001)                           │
    │  [sequence_id, keys_bitmask, position]      │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Process all inputs   │
    │                      │ Update game state    │
    │                      │ Run physics/AI       │
    │                      │ Detect collisions    │
    │                      └──────────────────────┤
    │                                             │
    │  S_SNAPSHOT (0x1002)                        │
    │  [sequence_id, entity_count, entities[]]    │
    │<────────────────────────────────────────────│
    │                                             │
    │  ┌──────────────────┐                       │
    │  │ Reconcile state  │                       │
    │  │ Interpolate      │                       │
    │  │ Render frame     │                       │
    │  └──────────────────┘                       │
    │                                             │
    │  C_INPUT (next frame)                       │
    │────────────────────────────────────────────>│
    │                                             │
    │         ... loop continues ...              │
    │                                             │
```

### 7.2. Sequence Diagram - Combat Actions

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_SHOOT (0x1004)                           │
    │  [sequence_id, direction, weapon_type]      │
    │────────────────────────────────────────────>│
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Validate action      │
    │                      │ Create projectile    │
    │                      │ entity               │
    │                      └──────────────────────┤
    │                                             │
    │  S_ENTITY_SPAWN (0x1005)                    │
    │  [entity_id, type=projectile, pos, vel]     │
    │<────────────────────────────────────────────│
    │                                             │
    │         ... projectile travels ...          │
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Collision detected   │
    │                      │ with enemy           │
    │                      └──────────────────────┤
    │                                             │
    │  S_COLLISION (0x1011)                       │
    │  [entity1_id, entity2_id, impact_point]     │
    │<────────────────────────────────────────────│
    │                                             │
    │  S_DAMAGE (0x1007)                          │
    │  [entity_id, damage, remaining_hp]          │
    │<────────────────────────────────────────────│
    │                                             │
    │  S_ENTITY_DESTROY (0x1006)                  │
    │  [entity_id, reason=collision]              │
    │<────────────────────────────────────────────│
    │                                             │
    │  S_SCORE_UPDATE (0x100A)                    │
    │  [player_id, score, combo]                  │
    │<────────────────────────────────────────────│
    │                                             │
```

### 7.3. Sequence Diagram - Charged Shot

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  C_CHARGE_SHOT (0x100B)                     │
    │  [sequence_id, charge_level=1]              │
    │────────────────────────────────────────────>│
    │                                             │
    │         ... player holds button ...         │
    │                                             │
    │  C_CHARGE_SHOT (0x100B)                     │
    │  [sequence_id, charge_level=2]              │
    │────────────────────────────────────────────>│
    │                                             │
    │  C_CHARGE_SHOT (0x100B)                     │
    │  [sequence_id, charge_level=3]              │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_CHARGE_READY (0x100C)                    │
    │  [player_id, charge_level=3]                │
    │<────────────────────────────────────────────│
    │                                             │
    │  C_RELEASE_SHOT (0x100D)                    │
    │  [sequence_id]                              │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_ENTITY_SPAWN (0x1005)                    │
    │  [entity_id, type=charged_projectile, ...]  │
    │<────────────────────────────────────────────│
    │                                             │
```

### 7.4. Sequence Diagram - Force Module (R-Type Specific)

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  S_POWERUP_PICKUP (0x100E)                  │
    │  [player_id, powerup_id, type=force]        │
    │<────────────────────────────────────────────│
    │                                             │
    │         ... Force module attached ...       │
    │                                             │
    │  C_DETACH_FORCE (0x100F)                    │
    │  [sequence_id, detach=true]                 │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_FORCE_STATE (0x1010)                     │
    │  [player_id, attached=false, force_pos]     │
    │<────────────────────────────────────────────│
    │                                             │
    │         ... Force module flies ...          │
    │                                             │
    │  C_DETACH_FORCE (0x100F)                    │
    │  [sequence_id, detach=false]                │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_FORCE_STATE (0x1010)                     │
    │  [player_id, attached=true, ...]            │
    │<────────────────────────────────────────────│
    │                                             │
```

### 7.5. Gameplay Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x1001` | C_INPUT | Client → Server | Player input (30/60 Hz) |
| `0x1002` | S_SNAPSHOT | Server → Broadcast | Authoritative game state |
| `0x1003` | S_POSITION_CORRECTION | Server → Client | Anti-cheat position fix |
| `0x1004` | C_SHOOT | Client → Server | Fire weapon |
| `0x1005` | S_ENTITY_SPAWN | Server → Broadcast | New entity created |
| `0x1006` | S_ENTITY_DESTROY | Server → Broadcast | Entity removed |
| `0x1007` | S_DAMAGE | Server → Broadcast | Damage dealt |
| `0x1008` | C_USE_POWER | Client → Server | Activate special power |
| `0x1009` | S_WAVE_START | Server → Broadcast | New enemy wave |
| `0x100A` | S_SCORE_UPDATE | Server → Broadcast | Score change |
| `0x100B` | C_CHARGE_SHOT | Client → Server | Charge attack |
| `0x100C` | S_CHARGE_READY | Server → Broadcast | Charge complete |
| `0x100D` | C_RELEASE_SHOT | Client → Server | Release charged shot |
| `0x100E` | S_POWERUP_PICKUP | Server → Broadcast | Power-up collected |
| `0x100F` | C_DETACH_FORCE | Client → Server | Detach/attach Force module |
| `0x1010` | S_FORCE_STATE | Server → Broadcast | Force module state |
| `0x1011` | S_COLLISION | Server → Broadcast | Collision notification |
| `0x1012` | S_SHIELD_STATE | Server → Broadcast | Shield status |
| `0x1014` | S_ENEMY_BEHAVIOR | Server → Broadcast | Enemy pattern change |
| `0x1017` | S_WEAPON_UPGRADE | Server → Broadcast | Weapon level up |
| `0x1019` | C_SPECIAL_WEAPON | Client → Server | Use special weapon |
| `0x101A` | S_SPECIAL_WEAPON_USED | Server → Broadcast | Special weapon activated |
| `0x101B` | S_FORMATION_UPDATE | Server → Broadcast | Enemy formation update |

### 7.6. Gameplay Payload Specifications

#### C_INPUT (0x1001)
```
+-------------+--------+---------------------------------------+
| Field       | Type   | Description                           |
+-------------+--------+---------------------------------------+
| sequence_id | uint32 | Incremental input ID                  |
| keys        | uint16 | Bitmask of pressed keys               |
| position    | vector2| Client-predicted position             |
+-------------+--------+---------------------------------------+

Keys Bitmask:
+------+-------+
| Bit  | Key   |
+------+-------+
| 0    | UP    |
| 1    | DOWN  |
| 2    | LEFT  |
| 3    | RIGHT |
| 4    | SHOOT |
| 5    | POWER |
| ...  | ...   |
+------+-------+
```

#### S_SNAPSHOT (0x1002)
```
+--------------+----------+------------------------------------+
| Field        | Type     | Description                        |
+--------------+----------+------------------------------------+
| sequence_id  | uint32   | Last processed input ID            |
| entity_count | uint16   | Number of entities                 |
| entities     | struct[] | Array of entity_state              |
+--------------+----------+------------------------------------+

entity_state structure:
+-----------+--------+------------------------------------------+
| entity_id | uint32 | Unique entity identifier                 |
| type      | uint8  | Entity type (player, enemy, projectile)  |
| position  | vector2| Current position                         |
| hp        | uint16 | Health points (if applicable)            |
+-----------+--------+------------------------------------------+
```

#### S_ENTITY_SPAWN (0x1005)
```
+-------------+--------+----------------------------------------+
| Field       | Type   | Description                            |
+-------------+--------+----------------------------------------+
| entity_id   | uint32 | Unique entity identifier               |
| entity_type | uint8  | 0=enemy, 1=projectile, 2=bonus         |
| position    | vector2| Spawn position                         |
| velocity    | vector2| Initial velocity                       |
+-------------+--------+----------------------------------------+
```

#### S_ENEMY_BEHAVIOR (0x1014)
```
+-----------------+--------+------------------------------------+
| Field           | Type   | Description                        |
+-----------------+--------+------------------------------------+
| enemy_id        | uint32 | Enemy entity ID                    |
| behavior_pattern| uint8  | 0=straight, 1=zigzag, 2=circular,  |
|                 |        | 3=kamikaze                         |
| target_position | vector2| Target position (if applicable)    |
+-----------------+--------+------------------------------------+
```

---

## 8. Phase 5: Communication (Mixed)

### 8.1. Sequence Diagram - Text Chat

```
┌──────────┐                              ┌────────┐              ┌──────────┐
│ Player A │                              │ Server │              │ Player B │
└────┬─────┘                              └───┬────┘              └────┬─────┘
     │                                        │                        │
     │  C_CHAT_MSG (0x3001) [TCP]             │                        │
     │  [message]                             │                        │
     │───────────────────────────────────────>│                        │
     │                                        │                        │
     │                 ┌──────────────────────┤                        │
     │                 │ Filter profanity     │                        │
     │                 │ Validate length      │                        │
     │                 └──────────────────────┤                        │
     │                                        │                        │
     │  S_CHAT_MSG (0x3002) [TCP]             │  S_CHAT_MSG [TCP]      │
     │  [player_name, filtered_message]       │  [player_name, msg]    │
     │<───────────────────────────────────────│───────────────────────>│
     │                                        │  (broadcast)           │
     │                                        │                        │
```

### 8.2. Sequence Diagram - Voice Chat (VoIP)

```
┌──────────┐                              ┌────────┐              ┌──────────┐
│ Player A │                              │ Server │              │ Player B │
└────┬─────┘                              └───┬────┘              └────┬─────┘
     │                                        │                        │
     │  C_VOICE_PACKET (0x4001) [UDP]         │                        │
     │  [player_id, audio_data_opus]          │                        │
     │───────────────────────────────────────>│                        │
     │                                        │                        │
     │                                        │  S_VOICE_RELAY [UDP]   │
     │                                        │  (0x4002)              │
     │                                        │  [speaker_id, audio]   │
     │                                        │───────────────────────>│
     │                                        │                        │
     │  S_VOICE_ACTIVITY (0x4005) [UDP]       │  S_VOICE_ACTIVITY      │
     │  [player_id, is_speaking=true, vol]    │  [UDP]                 │
     │<───────────────────────────────────────│───────────────────────>│
     │                                        │  (broadcast)           │
     │                                        │                        │
```

### 8.3. Communication Messages Reference

#### Text Chat (TCP)

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x3001` | C_CHAT_MSG | Client → Server | Send chat message |
| `0x3002` | S_CHAT_MSG | Server → Broadcast | Relay chat message |
| `0x3003` | C_TEAM_CHAT | Client → Server | Team-only message |
| `0x3004` | S_TEAM_CHAT | Server → Team | Relay team message |
| `0x3005` | C_WHISPER | Client → Server | Private message |
| `0x3006` | S_WHISPER | Server → Target | Relay private message |
| `0x3008` | S_SYSTEM_MESSAGE | Server → Broadcast | System notification |
| `0x3009` | C_CHAT_FILTER_SETTINGS | Client → Server | Chat preferences |

#### Voice Chat (UDP/TCP)

| Packet ID | Name | Direction | Protocol | Description |
| --- | --- | --- | --- | --- |
| `0x4001` | C_VOICE_PACKET | Client → Server | UDP | Audio data (Opus) |
| `0x4002` | S_VOICE_RELAY | Server → Broadcast | UDP | Relay audio |
| `0x4003` | C_VOICE_MUTE | Client → Server | TCP | Mute player |
| `0x4004` | C_VOICE_SETTINGS | Client → Server | TCP | Voice preferences |
| `0x4005` | S_VOICE_ACTIVITY | Server → Broadcast | UDP | Speaking indicator |

---

## 9. Phase 6: Critical Game Events (TCP)

### 9.1. Sequence Diagram - Boss Fight

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  S_WAVE_START (0x1009)                      │
    │  [wave_number, enemy_count, boss_present=1] │
    │<────────────────────────────────────────────│
    │                                             │
    │  S_BOSS_SPAWN (0x5003)                      │
    │  [boss_id, boss_data{hp, phase}]            │
    │<────────────────────────────────────────────│
    │                                             │
    │         ... combat ...                      │
    │                                             │
    │  S_BOSS_PHASE_CHANGE (0x5007)               │
    │  [boss_id, new_phase=2, remaining_hp]       │
    │<────────────────────────────────────────────│
    │                                             │
    │         ... combat continues ...            │
    │                                             │
    │  S_BOSS_PHASE_CHANGE (0x5007)               │
    │  [boss_id, new_phase=3, remaining_hp]       │
    │<────────────────────────────────────────────│
    │                                             │
    │         ... final phase ...                 │
    │                                             │
    │  S_BOSS_DEFEATED (0x5008)                   │
    │  [boss_id, killer_id, reward_score]         │
    │<────────────────────────────────────────────│
    │                                             │
    │  S_LEVEL_COMPLETE (0x5006)                  │
    │  [level_number, completion_time, bonus]     │
    │<────────────────────────────────────────────│
    │                                             │
```

### 9.2. Sequence Diagram - Player Death & Respawn

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │                      ┌──────────────────────┤
    │                      │ Player collision     │
    │                      │ with enemy/bullet    │
    │                      └──────────────────────┤
    │                                             │
    │  S_PLAYER_DEATH (0x5001)                    │
    │  [player_id, lives_remaining]               │
    │<────────────────────────────────────────────│
    │                                             │
    │         if lives_remaining > 0:             │
    │                                             │
    │  C_RESPAWN_REQUEST (0x5009)                 │
    │  [checkpoint_id]                            │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_RESPAWN (0x500A)                         │
    │  [player_id, spawn_pos, invuln_time]        │
    │<────────────────────────────────────────────│
    │                                             │
    │         if lives_remaining == 0:            │
    │                                             │
    │  S_TEAM_WIPE (0x500B)                       │
    │  [checkpoint_id, continue_available]        │
    │<────────────────────────────────────────────│
    │                                             │
    │  C_CONTINUE (0x500C)                        │
    │  [use_continue=true]                        │
    │────────────────────────────────────────────>│
    │                                             │
    │  S_CONTINUE_RESULT (0x500D)                 │
    │  [success, continues_remaining]             │
    │<────────────────────────────────────────────│
    │                                             │
```

### 9.3. Sequence Diagram - Synchronization Check

```
┌────────┐                                    ┌────────┐
│ Client │                                    │ Server │
└───┬────┘                                    └───┬────┘
    │                                             │
    │  S_SYNC_CHECK (0x5020)                      │
    │  [game_state_hash, timestamp]               │
    │<────────────────────────────────────────────│
    │                                             │
    │  ┌──────────────────┐                       │
    │  │ Calculate local  │                       │
    │  │ state hash       │                       │
    │  └──────────────────┘                       │
    │                                             │
    │  C_SYNC_RESPONSE (0x5021)                   │
    │  [client_state_hash, desync_detected]       │
    │────────────────────────────────────────────>│
    │                                             │
    │         if desync detected:                 │
    │                                             │
    │  S_FORCE_RESYNC (0x5022)                    │
    │  [full_game_state_blob]                     │
    │<────────────────────────────────────────────│
    │                                             │
```

### 9.4. Sequence Diagram - Pause & Resume

```
┌──────────┐                              ┌────────┐              ┌──────────┐
│ Player A │                              │ Server │              │ Player B │
└────┬─────┘                              └───┬────┘              └────┬─────┘
     │                                        │                        │
     │  (Player A pauses game)                │                        │
     │                                        │                        │
     │  S_PAUSE_GAME (0x5013)                 │  S_PAUSE_GAME          │
     │  [paused_by=A, reason]                 │  [paused_by=A, reason] │
     │<───────────────────────────────────────│───────────────────────>│
     │                                        │  (broadcast)           │
     │                                        │                        │
     │         ... game paused ...            │                        │
     │                                        │                        │
     │  C_RESUME_GAME (0x5014)                │                        │
     │────────────────────────────────────────>                        │
     │                                        │                        │
     │  S_RESUME_GAME (0x5015)                │  S_RESUME_GAME         │
     │  [countdown=3]                         │  [countdown=3]         │
     │<───────────────────────────────────────│───────────────────────>│
     │                                        │  (broadcast)           │
     │                                        │                        │
     │         ... 3, 2, 1, GO! ...           │                        │
     │                                        │                        │
```

### 9.5. Critical Events Messages Reference

| Packet ID | Name | Direction | Description |
| --- | --- | --- | --- |
| `0x5001` | S_PLAYER_DEATH | Server → Broadcast | Player died |
| `0x5002` | S_CHECKPOINT | Server → Broadcast | Checkpoint reached |
| `0x5003` | S_BOSS_SPAWN | Server → Broadcast | Boss appeared |
| `0x5004` | S_GAME_OVER | Server → Broadcast | Game ended |
| `0x5005` | S_WARNING | Server → Client | Warning message |
| `0x5006` | S_LEVEL_COMPLETE | Server → Broadcast | Level finished |
| `0x5007` | S_BOSS_PHASE_CHANGE | Server → Broadcast | Boss phase change |
| `0x5008` | S_BOSS_DEFEATED | Server → Broadcast | Boss killed |
| `0x5009` | C_RESPAWN_REQUEST | Client → Server | Request respawn |
| `0x500A` | S_RESPAWN | Server → Broadcast | Player respawned |
| `0x500B` | S_TEAM_WIPE | Server → Broadcast | All players dead |
| `0x500C` | C_CONTINUE | Client → Server | Use continue |
| `0x500D` | S_CONTINUE_RESULT | Server → Broadcast | Continue result |
| `0x5010` | S_LEADERBOARD_UPDATE | Server → Client | Leaderboard data |
| `0x5011` | C_REQUEST_STATS | Client → Server | Request statistics |
| `0x5012` | S_PLAYER_STATS | Server → Client | Player statistics |
| `0x5013` | S_PAUSE_GAME | Server → Broadcast | Game paused |
| `0x5014` | C_RESUME_GAME | Client → Server | Request resume |
| `0x5015` | S_RESUME_GAME | Server → Broadcast | Game resuming |
| `0x5016` | S_PLAYER_TIMEOUT | Server → Broadcast | Player timed out |
| `0x5017` | S_PLAYER_RECONNECTED | Server → Broadcast | Player reconnected |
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
| `blob` | variable | Length-prefixed binary data |

### 10.2. Composite Types

#### vector2
```
+-------+-------+--------+
| Field | Type  | Offset |
+-------+-------+--------+
| x     | float | 0      |
| y     | float | 4      |
+-------+-------+--------+
Total: 8 bytes
```

#### player_info
```
+-------------+--------+--------+
| Field       | Type   | Offset |
+-------------+--------+--------+
| player_id   | uint32 | 0      |
| player_name | string | 4      |
| level       | uint16 | var    |
| is_ready    | bool   | var    |
+-------------+--------+--------+
```

#### entity_state
```
+-----------+--------+--------+
| Field     | Type   | Offset |
+-----------+--------+--------+
| entity_id | uint32 | 0      |
| type      | uint8  | 4      |
| position  | vector2| 5      |
| hp        | uint16 | 13     |
+-----------+--------+--------+
Total: 15 bytes
```

#### room_info
```
+--------------+--------+--------+
| Field        | Type   | Offset |
+--------------+--------+--------+
| room_id      | uint32 | 0      |
| room_name    | string | 4      |
| player_count | uint8  | var    |
| max_players  | uint8  | var    |
+--------------+--------+--------+
```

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
| `0x05` | GAME_ENDED | Game no longer active |
| `0x06` | SLOT_TAKEN | Player slot occupied |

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
| **Encrypted Transport** | TLS for TCP channel (recommended) |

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
| :--- | :--- |
| [[Technical-ECS]] | Detailed ECS implementation and API reference |
| [[Technical-Client]] | Client architecture and rendering pipeline |
| [[Technical-Server]] | Server architecture and game logic |
| [[Cahier-des-Charges]] | Project requirements and specifications |
| [[Build-Guide]] | Build instructions and dependencies |
| [[Contributing-Guide]] | Contribution guidelines and code style |
