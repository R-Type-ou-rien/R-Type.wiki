# R-Type Platform Architecture

This document provides a comprehensive overview of the R-Type platform architecture, covering the system design, component interactions, and high-level technical decisions. For detailed technical specifications, refer to the related documentation linked at the end.

## Project Overview

The R-Type project is a networked multiplayer game platform featuring **two distinct games**:

### 1. R-Type
A classic side-scrolling shooter inspired by the original R-Type arcade game. Players cooperate to fight through waves of enemies and bosses in a space environment.

### 2. Tu smash pas tu rentres pas (Fighting Game)
A platform fighting game inspired by Super Smash Bros. Players battle against each other in arena-style combat with unique characters and abilities.

Both games share the same underlying architecture: a custom ECS game engine, network infrastructure, and client-server model.

---

## System Overview

![Architecture Overview](assets/overview.png)

The platform follows a **client-server architecture** with an **Entity Component System (ECS)** game engine, enabling real-time multiplayer gameplay with synchronized game states across all connected players.

### Architecture Layers

The system is organized into five distinct layers:

1. **Client Layer** - Game client handling graphics, sound, and player input
2. **Server Layer** - Authoritative game server managing game logic and state
3. **Network Layer** - Communication protocol between clients and server
4. **Game Engine Layer** - Custom ECS engine shared between client and server
5. **Build System** - Cross-platform compilation and dependency management

### Technology Stack

| Component | Technology | Purpose |
| --- | --- | --- |
| **Game Engine** | Custom ECS (C++) | Entity Component System for game logic |
| **Graphics** | SFML 3.0 | 2D rendering and sprite management |
| **Networking** | Asio | UDP/TCP communication |
| **Build System** | CMake | Cross-platform build configuration |
| **Package Manager** | vcpkg | Dependency management |
| **Platform** | Linux / Windows | Target operating systems |

---

## Component Details

### Client Layer

#### Game Client

The client is responsible for everything the player sees and interacts with directly.

* **Key Features**:
  + Real-time 2D rendering with sprite animations
  + Input handling for player controls (keyboard/controller)
  + Local movement prediction for responsive controls
  + State synchronization with server corrections
  + Audio management for sound effects and music
  + Menu system and UI rendering

#### Input System

* **Responsibilities**:
  + Keyboard and controller input capture
  + Key binding configuration
  + Local input processing before sending to server

### Server Layer

#### Game Server

The server is the **single source of truth** for the game state. All game logic decisions happen on the server to prevent cheating and ensure all players see the same game.

* **Responsibilities**:
  + Authoritative game state management
  + Player connection and disconnection handling
  + Game room/lobby management
  + Enemy spawning and behavior patterns
  + Character abilities and physics
  + Collision detection and resolution
  + Score and progression tracking
  + Broadcasting state updates to all clients

#### Room System

* **Function**: Multi-room game session management
* **Key Features**:
  + Dynamic room creation and destruction
  + Game state isolation per room
  + Configurable maximum players per room

---

### Game Engine Layer (ECS)

#### What is ECS?

**Entity Component System (ECS)** is an architectural pattern that separates game objects into three concepts:

| Concept | What it is | Example |
| --- | --- | --- |
| **Entity** | A unique identifier (ID number) representing any game object | Player #1, Enemy #42, Bullet #156 |
| **Component** | Pure data attached to an entity (no logic) | Position (x, y), Health (100 HP), Sprite (texture) |
| **System** | Logic that processes entities with specific components | "Move all entities that have Position + Velocity" |

#### Why ECS?

Traditional object-oriented game design creates deep inheritance hierarchies (Player extends Character extends Entity...). ECS avoids this by using **composition over inheritance**:

- **Flexible**: Create new entity types by combining existing components
- **Performant**: Systems process components in cache-friendly memory layouts
- **Maintainable**: Logic is isolated in systems, data is isolated in components
- **Shared**: Same ECS code runs on both client and server


### Network Layer

#### Protocol Overview

* **UDP**: Used for real-time game state (fast, tolerates packet loss)
* **TCP**: Used for login, room management (reliable, ordered)

#### Key Concepts

| Concept | Description |
| --- | --- |
| **Authoritative Server** | Server decides all game outcomes; clients display results |
| **Client Prediction** | Client predicts movement locally for responsiveness |
| **Server Reconciliation** | Client corrects its state when server disagrees |
| **Entity Interpolation** | Smooth rendering of other players between updates |

---

## Data Flow

### Player Connection Flow

1. Client opens the game and reaches the main menu
2. Player enters server IP/port and clicks "Connect"
3. Client sends `CONNECT` request via TCP
4. Server validates the connection and creates a player slot
5. Server sends `CONNECT_ACK` with player ID and lobby state
6. Client displays the lobby with available rooms
7. Player is ready to join or create a game room

### Room Join Flow

