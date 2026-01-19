# R-Type - Wiki Home

Welcome to the **R-Type** project wiki! This is a networked multiplayer game platform developed as an Epitech project.

## Overview

The R-Type project consists of two networked multiplayer games sharing the same underlying architecture:

| Game | Description |
|------|-------------|
| **R-Type** | A classic side-scrolling shooter inspired by the original R-Type arcade game (up to 4 players) |
| **Tu smash pas tu rentres pas** | A platform fighting game inspired by Super Smash Bros |

Both utilize a custom ECS game engine, network infrastructure, and client-server model.

---

## Quick Start - Launch Commands

### Prerequisites

- **Linux** (Ubuntu/Fedora/Arch)
- **Git** with submodules support
- **CMake** 3.16+
- **C++20 compatible compiler** (GCC 11+ / Clang 14+)

### Build & Run

All commands are executed from the project root directory.

#### Option 1: Using the automated script (Recommended)

```bash
# Build both client and server
./launch_project/linux_exec.sh

# Build client only
./launch_project/linux_exec.sh client

# Build server only
./launch_project/linux_exec.sh server

# Build Smash game
./launch_project/linux_exec.sh smash

# Clean all builds
./launch_project/linux_exec.sh clean
```

#### Option 2: Manual build with CMake

```bash
# Initialize vcpkg submodule
git submodule update --init --recursive
./vcpkg/bootstrap-vcpkg.sh

# Install dependencies
export VCPKG_DEFAULT_TRIPLET=x64-linux
./vcpkg/vcpkg install

# Build Client
cmake -B build-client -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DBUILD_SERVER=OFF \
    -DCMAKE_TOOLCHAIN_FILE="./vcpkg/scripts/buildsystems/vcpkg.cmake" \
    -DVCPKG_TARGET_TRIPLET=x64-linux
cmake --build build-client

# Build Server
cmake -B build-server -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DBUILD_SERVER=ON \
    -DCMAKE_TOOLCHAIN_FILE="./vcpkg/scripts/buildsystems/vcpkg.cmake" \
    -DVCPKG_TARGET_TRIPLET=x64-linux
cmake --build build-server
```

### Running the Game

```bash
# Start the server (default port: 8000 TCP, 7777 UDP)
./build-server/r-type_server [port]

# Start the client
./build-client/r-type_client [host] [port]

# Examples:
./build-server/r-type_server 8000
./build-client/r-type_client localhost 8000
```

### Build Options

| Option | Description | Default |
|--------|-------------|---------|
| `BUILD_SERVER` | Build server instead of client | `OFF` |
| `BUILD_SMASH` | Build Smash game instead of R-Type | `OFF` |
| `BUILD_TESTS` | Enable unit tests compilation | `OFF` |

---

## System Architecture

The platform employs a **client-server architecture** with an **Entity Component System (ECS)** game engine organized into five layers:

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT                               │
├──────────────────────────┬──────────────────────────────────┤
│  TCP (Port 8000)         │      UDP (Port 7777)             │
│  • Authentication        │  • Player Input (60Hz)           │
│  • Lobby Management      │  • Game State Snapshots          │
│  • Chat                  │  • Entity Updates                │
│                          │  • Voice Chat (VoIP)             │
└──────────────────────────┴──────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────────┐
│                   AUTHORITATIVE SERVER                      │
│                                                             │
│  TCP Listener ↔ Game Logic (ECS) ↔ UDP Listener            │
│  (Port 8000)    - Collisions         (Port 7777)           │
│                 - Physics                                   │
│                 - State Broadcasting                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Game Engine | Custom ECS (C++20) | Entity Component System logic |
| Graphics | SFML 3.0 | 2D rendering |
| Networking | Asio | TCP/UDP communication |
| Audio | PortAudio + Opus | Voice chat (VoIP) |
| Build System | CMake | Cross-platform configuration |
| Package Manager | vcpkg | Dependency management |
| JSON | nlohmann-json | Configuration files |

---

## Documentation Index

### Getting Started
- [Getting Started](Getting-Started) - Installation and first steps
- [How to Contribute](How-to-contribute) - Contribution guidelines

### Technical Documentation
- [Technical Architecture](Technical-Architecture) - Overall system architecture
- [Technical ECS](Technical-ECS) - Entity Component System details
- [Technical Network](Technical-Network) - Network protocol specification
- [Technical Components](Technical-Components) - Component reference
- [Technical Systems](Technical-Systems) - System reference

### Development
- [CI Documentation](CI-Documentation) - CI/CD pipeline details

---

## Core Concepts

### ECS Architecture

The system uses **composition over inheritance**, separating:
- **Entities**: Unique identifiers for game objects
- **Components**: Pure data structures (no logic)
- **Systems**: Logic that processes entities with specific components

### Server Authority

> "Server decides all game outcomes; clients display results"

This prevents cheating and maintains state consistency across all connected players.

### Network Flow

- **TCP**: Authentication, room management, chat (reliable)
- **UDP**: Real-time game state with client prediction and server reconciliation (fast)

---

## Project Structure

```
R-Type/
├── src/
│   ├── Engine/           # Shared game engine (ECS, systems, components)
│   ├── Network/          # Networking layer (TCP/UDP, protocol)
│   ├── RType/            # R-Type game implementation
│   └── Smash/            # Smash game implementation
├── tests/                # Unit tests (Google Test)
├── launch_project/       # Build scripts
├── vcpkg.json           # Dependencies manifest
└── CMakeLists.txt       # Build configuration
```

---

## Default Ports

| Protocol | Port | Usage |
|----------|------|-------|
| TCP | 8000 | Authentication, lobby, chat |
| UDP | 7777 | Gameplay, state synchronization, voice |

---

## Links

- [GitHub Repository](https://github.com/R-Type-ou-rien/R-Type)
- [Issues](https://github.com/R-Type-ou-rien/R-Type/issues)
- [Pull Requests](https://github.com/R-Type-ou-rien/R-Type/pulls)
