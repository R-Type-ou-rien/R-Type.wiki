# Technical Documentation - Network Protocol

## Overview

The **R-Type Game Network Protocol (RGNP) v2.0** specifies a hybrid communication architecture combining TCP and UDP channels for multiplayer gameplay.

---

## Core Architecture

### Transport Channels

| Channel | Protocol | Port | Purpose |
|---------|----------|------|---------|
| Control | TCP | 8000 | Authentication, lobby management, chat |
| Real-Time | UDP | 7777 | Gameplay state, voice communication |

### Why Hybrid?

| Aspect | TCP | UDP |
|--------|-----|-----|
| Reliability | Guaranteed delivery | Best-effort |
| Ordering | In-order | Out-of-order possible |
| Latency | Higher (ACKs) | Lower |
| Use case | Critical data | Real-time updates |

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT                              │
├────────────────────────┬────────────────────────────────────┤
│     TCP (Port 8000)    │         UDP (Port 7777)            │
│  • Login/Register      │  • Player Input (60 Hz)            │
│  • Lobby Operations    │  • Entity Updates                  │
│  • Chat Messages       │  • Position Snapshots              │
│  • Game Events         │  • Voice Packets                   │
└────────────────────────┴────────────────────────────────────┘
                         ↕ Network
┌─────────────────────────────────────────────────────────────┐
│                    AUTHORITATIVE SERVER                     │
│                                                             │
│  TCP Listener ←──────→ Game Logic ←──────→ UDP Listener    │
│   (Auth/Lobby)          (ECS)              (Gameplay)       │
└─────────────────────────────────────────────────────────────┘
```

---

## Packet Format

### Header Structure (10 bytes)

```
┌──────────┬───────────┬─────────────┬────────────────┐
│  Magic   │ Packet ID │ Sequence ID │ Payload Length │
│ (2 bytes)│ (2 bytes) │  (2 bytes)  │   (4 bytes)    │
└──────────┴───────────┴─────────────┴────────────────┘
```

| Field | Size | Description |
|-------|------|-------------|
| Magic | 2 bytes | `0x5254` ("RT" for R-Type) |
| Packet ID | 2 bytes | Message type identifier |
| Sequence ID | 2 bytes | For ordering/deduplication |
| Payload Length | 4 bytes | Body size in bytes |

### Data Standards

| Standard | Value |
|----------|-------|
| Byte Order | Big Endian |
| Text Encoding | UTF-8 |
| Max Packet Size | 1400 bytes |

---

## Six-Phase Communication Model

### Phase 1: Connection & Authentication (TCP)

Handles user registration, login, and session management.

| Packet ID | Name | Direction | Description |
|-----------|------|-----------|-------------|
| `0x0001` | C_CONNECT | C → S | Initial connection request |
| `0x0002` | S_CONNECT_ACK | S → C | Connection accepted |
| `0x0003` | C_REGISTER | C → S | Create new account |
| `0x0004` | S_REGISTER_RESULT | S → C | Registration result |
| `0x0005` | C_LOGIN | C → S | Login with credentials |
| `0x0006` | S_LOGIN_RESULT | S → C | Login result + session token |
| `0x0007` | C_ANONYMOUS_LOGIN | C → S | Guest login |
| `0x0008` | S_SESSION_TOKEN | S → C | Session token for reconnection |
| `0x0009` | C_LOGOUT | C → S | Disconnect cleanly |
| `0x000A` | S_DISCONNECT | S → C | Server-initiated disconnect |
| `0x000B` | C_HEARTBEAT | C → S | Keep-alive ping |

#### Login Packet Example

```cpp
// C_LOGIN (0x0005) payload
struct LoginPacket {
    uint8_t usernameLength;
    char username[usernameLength];
    uint8_t passwordHash[32];  // SHA-256
};

