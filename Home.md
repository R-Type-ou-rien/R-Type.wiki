# R-Type Platform Architecture

This document provides a comprehensive overview of the R-Type platform architecture, covering the system design, component interactions, network protocol, and game engine implementation details.

## System Overview

![Architecture Overview](overview.png)

The R-Type project is a networked multiplayer game inspired by the classic shoot'em up game. The architecture follows a client-server model with an Entity Component System (ECS) game engine, enabling real-time multiplayer gameplay with synchronized game states.

### Architecture Layers

The system is organized into distinct layers:

1. **Client Layer** - Game client with rendering, input handling, and local prediction
2. **Server Layer** - Authoritative game server managing game state and logic
3. **Network Layer** - UDP-based protocol for real-time communication and TCP for login
4. **Game Engine Layer** - Custom ECS engine shared between client and server
5. **Build System** - Cross-platform compilation with CMake

### Technology Stack

| Component | Technology | Purpose |
| --- | --- | --- |
| **Game Engine** | Custom ECS (C++) | Entity Component System for game logic |
| **Graphics** | SFML3.0 | 2D rendering and sprite management |
| **Networking** | Asio | UDP/TCP communication |
| **Build System** | CMake | Cross-platform build configuration |
| **Package Manager** | VCPKG | Dependency management |
| **Platform** | Linux / Windows | Target operating systems |

## Component Details

### Client Layer

#### Game Client

* **Key Features**:
  + Real-time 2D rendering with sprite animations
  + Input handling for player controls
  + Client-side prediction for smooth gameplay
  + Server reconciliation for authoritative state
  + Audio management for SFX and music
  + Menu system and UI rendering

#### Input System

* **Responsibilities**:
  + Keyboard/Controller input capture
  + Input buffering and event queuing
  + Key binding configuration
  + Local input processing before network send

### Server Layer

#### Game Server

* **Responsibilities**:
  + Authoritative game state management
  + Player connection handling
  + Game room/lobby management
  + Enemy spawning and AI logic
  + Collision detection and resolution
  + Score and progression tracking
  + Broadcasting state updates to clients

#### Room System

* **Function**: Multi-room game session management
* **Key Features**:
  + Dynamic room creation and destruction
  + Player matchmaking and assignment
  + Game state isolation per room
  + Configurable max players per room
  + Spectator support (if implemented)

### Game Engine Layer (ECS)

#### Entity Component System

The R-Type game engine uses an ECS architecture for flexible and performant game logic:

**Entities**
```
Entity = unique ID representing a game object
Examples: Player, Enemy, Bullet, PowerUp, Background
```

**Components** (Data containers)
```cpp
// Example components
struct Position { float x, y; };
struct Velocity { float dx, dy; };
struct Sprite { /* texture data */ };
struct Health { int current, max; };
struct Hitbox { float width, height; };
struct PlayerControlled { int player_id; };
struct Enemy { EnemyType type; };
struct Projectile { int damage; int owner_id; };
```

**Systems** (Logic processors)

| System | Purpose |
| --- | --- |
| **MovementSystem** | Updates positions based on velocities |
| **RenderSystem** | Draws entities with sprite components |
| **CollisionSystem** | Detects and resolves collisions |
| **InputSystem** | Processes player input |
| **AISystem** | Controls enemy behavior |
| **NetworkSystem** | Handles network synchronization |
| **AnimationSystem** | Updates sprite animations |
| **AudioSystem** | Plays sounds based on events |
| **........** | ............ |

### Network Layer

#### Network Protocol

* **Transport**: UDP for game state / TCP for reliable messages
* **Key Features**:
  + Packet serialization/deserialization
  + Sequence numbering for ordering
  + Client-side prediction
  + Server reconciliation
  + Interpolation for smooth rendering
  + Lag compensation

#### Packet Types

| Packet Type | Direction | Purpose |
| --- | --- | --- |
| `CONNECT` | Client → Server | Initial connection request |
| `CONNECT_ACK` | Server → Client | Connection confirmation |
| `DISCONNECT` | Bidirectional | Graceful disconnection |
| `INPUT` | Client → Server | Player input commands |
| `GAME_STATE` | Server → Client | Full/delta state update |
| `SPAWN_ENTITY` | Server → Client | New entity notification |
| `DESTROY_ENTITY` | Server → Client | Entity removal notification |
| `........` | ............ | ............ |

#### Packet Structure

```
+----------------+----------------+----------------+
|  Header (8B)   |   Type (2B)    |  Payload (var) |
+----------------+----------------+----------------+
|  Sequence #    |  Packet Type   |  Game Data     |
|  Timestamp     |                |  (serialized)  |
+----------------+----------------+----------------+
```

