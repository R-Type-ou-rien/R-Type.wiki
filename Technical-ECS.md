# Technical Documentation - Architecture

## Overview

This document describes the overall system architecture of the R-Type multiplayer game platform.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              R-TYPE PLATFORM                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────┐          ┌──────────────────────┐                │
│  │       CLIENT         │          │       SERVER         │                │
│  │                      │          │                      │                │
│  │  ┌────────────────┐  │   TCP    │  ┌────────────────┐  │                │
│  │  │ ClientGame     │◄─┼──────────┼──►│ ServerGame     │  │                │
│  │  │ Engine         │  │  :8000   │  │ Engine         │  │                │
│  │  └───────┬────────┘  │          │  └───────┬────────┘  │                │
│  │          │           │   UDP    │          │           │                │
│  │  ┌───────▼────────┐  │◄─────────┼─►┌───────▼────────┐  │                │
│  │  │ ECS Registry   │  │  :7777   │  │ ECS Registry   │  │                │
│  │  └───────┬────────┘  │          │  └───────┬────────┘  │                │
│  │          │           │          │          │           │                │
│  │  ┌───────▼────────┐  │          │  ┌───────▼────────┐  │                │
│  │  │ Systems        │  │          │  │ Systems        │  │                │
│  │  │ (Render, Input)│  │          │  │ (Physics, AI)  │  │                │
│  │  └────────────────┘  │          │  └────────────────┘  │                │
│  └──────────────────────┘          └──────────────────────┘                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Layer Architecture

The platform is organized into **five distinct layers**:

### Layer 1: Client Layer

Handles user-facing functionality:

| Component | Responsibility |
|-----------|----------------|
| Graphics (SFML) | 2D rendering, sprites, animations |
| Input | Keyboard, mouse, gamepad capture |
| Audio | Sound effects, music playback |
| UI | Menus, HUD, chat interface |
| Voice | Microphone capture, speaker output |

### Layer 2: Server Layer

Authoritative game logic:

| Component | Responsibility |
|-----------|----------------|
| Game Logic | Physics, collision, damage |
| State Management | Entity lifecycle, world state |
| Player Management | Sessions, authentication |
| Broadcasting | State distribution to clients |

### Layer 3: Network Layer

Communication infrastructure:

| Component | Responsibility |
|-----------|----------------|
| TCP Handler | Reliable messaging (auth, lobby) |
| UDP Handler | Real-time updates (gameplay) |
| Serialization | Data encoding/decoding |
| Connection Manager | Client sessions, timeouts |

### Layer 4: Game Engine Layer

Core ECS implementation:

| Component | Responsibility |
|-----------|----------------|
| Registry | Entity/component management |
| SystemManager | System orchestration |
| Components | Data structures |
| Systems | Game logic processors |

### Layer 5: Build System Layer

Development infrastructure:

| Component | Responsibility |
|-----------|----------------|
| CMake | Build configuration |
| vcpkg | Dependency management |
| CI/CD | Automated testing, deployment |

---

## Directory Structure

```
R-Type/
├── src/
│   ├── Engine/                    # Shared game engine
│   │   ├── Core/                  # Core ECS and engines
│   │   │   ├── ECS/               # Entity Component System
│   │   │   │   ├── Registry/      # Entity management
│   │   │   │   ├── SystemManager/ # System orchestration
│   │   │   │   ├── Utils/         # Sparse sets, utilities
│   │   │   │   └── ISystem.hpp    # System interface
│   │   │   ├── ClientGameEngine.hpp/cpp
│   │   │   ├── ServerGameEngine.hpp/cpp
│   │   │   ├── GameEngineBase.hpp
│   │   │   ├── NetworkEngine/     # Network-game bridge
│   │   │   ├── LobbyManager/      # Lobby system
│   │   │   └── Voice/             # VoIP handling
│   │   │
│   │   ├── Lib/                   # Game systems & components
│   │   │   ├── Components/        # Standard components
│   │   │   │   ├── StandardComponents.hpp
│   │   │   │   ├── NetworkComponents.hpp
│   │   │   │   └── serialize/     # Serialization traits
│   │   │   ├── Systems/           # Core systems
│   │   │   │   ├── PhysicsSystem/
│   │   │   │   ├── CollisionSystem/
│   │   │   │   ├── RenderSystem/
│   │   │   │   ├── AnimationSystem/
│   │   │   │   └── ...
│   │   │   └── Actors/            # Actor base classes
│   │   │
│   │   ├── Inputs/                # Input management
│   │   │   ├── ClientInputManager.hpp
│   │   │   ├── ServerInputManager.hpp
│   │   │   └── ActionRegistry.hpp
│   │   │
│   │   ├── Graphics/              # Window management
│   │   └── Resources/             # Asset loading
│   │
│   ├── Network/                   # Networking layer
│   │   ├── Network.hpp            # Protocol definitions
│   │   ├── message.hpp            # Packet structures
│   │   ├── NetworkInterface/      # Asio wrappers
│   │   │   ├── ServerInterface.hpp
│   │   │   ├── ClientInterface.hpp
│   │   │   └── Connection.hpp
│   │   ├── Server/                # Server networking
│   │   │   ├── Server.cpp/hpp
│   │   │   └── NetworkManager/
│   │   └── Client/                # Client networking
│   │       ├── Client.cpp/hpp
│   │       └── NetworkManager/
│   │
│   ├── RType/                     # R-Type game
│   │   └── Common/
│   │       ├── Components/        # Game-specific components
│   │       ├── Systems/           # Game-specific systems
│   │       ├── Entities/          # Entity factories
│   │       │   ├── Player/
│   │       │   └── Mobs/
│   │       ├── Lib/
│   │       │   └── GameManager/   # Game state machine
│   │       └── content/           # Assets
│   │           ├── config/        # Configuration files
│   │           ├── sprites/       # Game sprites
│   │           ├── sounds/        # Sound effects
│   │           └── music/         # Background music
│   │
│   └── Smash/                     # Smash game
│       ├── GameManager/
│       ├── Player/
│       └── Lib/
│
├── tests/                         # Unit tests
│   ├── test_collision.cpp
│   ├── test_network_manager.cpp
│   ├── test_damage.cpp
│   └── ...
│
├── launch_project/                # Build scripts
│   └── linux_exec.sh
│
├── vcpkg.json                     # Dependencies
├── CMakeLists.txt                 # Build config
└── .github/workflows/             # CI/CD
```