1. Player selects a room from the lobby list (or creates a new one)
2. Client sends `JOIN_ROOM` request with room ID
3. Server validates room availability (not full, game not started)
4. Server adds player to room and notifies other players
5. Server sends current room state to the new player
6. Client displays the room with connected players
7. When host starts the game, server sends `GAME_START` to all players

### Game Loop Flow (R-Type)

1. **Input Phase**: Client captures player input (move, shoot)
2. **Prediction Phase**: Client applies input locally for immediate feedback
3. **Send Phase**: Client sends input to server via UDP
4. **Server Processing**: Server receives inputs from all clients
5. **Server Update**: Server runs game logic (movement, collisions, spawning)
6. **Broadcast Phase**: Server sends game state to all clients
7. **Reconciliation Phase**: Clients adjust their state to match server
8. **Render Phase**: Client renders the corrected game state
9. Loop repeats at fixed tick rate (e.g., 60 times per second)

### Game Loop Flow (Fighting Game)

1. **Input Phase**: Client captures player input (move, attack, special)
2. **Prediction Phase**: Client predicts local character movement
3. **Send Phase**: Client sends input to server via UDP
4. **Server Processing**: Server receives inputs from all players
5. **Server Update**: Server runs combat logic (hitboxes, knockback, stocks)
6. **Broadcast Phase**: Server sends game state to all clients
7. **Reconciliation Phase**: Clients adjust positions and animations
8. **Render Phase**: Client renders the current fight state
9. Loop repeats at fixed tick rate

### Entity Synchronization Flow

1. Server creates a new entity (enemy spawn, projectile fired)
2. Server assigns unique entity ID and attaches components
3. Server broadcasts `SPAWN_ENTITY` packet to all clients
4. Clients create local entity replica with same ID and components
5. During gameplay, server sends position/state updates
6. Clients interpolate entity positions between updates
7. When entity is destroyed, server broadcasts `DESTROY_ENTITY`
8. Clients remove the entity from their local state

### Disconnection Flow

1. Player closes game or loses connection
2. Server detects disconnection (explicit message or timeout)
3. Server removes player entity from game state
4. Server notifies remaining players of disconnection
5. Server broadcasts updated game state
6. If room becomes empty, server destroys the room

---

## Network Communication

### Packet Types Overview

| Packet Type | Protocol | Direction | Purpose |
| --- | --- | --- | --- |
| `CONNECT` | TCP | Client → Server | Initial connection request |
| `CONNECT_ACK` | TCP | Server → Client | Connection confirmation with player ID |
| `DISCONNECT` | TCP | Bidirectional | Graceful disconnection |
| `JOIN_ROOM` | TCP | Client → Server | Request to join a game room |
| `LEAVE_ROOM` | TCP | Client → Server | Request to leave current room |
| `GAME_START` | TCP | Server → Client | Game session is starting |
| `INPUT` | UDP | Client → Server | Player input commands |
| `GAME_STATE` | UDP | Server → Client | Current game state snapshot |
| `SPAWN_ENTITY` | UDP | Server → Client | New entity created |
| `DESTROY_ENTITY` | UDP | Server → Client | Entity removed |
| `........` | .... | ............ | ............ |

### Client-Server Model

```
                    ┌─────────────────┐
                    │     SERVER      │
                    │   (Authority)   │
                    │                 │
                    │  Game Logic     │
                    │  Collision      │
                    │  Spawning       │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
            ▼                ▼                ▼
     ┌──────────┐     ┌──────────┐     ┌──────────┐
     │ Client 1 │     │ Client 2 │     │ Client N │
     │          │     │          │     │          │
     │ Render   │     │ Render   │     │ Render   │
     │ Input    │     │ Input    │     │ Input    │
     │ Predict  │     │ Predict  │     │ Predict  │
     └──────────┘     └──────────┘     └──────────┘
```

---

## Security Considerations

| Measure | Description |
| --- | --- |
| **Server Authority** | Server validates all actions; clients cannot cheat game state |
| **Input Validation** | Server rejects invalid or impossible inputs |
| **Rate Limiting** | Maximum packets per second per client to prevent flooding |
| **Timeout Handling** | Inactive clients are disconnected after timeout period |

---

## Related Documentation

| Document | Description |
| --- | --- |
| [[Technical-ECS|Technical-ECS]] | Detailed ECS implementation and API reference |
| [[Technical-Network|Technical-Network]] | Network protocol specification and packet formats |
| [[Technical-Client|Technical-Client]] | Client architecture and rendering pipeline |
| [[Technical-Server|Technical-Server]] | Server architecture and game logic |
| [[Cahier-des-Charges|Cahier-des-Charges]] | Project requirements and specifications |
| [[Build-Guide|Build-Guide]] | Build instructions and dependencies |
| [[README|README]] | Quick start guide and project overview |
| [[Contributing-Guide|Contributing-Guide]] | Contribution guidelines and code style |