## Data Flow

### Game Loop Flow

```
Client                          Server
  |                               |
  |-- Input Packet -------------->|
  |                               |-- Process Input
  |                               |-- Update Game State
  |                               |-- Run Systems
  |<----------- State Update -----|
  |                               |
  |-- Reconcile State             |
  |-- Render Frame                |
  |                               |
```

### Connection Flow

1. Client initiates connection with `CONNECT` packet
2. Server validates and assigns player ID
3. Server sends `CONNECT_ACK` with player info and room state
4. Client receives initial game state
5. Game loop begins with input/state exchange
6. Disconnect handled gracefully or via timeout

### Entity Synchronization Flow

1. Server creates entity with components
2. Server broadcasts `SPAWN_ENTITY` with serialized data
3. Clients create local entity replica
4. Server broadcasts state updates at fixed tick rate
5. Clients interpolate between received states
6. On destruction, server broadcasts `DESTROY_ENTITY`

## Project Structure

```
r-type/
├── CMakeLists.txt              # Root CMake configuration
├── src/
│   ├── client/                 # Client application
│   │   ├── main.cpp
│   │   ├── Client.cpp/.hpp
│   │   ├── Rendering/          # Graphics subsystem
│   │   ├── Input/              # Input handling
│   │   └── Audio/              # Sound system
│   │
│   ├── server/                 # Server application
│   │   ├── main.cpp
│   │   ├── Server.cpp/.hpp
│   │   ├── Room/               # Room management
│   │   └── GameLogic/          # Server-side logic
│   │
│   ├── engine/                 # Shared ECS engine
│   │   ├── ECS/
│   │   │   ├── Entity.hpp
│   │   │   ├── Component.hpp
│   │   │   ├── System.hpp
│   │   │   └── Registry.hpp
│   │   ├── Components/         # All component definitions
│   │   └── Systems/            # All system implementations
│   │
│   ├── network/                # Network layer
│   │   ├── Protocol.hpp
│   │   ├── Packet.cpp/.hpp
│   │   ├── Client.cpp/.hpp
│   │   └── Server.cpp/.hpp
│   │
│   └── shared/                 # Shared utilities
│       ├── Types.hpp
│       └── Serialization.hpp
│
├── assets/                     # Game assets
│   ├── sprites/
│   ├── sounds/
│   └── fonts/
│
├── tests/                      # Unit tests
├── docs/                       # Documentation
└── build/                      # Build output
```

## Build System

### CMake Configuration

The project uses CMake for cross-platform builds:

```cmake
cmake_minimum_required(VERSION ........)
project(r-type)

# Build both client and server
add_subdirectory(src/client)
add_subdirectory(src/server)
add_subdirectory(src/engine)
add_subdirectory(src/network)
```

### Build Commands

```bash
# Configure
mkdir build && cd build
cmake ..

# Build all
cmake --build .

# Build specific target
cmake --build . --target r-type_client
cmake --build . --target r-type_server

# Run
./r-type_server [port]
./r-type_client [host] [port]
```

### Dependencies

| Dependency | Version | Purpose |
| --- | --- | --- |
| ............ | ........ | Graphics rendering |
| ............ | ........ | Audio playback |
| ............ | ........ | Networking |
| ............ | ........ | ............ |

## Network Architecture

### Client-Server Model

```
                    ┌─────────────┐
                    │   Server    │
                    │  (Authority)│
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
    ┌─────┴─────┐    ┌─────┴─────┐    ┌─────┴─────┐
    │  Client 1 │    │  Client 2 │    │  Client N │
    │ (Predict) │    │ (Predict) │    │ (Predict) │
    └───────────┘    └───────────┘    └───────────┘
```

### State Synchronization

* **Server Tick Rate**: .... Hz (updates per second)
* **Client Interpolation**: .... ms buffer
* **Input Send Rate**: .... Hz
* **Snapshot History**: Last .... states stored

### Lag Compensation

* **Client-Side Prediction**: Immediate local feedback
* **Server Reconciliation**: Correct prediction errors
* **Entity Interpolation**: Smooth remote entity movement
* **Input Buffering**: Handle network jitter

## Game Features

### Player Actions

| Action | Key/Input | Network Event |
| --- | --- | --- |
| Move Up | ............ | `INPUT_MOVE_UP` |
| Move Down | ............ | `INPUT_MOVE_DOWN` |
| Move Left | ............ | `INPUT_MOVE_LEFT` |
| Move Right | ............ | `INPUT_MOVE_RIGHT` |
| Shoot | ............ | `INPUT_SHOOT` |
| ............ | ............ | ............ |