---

## Component Interaction

### Client Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Input     │────►│  Client     │────►│   Network   │
│   Manager   │     │  Game       │     │   Engine    │
└─────────────┘     │  Engine     │     └──────┬──────┘
                    └──────┬──────┘            │
                           │                   │ Send Input
┌─────────────┐     ┌──────▼──────┐            │
│   Render    │◄────│    ECS      │            │
│   System    │     │  Registry   │◄───────────┘
└─────────────┘     └─────────────┘     Receive State
```

### Server Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Network   │────►│  Server     │────►│   Physics   │
│   Input     │     │  Game       │     │   System    │
└─────────────┘     │  Engine     │     └──────┬──────┘
                    └──────┬──────┘            │
                           │           ┌───────▼───────┐
┌─────────────┐     ┌──────▼──────┐   │   Collision   │
│  Broadcast  │◄────│    ECS      │◄──│    System     │
│   State     │     │  Registry   │   └───────────────┘
└─────────────┘     └─────────────┘
```

---

## Game Engines

### ClientGameEngine

Responsible for client-side game execution.

```cpp
class ClientGameEngine : public GameEngineBase {
public:
    void init();                    // Initialize window, load assets
    void run();                     // Main game loop

    // Network callbacks
    void onEntitySpawn(Entity entity, Components...);
    void onEntityDestroy(Entity entity);
    void onStateUpdate(GameState state);

    // Rendering
    void render();

    // Input
    void processLocalInput();

private:
    WindowManager _window;
    Registry _registry;
    SystemManager _systems;
    NetworkClient _network;
};
```

**Client Systems:**
- InputSystem (keyboard/mouse)
- RenderSystem
- AnimationSystem
- AudioSystem
- UISystem
- PredictionSystem

### ServerGameEngine

Responsible for authoritative game simulation.

```cpp
class ServerGameEngine : public GameEngineBase {
public:
    void init();                    // Setup network, load config
    void run();                     // Main server loop

    // Network events
    void onClientConnect(ClientId id);
    void onClientDisconnect(ClientId id);
    void onPlayerInput(ClientId id, Input input);

    // Game logic
    void processInputs();
    void simulate(float deltaTime);
    void broadcastState();

private:
    Registry _registry;
    SystemManager _systems;
    NetworkServer _network;
    LobbyManager _lobbies;
};
```

**Server Systems:**
- PhysicsSystem
- CollisionSystem
- DamageSystem
- SpawnSystem
- AISystem
- DestructionSystem

---

## Data Flow

### Input to State Update

```
1. Client captures keyboard input
   │
2. Input packaged as C_PLAYER_INPUT
   │
3. UDP packet sent to server
   │
4. Server validates input
   │
5. Server applies input to player entity
   │
6. Physics system updates position
   │
7. Collision system checks interactions
   │
8. Server broadcasts S_GAME_STATE
   │
9. Client receives state update
   │
10. Client reconciles with predictions
```

### Entity Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                     ENTITY LIFECYCLE                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CREATE          ACTIVE              DESTROY                │
│    │               │                    │                   │
│    ▼               ▼                    ▼                   │
│ ┌──────┐      ┌──────────┐         ┌──────────┐            │
│ │Spawn │─────►│  Update  │────────►│  Remove  │            │
│ │System│      │  Systems │         │  System  │            │
│ └──────┘      └──────────┘         └──────────┘            │
│    │               │                    │                   │
│    ▼               ▼                    ▼                   │
│ S_ENTITY_     S_ENTITY_           S_ENTITY_                │
│ SPAWN         UPDATE              DESTROY                   │
│    │               │                    │                   │
│    └───────────────┴────────────────────┘                  │
│                    │                                        │
│                    ▼                                        │
│              Client receives                                │
│              and applies                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Game State Machine

