# RFC R-Type Network Protocol Specification

```
Network Working Group                                     R-Type Project
Request for Comments: RTYPE-001                           Epitech 2025-2026
Category: Standards Track                                 January 2026
```

---

## Status of This Memo

This document specifies the R-Type multiplayer game network protocol for the Epitech R-Type project. Distribution of this memo is unlimited.

---

## Abstract

This document describes the R-Type Binary Network Protocol (RBNP), a custom application-layer protocol designed for real-time multiplayer gameplay synchronization. The protocol operates over both TCP and UDP transport layers. This specification is implementation-agnostic and can be implemented in any programming language.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Terminology](#2-terminology)
3. [Protocol Overview](#3-protocol-overview)
4. [Message Format](#4-message-format)
5. [Transport Layer](#5-transport-layer)
6. [Connection Establishment](#6-connection-establishment)
7. [Authentication](#7-authentication)
8. [Lobby Management](#8-lobby-management)
9. [Game Session](#9-game-session)
10. [ECS Synchronization](#10-ecs-synchronization)
11. [Voice Communication](#11-voice-communication)
12. [Error Handling](#12-error-handling)
13. [Security Considerations](#13-security-considerations)

---

## 1. Introduction

The R-Type Network Protocol is designed to support a multiplayer Shoot 'em up game with the following requirements:

- **Low latency**: Real-time gameplay demands minimal network delay
- **Reliability**: Critical game events must not be lost
- **State synchronization**: Server-authoritative ECS (Entity Component System) model
- **Scalability**: Support for multiple concurrent game lobbies

### 1.1. Design Goals

1. Minimize bandwidth usage through binary serialization
2. Provide both reliable (TCP) and unreliable (UDP) transport paths
3. Support client prediction with server reconciliation
4. Enable voice chat within game lobbies

---

## 2. Terminology

| Term | Definition |
|------|------------|
| **Client** | A player's game instance connecting to the server |
| **Server** | The authoritative game host managing all lobbies and game sessions |
| **Lobby** | A waiting room where players gather before a game session |
| **ECS** | Entity Component System - the game's architecture pattern |
| **GUID** | Globally Unique Identifier for network entities |
| **Tick** | A discrete game simulation timestep |

### 2.1. Packet Direction Naming Convention

- `C_*` : Client-to-Server packets (e.g., `C_LOGIN`, `C_INPUT`)
- `S_*` : Server-to-Client packets (e.g., `S_LOGIN_OK`, `S_SNAPSHOT`)

---

## 3. Protocol Overview

### 3.1. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        SERVER                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Network   │  │    Lobby    │  │   Game Engine       │ │
│  │   Manager   │◄─┤   Manager   │◄─┤   (ECS Authority)   │ │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘ │
│         │                                                    │
│    TCP + UDP                                                │
│         │                                                    │
└─────────┼───────────────────────────────────────────────────┘
          │
          │  (Internet / LAN)
          │
┌─────────┴───────────────────────────────────────────────────┐
│                        CLIENT                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Network   │  │    Game     │  │   Render Engine     │ │
│  │   Manager   │──┤   Engine    │──┤   (SFML Display)    │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 3.2. Client State Machine

```
                    ┌───────────────────┐
                    │       NONE        │
                    └─────────┬─────────┘
                              │ C_CONNECTION
                              ▼
                    ┌───────────────────┐
                    │  WAITING_UDP_PING │
                    └─────────┬─────────┘
                              │ C_CONFIRM_UDP
                              ▼
                    ┌───────────────────┐
                    │    CONNECTED      │
                    └─────────┬─────────┘
                              │ C_LOGIN / C_REGISTER / C_LOGIN_ANONYMOUS
                              ▼
                    ┌───────────────────┐
                    │    LOGGED_IN      │◄────────┐
                    └─────────┬─────────┘         │
                              │ C_JOIN_ROOM       │ C_ROOM_LEAVE
                              ▼                   │
                    ┌───────────────────┐         │
                    │     IN_LOBBY      │─────────┘
                    └─────────┬─────────┘
                              │ C_READY
                              ▼
                    ┌───────────────────┐
                    │      READY        │
                    └─────────┬─────────┘
                              │ C_GAME_START (host only, all ready)
                              ▼
                    ┌───────────────────┐
                    │     IN_GAME       │
                    └───────────────────┘
```

---

## 4. Message Format

### 4.1. Message Header

All messages share a common header structure. The header MUST be tightly packed with no padding between fields (1-byte alignment).

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Magic Value                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          User ID                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            Tick                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Event ID                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Body Size                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Field | Size | Description |
|-------|------|-------------|
| `magic_value` | 4 bytes | Constant `0xDEADBEEF` for packet validation |
| `user_id` | 4 bytes | Client identifier assigned by server |
| `tick` | 4 bytes | Game simulation tick number |
| `id` | 4 bytes | Event type identifier (GameEvents enum) |
| `size` | 4 bytes | Body length in bytes |

**Total Header Size: 20 bytes**

### 4.2. Message Body

The message body follows the header and contains serialized payload data. The body uses a **LIFO (Last-In-First-Out) stack-based serialization** model:

```
Serialization (push order):
  PUSH field1   // pushed first (at beginning of buffer)
  PUSH field2   // pushed second
  PUSH field3   // pushed last (at end of buffer)

Deserialization (pop order - REVERSE):
  POP field3    // popped first (from end of buffer)
  POP field2    // popped second
  POP field1    // popped last (from beginning of buffer)
```

> [!IMPORTANT]
> When implementing message serialization, fields MUST be deserialized in **reverse order** of serialization.

### 4.3. Maximum Message Size

| Constraint | Value |
|------------|-------|
| Maximum body size | 1 MiB (1,048,576 bytes) |
| Maximum component packet data | 256 KiB |

---

## 5. Transport Layer

### 5.1. Dual-Socket Architecture

The protocol uses **two concurrent transport channels**:

| Transport | Port | Usage |
|-----------|------|-------|
| TCP | Configurable (default: 4040) | Reliable messages (authentication, lobby, game events) |
| UDP | Same as TCP | Real-time data (game snapshots, input, voice) |

### 5.2. TCP Events (Reliable)

These events are transmitted via TCP to guarantee delivery:

```
S_REGISTER_OK, S_LOGIN_OK, S_LOGIN_KO, S_ROOMS_LIST, S_ROOM_JOINED,
S_ROOM_NOT_JOINED, S_CONFIRM_NEW_LOBBY, S_PLAYER_JOINED, S_ROOM_LEAVE,
S_READY_RETURN, S_CANCEL_READY_BROADCAST, S_GAME_START, S_SEND_ID,
S_CONFIRM_UDP, S_TEAM_CHAT, S_RETURN_TO_LOBBY, S_GAME_OVER, S_PLAYER_DEATH
```

### 5.3. UDP Events (Real-time)

These events use UDP for minimal latency:

```
S_SNAPSHOT, S_VOICE_RELAY, C_INPUT, C_VOICE_PACKET
```

### 5.4. Packet Ordering for UDP

UDP packets include a `tick` field in the header for ordering. The client MUST maintain a mapping of last received tick per entity GUID to discard stale packets:

```
IF packet_tick < last_received_tick[entity_guid] THEN
    DISCARD packet (outdated)
ELSE
    last_received_tick[entity_guid] = packet_tick
    PROCESS packet
ENDIF
```

---

## 6. Connection Establishment

### 6.1. Initial Connection Sequence

```
Client                                                  Server
   |                                                       |
   |  ──────────── TCP Connect ──────────────────────────► |
   |                                                       |
   |  ◄──────────── S_SEND_ID (client_id) ──────────────── |
   |  ◄──────────── S_CONFIRM_UDP (client_id) ──────────── |
   |                                                       |
   |  ──────────── C_CONFIRM_UDP ────────────────────────► |
   |                                                       |
   |        [Client state: CONNECTED]                      |
```

### 6.2. S_SEND_ID Packet

Sent immediately upon TCP connection acceptance.

**Payload:**
```
client_id : UINT32   // Unique client identifier
```

### 6.3. UDP Confirmation Handshake

The server sends `S_CONFIRM_UDP` to trigger the client to respond with a UDP packet, establishing the UDP endpoint mapping.

---

## 7. Authentication

### 7.1. Authentication Methods

The protocol supports three authentication methods:

| Method | Event | Persistence |
|--------|-------|-------------|
| Registration | `C_REGISTER` | Creates new account with token |
| Login | `C_LOGIN` | Uses username/password |
| Token Login | `C_LOGIN_TOKEN` | Uses saved authentication token |
| Anonymous | `C_LOGIN_ANONYMOUS` | Guest mode, no persistence |

### 7.2. Registration Flow

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_REGISTER ───────────────────────────► |
   |              (username[32], password[32])             |
   |                                                       |
   |  ◄──────────── S_REGISTER_OK ─────────────────────── |
   |              (token[32])                              |
```

**C_REGISTER Payload:**
```
connection_info:
    username : STRING[32]    // Fixed-size, null-padded
    password : STRING[32]    // Fixed-size, null-padded
```

### 7.3. Login Flow

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_LOGIN ──────────────────────────────► |
   |              (username[32], password[32])             |
   |                                                       |
   |  ◄──────────── S_LOGIN_OK ────────────────────────── |
   |              (token[32])                              |
   |                                                       |
   |  ─── OR ───                                           |
   |                                                       |
   |  ◄──────────── S_LOGIN_KO ────────────────────────── |
```

### 7.4. Anonymous Login

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_LOGIN_ANONYMOUS ────────────────────► |
   |              (empty payload)                          |
   |                                                       |
   |  ◄──────────── S_LOGIN_OK ────────────────────────── |
   |              (empty token)                            |
   |              [username = "Guest_<client_id>"]         |
```

---

## 8. Lobby Management

### 8.1. Lobby Data Structures

**lobby_info (for listing):**
```
lobby_info:
    id                  : UINT32       // Lobby unique identifier
    name                : STRING[32]   // Lobby display name
    nbConnectedPlayers  : UINT32       // Current player count
    maxPlayers          : UINT32       // Maximum capacity (default: 4)
    state               : UINT32       // 0=WAITING_FOR_PLAYERS, 1=IN_GAME
```

**lobby_in_info (for joining):**
```
lobby_in_info:
    id          : UINT32           // Lobby unique identifier
    name        : STRING[32]       // Lobby display name
    id_player   : LIST<UINT32>     // Variable-length list of player IDs
    nbPlayers   : UINT32           // Number of players
    hostId      : UINT32           // Owner's client ID
```

### 8.2. List Lobbies

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_LIST_ROOMS ─────────────────────────► |
   |                                                       |
   |  ◄──────────── S_ROOMS_LIST ────────────────────────  |
   |              (nb_lobbys, lobby_info[])                |
```

**S_ROOMS_LIST Serialization Order:**
```
Server (serialization):
    FOR EACH lobby IN lobbys:
        PUSH lobby_info
    PUSH nb_lobbys

Client (deserialization):
    POP nb_lobbys
    FOR i FROM 0 TO nb_lobbys-1:
        POP lobby_info
```

### 8.3. Create Lobby

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_NEW_LOBBY ──────────────────────────► |
   |              (lobby_name[32])                         |
   |                                                       |
   |  ◄──────────── S_CONFIRM_NEW_LOBBY ─────────────────  |
   |              (lobby_name[32])                         |
   |  ◄──────────── S_PLAYER_JOINED ─────────────────────  |
   |              (player struct: host)                    |
```

### 8.4. Join Lobby

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_JOIN_ROOM ──────────────────────────► |
   |              (lobby_id: uint32_t)                     |
   |                                                       |
   |  ◄──────────── S_PLAYER_JOINED (existing player 1) ─  |
   |  ◄──────────── S_PLAYER_JOINED (existing player 2) ─  |
   |              ...                                      |
   |  ◄──────────── S_ROOM_JOINED ───────────────────────  |
   |              (lobby_in_info)                          |
   |                                                       |
   |  [Broadcast to all lobby members:]                    |
   |  ◄──────────── S_PLAYER_JOINED (new player) ────────  |
```

**player structure:**
```
player:
    id       : UINT32       // Player's client ID
    username : STRING[32]   // Player's display name
```

### 8.5. Leave Lobby

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_ROOM_LEAVE ─────────────────────────► |
   |              (lobby_id: uint32_t)                     |
   |                                                       |
   |  ◄──────────── S_ROOM_LEAVE ────────────────────────  |
   |                                                       |
   |  [Broadcast to remaining members:]                    |
   |  [Other]◄────── S_PLAYER_LEAVE (client_id) ─────────  |
   |  [Other]◄────── S_NEW_HOST (new_host_id) ───────────  |
   |              (if leaving player was host)             |
```

### 8.6. Lobby Chat

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_TEAM_CHAT ──────────────────────────► |
   |              (message[256])                           |
   |                                                       |
   |  [Broadcast to all lobby members:]                    |
   |  ◄──────────── S_TEAM_CHAT ─────────────────────────  |
   |              (chat_message struct)                    |
```

**chat_message structure:**
```
chat_message:
    sender_id   : UINT32       // Sender's client ID
    sender_name : STRING[32]   // Sender's display name
    message     : STRING[256]  // Message content
```

---

## 9. Game Session

### 9.1. Ready State

```
Client                                                  Server
   |                                                       |
   |  ──────────── C_READY ──────────────────────────────► |
   |              (lobby_id: uint32_t)                     |
   |                                                       |
   |  [Broadcast to lobby:]                                |
   |  ◄──────────── S_READY_RETURN (client_id) ──────────  |
```

**Cancel Ready:**
```
Client                                                  Server
   |                                                       |
   |  ──────────── C_CANCEL_READY ───────────────────────► |
   |                                                       |
   |  [Broadcast to lobby:]                                |
   |  ◄──────────── S_CANCEL_READY_BROADCAST (client_id) ─ |
```

### 9.2. Game Start

Only the lobby host can start the game, and all players must be ready.

```
Host                                                    Server
   |                                                       |
   |  ──────────── C_GAME_START ─────────────────────────► |
   |                                                       |
   |  [Validation checks:]                                 |
   |  - Sender is host                                     |
   |  - All players in READY state                         |
   |                                                       |
   |  [On success - Broadcast to lobby:]                   |
   |  ◄──────────── S_GAME_START ────────────────────────  |
   |                                                       |
   |  [On failure:]                                        |
   |  ◄──────────── S_GAME_START_KO ─────────────────────  |
```

### 9.3. Player Entity Assignment

After game start, the server assigns each player their controlled entity:

```
Server                                                  Client
   |                                                       |
   |  ──────────── S_ASSIGN_PLAYER_ENTITY ───────────────► |
   |              (entity_id: uint32_t)                    |
```

### 9.4. Player Input

Player input is sent via UDP for low latency:

```
Client                                                  Server
   |                                                       |
   |  ════════════ C_INPUT (UDP) ════════════════════════► |
   |              (ActionPacket)                           |
```

**ActionPacket Structure:**
```
ActionPacket:
    action_name  : STRING      // Action identifier (e.g., "MOVE_UP", "SHOOT")
    action_state : ActionState // Current state of the action

ActionState:
    pressed              : BOOL    // Currently held down
    justPressed          : BOOL    // Pressed this frame
    justReleased         : BOOL    // Released this frame
    holdTime             : FLOAT32 // Duration held (seconds)
    lastReleaseHoldTime  : FLOAT32 // Duration of last hold before release
```

### 9.5. Game Over

```
Server                                                  Client
   |                                                       |
   |  ──────────── S_GAME_OVER ──────────────────────────► |
   |              (GameOverPacket)                         |

GameOverPacket:
    victory      : BOOL          // TRUE = win, FALSE = loss
    player_count : UINT32        // Number of players in score list
    players      : PlayerScore[8] // Fixed array, max 8 players

PlayerScore:
    client_id : UINT32   // Player's client ID
    score     : INT32    // Player's final score
    is_alive  : BOOL     // TRUE if player survived
```

---

## 10. ECS Synchronization

### 10.1. Overview

The server is authoritative for all game state. Entity state is synchronized to clients via `S_SNAPSHOT` packets sent over UDP.

### 10.2. Component Packet Format

```
ComponentPacket:
    entity_guid    : UINT32        // Network entity identifier
    component_type : UINT32        // Component type identifier
    owner_id       : UINT32        // Owning player's client ID (0 = server)
    data_size      : UINT32        // Length of data field
    data           : BYTE[data_size] // Serialized component data
```

### 10.3. Network Identity

Each networked entity has a `NetworkIdentity` component:

```
NetworkIdentity:
    guid     : UINT32   // Unique network identifier
    ownerId  : UINT32   // Client ID of owner (0 = server-owned)
```

### 10.4. Synchronized Components

The following components are synchronized over the network:

| Component | Description |
|-----------|-------------|
| `TransformComponent` | Position (x, y), scale, rotation |
| `Velocity2D` | Velocity vector (vx, vy) |
| `HealthComponent` | Current HP, max HP |
| `Sprite2DComponent` | Texture, animation frames, z-index |
| `AnimatedSprite2D` | Animation clips, current frame, timing |
| `TagComponent` | Entity tags (e.g., "enemy", "player") |
| `TeamComponent` | Team affiliation (PLAYER, ENEMY) |
| `ShooterComponent` | Projectile type, fire rate, damage |
| `ChargedShotComponent` | Charge state, charge time |
| `ProjectileComponent` | Owner ID |
| `DamageOnCollision` | Damage value |
| `PatternComponent` | Movement pattern (waypoints, sinusoidal, etc.) |
| `BossComponent` | Boss state, phase, enrage status |
| `PodComponent` | Pod state, owner, firing |

### 10.5. Serialization Format

Components use a **length-prefixed binary serialization**:

```
Primitives:
    INT32, UINT32, FLOAT32  →  4 bytes (little-endian)
    BOOL                    →  1 byte (0x00 = false, 0x01 = true)

Strings:
    size    : UINT32        // Length of string in bytes
    data    : BYTE[size]    // Raw character data (no null terminator)

Lists/Arrays:
    count    : UINT32       // Number of elements
    elements : T[count]     // Serialized elements in order
```

### 10.6. Snapshot Packet Flow

```
Server                                                  Client
   |                                                       |
   |  (Each tick, for each modified entity/component)      |
   |                                                       |
   |  ════════════ S_SNAPSHOT (UDP) ═════════════════════► |
   |              ComponentPacket {                        |
   |                entity_guid,                           |
   |                component_type,                        |
   |                owner_id,                              |
   |                serialized_data                        |
   |              }                                        |
```

---

## 11. Voice Communication

### 11.1. Voice Packet Structure

```
voice_packet:
    sender_id       : UINT32      // Sender's client ID
    sequence_number : UINT32      // For ordering
    timestamp       : UINT32      // Capture timestamp (milliseconds)
    data_size       : UINT32      // Actual audio data length
    data            : BYTE[1024]  // Audio data (fixed buffer, zero-padded)
```

### 11.2. Voice Flow

```
Client A                  Server                      Client B
   |                          |                           |
   | ═══ C_VOICE_PACKET ═══►  |                           |
   |     (voice_packet)       |                           |
   |                          |  ═══ S_VOICE_RELAY ═══►   |
   |                          |      (voice_packet)       |
   |                          |                           |
```

Voice packets are relayed only to other players in the same lobby.

---

## 12. Error Handling

### 12.1. Packet Validation

The server validates all incoming packets. Validation results include:

```
PacketValidation (UINT8):
    0 = VALID
    1 = INVALID
    2 = UNAUTHORIZED
    3 = INVALID_PAYLOAD_SIZE
    4 = MALFORMED_PACKET
    5 = INVALID_EVENT
```

### 12.2. Validation Checks

1. **Magic Value**: Must equal `0xDEADBEEF`
2. **Event Type**: Must be a valid client event (C_* prefix)
3. **Header/Body Size Match**: `header.size == body.size()`
4. **Payload Constraints**: Event-specific size limits

### 12.3. Payload Size Constraints

| Event | Min Size | Max Size |
|-------|----------|----------|
| `C_REGISTER` | 64 bytes | 64 bytes |
| `C_LOGIN` | 64 bytes | 64 bytes |
| `C_LOGIN_TOKEN` | 5 bytes | 256 bytes |
| `C_JOIN_ROOM` | 4 bytes | 4 bytes |
| `C_NEW_LOBBY` | 5 bytes | 128 bytes |
| `C_INPUT` | 6 bytes | 256 bytes |
| `C_TEAM_CHAT` | 5 bytes | 1024 bytes |
| `C_VOICE_PACKET` | 1 byte | 8192 bytes |

### 12.4. Connection Timeout

- **In-game timeout**: Configurable (default: 15 seconds)
- **Pre-game timeout**: Disabled (no timeout in lobby)

---

## 13. Security Considerations

### 13.1. Current Measures

1. **Magic Value Validation**: Filters malformed packets
2. **Payload Size Limits**: Prevents buffer overflow attacks
3. **Server Authority**: Clients cannot directly modify game state
4. **Client ID Override**: Server always uses connection ID, not header claims

### 13.2. Recommendations for Production

> [!WARNING]
> The current implementation is suitable for educational purposes. Production deployments should consider:

1. **Encryption**: TLS for TCP, DTLS for UDP
2. **Password Hashing**: Use bcrypt/scrypt instead of plain storage
3. **Token Expiration**: Implement token TTL and refresh mechanism
4. **Rate Limiting**: Prevent packet flooding
5. **Input Validation**: Sanitize all string inputs
6. **Anti-Cheat**: Server-side validation of player actions

---

## Appendix A: GameEvents Enumeration

The Event ID field in the message header uses the following values (UINT32):

| Value | Event Name | Direction | Description |
|-------|------------|-----------|-------------|
| 0 | NONE | - | No event |
| 1 | ASK_UDP | S→C | Request UDP confirmation |
| 2 | ASK_LOG | S→C | Request authentication |
| 3 | C_CONNECTION | C→S | Initial connection |
| 4 | S_SEND_ID | S→C | Send client ID |
| 5 | C_PING_SERVER | C→S | Ping request |
| 6 | S_PING_SERVER | S→C | Ping response |
| 7 | C_REGISTER | C→S | Register new account |
| 8 | S_REGISTER_OK | S→C | Registration successful |
| 9 | S_REGISTER_KO | S→C | Registration failed |
| 10 | C_LOGIN | C→S | Login with credentials |
| 11 | C_LOGIN_TOKEN | C→S | Login with token |
| 12 | C_LOGIN_ANONYMOUS | C→S | Anonymous login |
| 13 | S_INVALID_TOKEN | S→C | Token invalid |
| 14 | S_LOGIN_OK | S→C | Login successful |
| 15 | S_LOGIN_KO | S→C | Login failed |
| 16 | C_DISCONNECT | C→S | Client disconnect |
| 17 | S_CONFIRM_UDP | S→C | Confirm UDP channel |
| 18 | C_CONFIRM_UDP | C→S | UDP confirmation reply |
| 19 | C_LIST_ROOMS | C→S | Request lobby list |
| 20 | S_ROOMS_LIST | S→C | Lobby list response |
| 21 | C_JOIN_ROOM | C→S | Join specific lobby |
| 22 | C_JOINT_RANDOM_LOBBY | C→S | Join random lobby |
| 23 | S_ROOM_JOINED | S→C | Lobby join successful |
| 24 | S_PLAYER_JOINED | S→C | Player joined lobby |
| 25 | S_ROOM_NOT_JOINED | S→C | Lobby join failed |
| 26 | C_ROOM_LEAVE | C→S | Leave lobby |
| 27 | S_PLAYER_LEAVE | S→C | Player left lobby |
| 28 | S_ROOM_LEAVE | S→C | Lobby leave confirmed |
| 29 | S_PLAYER_KICKED | S→C | Player was kicked |
| 30 | S_ROOM_KICKED | S→C | Kicked from lobby |
| 31 | S_NEW_HOST | S→C | New lobby host assigned |
| 32 | C_NEW_LOBBY | C→S | Create new lobby |
| 33 | S_CONFIRM_NEW_LOBBY | S→C | Lobby creation confirmed |
| 34 | C_READY | C→S | Player ready |
| 35 | S_READY_RETURN | S→C | Ready state broadcast |
| 36 | C_GAME_START | C→S | Start game (host only) |
| 37 | S_GAME_START | S→C | Game starting |
| 38 | S_GAME_START_KO | S→C | Game start failed |
| 39 | S_ASSIGN_PLAYER_ENTITY | S→C | Assign player entity |
| 40 | C_CANCEL_READY | C→S | Cancel ready state |
| 41 | S_CANCEL_READY_BROADCAST | S→C | Ready cancelled broadcast |
| 42 | C_INPUT | C→S | Player input (UDP) |
| 43 | S_SNAPSHOT | S→C | Entity state update (UDP) |
| 44 | C_TEAM_CHAT | C→S | Chat message |
| 45 | S_TEAM_CHAT | S→C | Chat broadcast |
| 46 | C_VOICE_PACKET | C→S | Voice data (UDP) |
| 47 | S_VOICE_RELAY | S→C | Voice relay (UDP) |
| 48 | S_PLAYER_DEATH | S→C | Player died |
| 49 | S_ENTITY_DESTROY | S→C | Entity destroyed |
| 50 | S_SCORE_UPDATE | S→C | Score update |
| 51 | S_GAME_OVER | S→C | Game ended |
| 52 | S_RETURN_TO_LOBBY | S→C | Return to lobby |

---

## Appendix B: References

- [Entity Component System Pattern](https://en.wikipedia.org/wiki/Entity_component_system)
- [RFC 793 - TCP Protocol](https://tools.ietf.org/html/rfc793)
- [RFC 768 - UDP Protocol](https://tools.ietf.org/html/rfc768)

---


**Document Version**: 1.0  
**Last Updated**: January 2026