### Enemy Types

| Enemy | Behavior | Points |
| --- | --- | --- |
| ............ | ............ | .... |
| ............ | ............ | .... |
| ............ | ............ | .... |

### Power-ups

| Power-up | Effect | Duration |
| --- | --- | --- |
| ............ | ............ | .... |
| ............ | ............ | .... |

## Testing Strategy

### Unit Tests

* **ECS Tests**: Component/System unit tests
* **Network Tests**: Packet serialization tests
* **Game Logic Tests**: Collision, damage calculation

### Integration Tests

* **Client-Server Communication**: Connection flow tests
* **Game Session Tests**: Full game loop validation

### Manual Testing

* **Gameplay Testing**: Multiplayer sessions
* **Stress Testing**: Multiple concurrent clients
* **Latency Testing**: Simulated network conditions

## CI/CD Pipeline

### Build Pipeline

```yaml
# Example GitHub Actions / GitLab CI structure
stages:
  - build
  - test
  - package

build:
  - cmake configuration
  - compile client and server
  - artifact generation

test:
  - unit tests execution
  - integration tests

package:
  - create release archives
  - upload artifacts
```

### Supported Platforms

| Platform | Compiler | Status |
| --- | --- | --- |
| Linux (Ubuntu) | GCC / Clang | ............ |
| Windows | MSVC / MinGW | ............ |
| macOS | Clang | ............ |

## Future Enhancements

* **........**: ............
* **........**: ............
* **........**: ............
* **........**: ............

---

# Network Protocol Specification

## Protocol Overview

![Network Protocol Overview](network_overview.png)

The R-Type network protocol is designed for real-time multiplayer gameplay with minimal latency.

## Connection Lifecycle

### Connection Establishment

```
Client                              Server
   |                                   |
   |---- CONNECT (client_info) ------->|
   |                                   |-- Validate
   |                                   |-- Assign Player ID
   |<--- CONNECT_ACK (player_id, state)|
   |                                   |
   |---- Ready for gameplay            |
```

### Disconnection

```
Client                              Server
   |                                   |
   |---- DISCONNECT ------------------>|
   |                                   |-- Cleanup player
   |                                   |-- Notify others
   |                                   |
   
   OR (timeout):
   
   Server detects no packets for N seconds
   Server removes player and notifies others
```

## Packet Definitions

### Header Format

```cpp
struct PacketHeader {
    uint32_t sequence;      // Packet sequence number
    uint32_t ack;           // Last received sequence
    uint32_t timestamp;     // Send timestamp (ms)
    uint16_t type;          // Packet type enum
    uint16_t size;          // Payload size
};
```

### Packet Types Enum

```cpp
enum class PacketType : uint16_t {
    CONNECT         = 0x0001,
    CONNECT_ACK     = 0x0002,
    DISCONNECT      = 0x0003,
    HEARTBEAT       = 0x0004,
    INPUT           = 0x0010,
    GAME_STATE      = 0x0020,
    SPAWN_ENTITY    = 0x0030,
    DESTROY_ENTITY  = 0x0031,
    // ........
};
```

## Serialization

### Binary Serialization Format

```cpp
// Serialize entity position
void serialize(const Position& pos, Buffer& buf) {
    buf.write<float>(pos.x);
    buf.write<float>(pos.y);
}

// Deserialize entity position
Position deserialize(Buffer& buf) {
    Position pos;
    pos.x = buf.read<float>();
    pos.y = buf.read<float>();
    return pos;
}
```

## Error Handling

| Error Code | Description | Recovery Action |
| --- | --- | --- |
| `ERR_CONN_REFUSED` | Server full or rejecting | Retry or notify user |
| `ERR_TIMEOUT` | No response from peer | Reconnect attempt |
| `ERR_VERSION_MISMATCH` | Protocol version differs | Update client/server |
| `........` | ............ | ............ |

## Security Considerations

* **Input Validation**: Server validates all client inputs
* **Rate Limiting**: Max packets per second per client
* **Checksum**: Packet integrity verification
* **Anti-Cheat**: Server-authoritative game state

---

# Related Documentation

* [[Database-Architecture|Database-Architecture]] - Save system and leaderboards (if applicable)
* [[ECS-Implementation|ECS-Implementation]] - Detailed ECS engine documentation
* [[Network-Protocol|Network-Protocol]] - Full protocol specification
* [[Client-Architecture|Client-Architecture]] - Client-specific implementation
* [[Server-Architecture|Server-Architecture]] - Server-specific implementation
* [[Build-Guide|Build-Guide]] - Build and installation instructions
* [[Contributing-Guide|Contributing-Guide]] - Contribution guidelines