### States

```
┌─────────────┐
│ AUTH_SCREEN │ ◄─── Initial state
└──────┬──────┘
       │ Login success
       ▼
┌─────────────┐
│  MAIN_MENU  │
└──────┬──────┘
       │ Enter lobby browser
       ▼
┌──────────────┐
│LOBBY_BROWSER │ ◄───┐
└──────┬───────┘     │
       │ Join room   │
       ▼             │
┌─────────────┐      │
│  IN_LOBBY   │──────┘ Leave room
└──────┬──────┘
       │ All ready + Start
       ▼
┌─────────────┐
│   PLAYING   │ ◄───┐
└──────┬──────┘     │
       │            │ Respawn
       ▼            │
┌─────────────┐     │
│  GAME_OVER  │─────┘
└──────┬──────┘
       │ Return to menu
       ▼
┌─────────────┐
│  MAIN_MENU  │
└─────────────┘
```

---

## Dependency Diagram

```
┌───────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │
│  │  R-Type     │  │   Smash     │  │   Tests     │       │
│  │  Game       │  │   Game      │  │             │       │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘       │
└─────────┼────────────────┼────────────────┼───────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           │
┌──────────────────────────▼────────────────────────────────┐
│                     ENGINE LAYER                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                    GameEngineBase                   │ │
│  │  ┌─────────────┐              ┌─────────────┐      │ │
│  │  │ ClientGame  │              │ ServerGame  │      │ │
│  │  │ Engine      │              │ Engine      │      │ │
│  │  └──────┬──────┘              └──────┬──────┘      │ │
│  └─────────┼────────────────────────────┼─────────────┘ │
│            │                            │               │
│  ┌─────────▼────────────────────────────▼─────────────┐ │
│  │                    ECS Core                         │ │
│  │  Registry │ SystemManager │ Components │ Systems   │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────┬─────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────┐
│                    NETWORK LAYER                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │
│  │ Connection  │  │ Server      │  │ Client      │       │
│  │ Handler     │  │ Interface   │  │ Interface   │       │
│  └─────────────┘  └─────────────┘  └─────────────┘       │
└─────────────────────────────┬─────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────┐
│                  EXTERNAL LIBRARIES                       │
│  ┌──────┐  ┌──────┐  ┌──────────┐  ┌─────────┐  ┌──────┐│
│  │ SFML │  │ Asio │  │ nlohmann │  │PortAudio│  │ Opus ││
│  │      │  │      │  │   json   │  │         │  │      ││
│  └──────┘  └──────┘  └──────────┘  └─────────┘  └──────┘│
└───────────────────────────────────────────────────────────┘
```

---

## Build Configurations

### CMake Options

| Option | Default | Description |
|--------|---------|-------------|
| `BUILD_SERVER` | OFF | Build server executable |
| `BUILD_SMASH` | OFF | Build Smash game instead of R-Type |
| `BUILD_TESTS` | OFF | Enable unit tests |

### Build Targets

| Target | Description |
|--------|-------------|
| `r-type_client` | Client executable |
| `r-type_server` | Server executable |
| `smash_client` | Smash client |
| `Engine` | Static library |
| `tests` | Test executable |

---

## Threading Model

### Client Threads

```
┌─────────────────┐
│   Main Thread   │ ← Game loop, rendering
├─────────────────┤
│ Network Thread  │ ← Async I/O (Asio)
├─────────────────┤
│  Audio Thread   │ ← Sound playback
├─────────────────┤
│  Voice Thread   │ ← VoIP encode/decode
└─────────────────┘
```

### Server Threads

```
┌─────────────────┐
│   Main Thread   │ ← Game loop, simulation
├─────────────────┤
│ Network Thread  │ ← Async I/O (Asio)
├─────────────────┤
│ Worker Pool     │ ← Parallel system execution (optional)
└─────────────────┘
```

---

## Key Design Decisions

### 1. Authoritative Server

All game logic runs on the server. Clients only render and send input.

**Pros:**
- Prevents cheating
- Consistent state across clients
- Simpler client code

**Cons:**
- Server bottleneck
- Input latency visible

### 2. Hybrid TCP/UDP

TCP for reliability, UDP for speed.

**TCP used for:**
- Authentication
- Lobby operations
- Chat messages

**UDP used for:**
- Player input
- Entity updates
- Voice chat

### 3. Data-Oriented ECS

Components are data-only. Systems process components.

**Benefits:**
- Cache-efficient iteration
- Easy serialization for networking
- Flexible entity composition

### 4. Client-Side Prediction

Client predicts own movement, server corrects.

**Implementation:**
1. Apply input locally immediately
2. Store input in pending queue
3. Send input to server
4. On server response, reconcile