// S_LOGIN_RESULT (0x0006) payload
struct LoginResultPacket {
    uint8_t success;           // 0 = fail, 1 = success
    uint32_t playerId;         // Assigned player ID
    uint8_t tokenLength;
    char sessionToken[tokenLength];
};
```

### Phase 2: Lobby & Room Management (TCP)

Room listing, creation, joining, and management.

| Packet ID | Name | Direction | Description |
|-----------|------|-----------|-------------|
| `0x0101` | C_LIST_ROOMS | C → S | Request room list |
| `0x0102` | S_ROOM_LIST | S → C | Available rooms |
| `0x0103` | C_CREATE_ROOM | C → S | Create new room |
| `0x0104` | S_ROOM_CREATED | S → C | Room creation result |
| `0x0105` | C_JOIN_ROOM | C → S | Join existing room |
| `0x0106` | S_JOIN_RESULT | S → C | Join result |
| `0x0107` | C_LEAVE_ROOM | C → S | Leave current room |
| `0x0108` | S_PLAYER_JOINED | S → C | Player joined notification |
| `0x0109` | S_PLAYER_LEFT | S → C | Player left notification |
| `0x010A` | S_HOST_CHANGED | S → C | Host promotion |
| `0x010B` | C_KICK_PLAYER | C → S | Kick player (host only) |
| `0x010C` | S_KICKED | S → C | You were kicked |
| `0x0110` | C_QUICK_MATCH | C → S | Quick matchmaking |
| `0x0111` | S_MATCH_FOUND | S → C | Match found |

#### Room Structure

```cpp
struct RoomInfo {
    uint32_t roomId;
    char roomName[32];
    uint8_t currentPlayers;
    uint8_t maxPlayers;
    uint8_t gameMode;        // 0 = R-Type, 1 = Smash
    uint8_t isPrivate;
    uint8_t hostId;
};
```

### Phase 3: Game Launch (TCP)

Player readiness coordination before gameplay.

| Packet ID | Name | Direction | Description |
|-----------|------|-----------|-------------|
| `0x0201` | C_READY | C → S | Player ready |
| `0x0202` | C_UNREADY | C → S | Player not ready |
| `0x0203` | S_PLAYER_READY_STATE | S → C | Broadcast ready states |
| `0x0204` | S_GAME_STARTING | S → C | Countdown started |
| `0x0205` | S_GAME_START | S → C | Game begins |

### Phase 4: Gameplay (UDP)

Real-time game state synchronization.

| Packet ID | Name | Direction | Description |
|-----------|------|-----------|-------------|
| `0x1001` | C_PLAYER_INPUT | C → S | Player input actions |
| `0x1002` | S_GAME_STATE | S → C | Full game state snapshot |
| `0x1003` | S_ENTITY_SPAWN | S → C | Entity created |
| `0x1004` | S_ENTITY_DESTROY | S → C | Entity destroyed |
| `0x1005` | S_ENTITY_UPDATE | S → C | Entity component update |
| `0x1006` | S_PLAYER_POSITION | S → C | Player position correction |
| `0x1007` | C_PLAYER_ACTION | C → S | Special action (shoot, etc.) |
| `0x1008` | S_DAMAGE_EVENT | S → C | Damage applied |
| `0x1009` | S_DEATH_EVENT | S → C | Entity died |
| `0x100A` | S_RESPAWN | S → C | Player respawned |
| `0x100B` | S_POWERUP_COLLECTED | S → C | Powerup collected |
| `0x1010` | S_SCORE_UPDATE | S → C | Score changed |
| `0x1011` | S_LEVEL_TRANSITION | S → C | Level change |

#### Input Packet Structure

```cpp
// C_PLAYER_INPUT (0x1001)
struct PlayerInputPacket {
    uint32_t sequenceNumber;  // For reconciliation
    uint32_t timestamp;       // Client timestamp
    uint8_t inputFlags;       // Bitfield:
    // bit 0: up
    // bit 1: down
    // bit 2: left
    // bit 3: right
    // bit 4: shoot
    // bit 5: special
};
```

#### Entity Update Structure

```cpp
// S_ENTITY_UPDATE (0x1005)
struct EntityUpdatePacket {
    uint32_t entityId;
    uint8_t componentMask;    // Which components included
    // Variable length component data follows
};
```

### Phase 5: Communication (Mixed)

Text chat and voice communication.

| Packet ID | Name | Direction | Transport | Description |
|-----------|------|-----------|-----------|-------------|
| `0x2001` | C_CHAT_MESSAGE | C → S | TCP | Send chat message |
| `0x2002` | S_CHAT_MESSAGE | S → C | TCP | Broadcast chat |
| `0x2003` | C_VOICE_DATA | C → S | UDP | Voice audio chunk |
| `0x2004` | S_VOICE_DATA | S → C | UDP | Relay voice audio |

#### Voice Packet

```cpp
// Voice data uses Opus codec
struct VoicePacket {
    uint32_t playerId;
    uint16_t sequenceNumber;
    uint16_t dataLength;      // Max 4096 bytes
    uint8_t opusData[dataLength];
};
```

### Phase 6: Critical Events (TCP)

Boss encounters, level completion, game over.

| Packet ID | Name | Direction | Description |
|-----------|------|-----------|-------------|
| `0x3001` | S_BOSS_SPAWN | S → C | Boss appears |
| `0x3002` | S_BOSS_DEFEATED | S → C | Boss killed |
| `0x3003` | S_LEVEL_COMPLETE | S → C | Level finished |
| `0x3004` | S_GAME_OVER | S → C | Game ended |
| `0x3005` | S_VICTORY | S → C | Players won |
| `0x3006` | S_LEADERBOARD | S → C | Final scores |

---

## Synchronization Strategy

### Client-Side Prediction

```
Client Input at T0
      │
      ▼
┌─────────────────┐
│ Predict locally │ ← Apply input immediately
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Send to server  │ ← Store in pending inputs
└────────┬────────┘
         │
    (Network delay)
         │
         ▼
┌─────────────────┐
│ Server confirms │ ← At T0 + RTT
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile if   │ ← Compare prediction vs reality
│   different     │
└─────────────────┘
```

### Server Reconciliation

```cpp
// Server sends authoritative state
struct ReconciliationPacket {
    uint32_t lastProcessedInput;  // Client knows which inputs confirmed
    float serverX, serverY;        // Authoritative position
};

// Client reconciliation logic
void reconcile(ReconciliationPacket packet) {
    // Remove confirmed inputs
    while (!pendingInputs.empty() &&
           pendingInputs.front().seq <= packet.lastProcessedInput) {
        pendingInputs.pop();
    }

    // Reset to server state
    position = {packet.serverX, packet.serverY};

    // Re-apply unconfirmed inputs
    for (auto& input : pendingInputs) {
        applyInput(input);
    }
}
```

---

## Technical Parameters

| Parameter | Value |
|-----------|-------|
| Input send rate | 30-60 Hz |
| Server snapshot rate | 20-30 Hz |
| Maximum packet size | 1400 bytes |
| Session timeout | 10 seconds |
| Heartbeat interval | 5 seconds |
| Voice chunk max | 4 KB |
| Reconnection window | 30 seconds |

---

## Security Framework

### Server-Authoritative Model

> The server is the **single source of truth**. Clients only send inputs; the server decides outcomes.

### Security Measures

| Measure | Description |
|---------|-------------|
| Input validation | All client inputs checked for validity |
| Position correction | Server corrects impossible movements |
| Rate limiting | Max packets per second per client |
| Session tokens | Time-limited authentication tokens |
| Anti-speed hack | Server enforces movement speed limits |

### Rate Limits

```cpp
const int MAX_INPUTS_PER_SECOND = 60;
const int MAX_CHAT_PER_MINUTE = 30;
const int MAX_VOICE_PACKETS_PER_SECOND = 50;
```

---

## Error Codes

| Code | Name | Description |
|------|------|-------------|
| `0x00` | SUCCESS | Operation successful |
| `0x01` | INVALID_CREDENTIALS | Wrong username/password |
| `0x02` | ALREADY_LOGGED_IN | Account in use |
| `0x03` | ROOM_FULL | Cannot join room |
| `0x04` | ROOM_NOT_FOUND | Room doesn't exist |
| `0x05` | NOT_HOST | Action requires host |
| `0x06` | INVALID_STATE | Action not allowed now |
| `0x07` | RATE_LIMITED | Too many requests |
| `0x08` | SESSION_EXPIRED | Need to re-login |

---

## Implementation Files

| File | Purpose |
|------|---------|
| `src/Network/Network.hpp` | Protocol definitions, GameEvents enum |
| `src/Network/message.hpp` | Packet header/body structures |
| `src/Network/NetworkInterface/Connection.hpp` | Connection handling |
| `src/Network/NetworkInterface/ServerInterface.hpp` | Server networking |
| `src/Network/NetworkInterface/ClientInterface.hpp` | Client networking |
| `src/Network/Server/Server.cpp` | Server implementation |
| `src/Network/Client/Client.cpp` | Client implementation |
| `src/Engine/Core/NetworkEngine/` | Game-network integration |

---

## Packet ID Reference

### Quick Reference Table

| Range | Category | Transport |
|-------|----------|-----------|
| `0x0001-0x00FF` | Connection/Auth | TCP |
| `0x0100-0x01FF` | Lobby/Room | TCP |
| `0x0200-0x02FF` | Game Launch | TCP |
| `0x1000-0x1FFF` | Gameplay | UDP |
| `0x2000-0x2FFF` | Communication | Mixed |
| `0x3000-0x3FFF` | Critical Events | TCP |

### Naming Conventions

| Prefix | Meaning |
|--------|---------|
| `C_` | Client → Server |
| `S_` | Server → Client |
