# Contributing Guide

This document provides guidelines for contributing to the R-Type project. Please read this guide before submitting any code.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Project Structure](#2-project-structure)
3. [Code Style](#3-code-style)
4. [Git Workflow](#4-git-workflow)
5. [Creating Components](#5-creating-components)
6. [Creating Systems](#6-creating-systems)
7. [Network Protocol](#7-network-protocol)
8. [Documentation](#8-documentation)
9. [Pull Request Process](#9-pull-request-process)

---

## 1. Getting Started

### 1.1. Prerequisites

| Tool | Version | Purpose |
| --- | --- | --- |
| **C++ Compiler** | C++17 or higher | GCC, Clang, or MSVC |
| **CMake** | 3.16+ | Build system |
| **vcpkg** | Latest | Package manager |
| **SFML** | 3.0 | Graphics and audio |
| **Asio** | Latest | Networking |

### 1.2. Setup

1. Clone the repository
2. Install dependencies via vcpkg
3. Configure with CMake
4. Build client and server targets

For detailed build instructions, refer to [[Build-Guide|Build-Guide]].

---

## 2. Project Structure

```
r-type/
├── CMakeLists.txt
├── src/
│   ├── Client/                    # Client application
│   ├── Server/                    # Server application
│   └── Engine/                    # Shared ECS engine
│       ├── Core/
│       │   ├── ECS/               # Registry, SystemManager, SparseSet
│       │   ├── Components/        # Component definitions
│       │   └── Systems/           # System implementations
│       ├── Input/                 # Input management
│       └── Resources/             # Resource management
├── assets/                        # Game assets
├── tests/                         # Unit tests
└── docs/                          # Documentation
```

### 2.1. Key Directories

| Directory | Description |
| --- | --- |
| `src/Client/` | Client-side code (rendering, input, UI) |
| `src/Server/` | Server-side code (game logic, networking) |
| `src/Engine/Core/ECS/` | Entity Component System core |
| `src/Engine/Core/Components/` | Component definitions |
| `src/Engine/Core/Systems/` | System implementations |
| `src/Engine/Input/` | Input management |
| `assets/` | Game assets (sprites, sounds, fonts) |

---

## 3. Code Style

### 3.1. General Rules

| Rule | Standard |
| --- | --- |
| **Indentation** | 4 spaces (no tabs) |
| **Line length** | Max 120 characters |
| **Braces** | Same line for functions and control structures |
| **Formatting** | Enforced by clang-format |

### 3.2. Naming Conventions

| Type | Convention | Example |
| --- | --- | --- |
| **Classes** | PascalCase | `PlayerController`, `RenderSystem` |
| **Structs (Components)** | snake_case with suffix | `transform_component_s`, `BoxCollisionComponent` |
| **Functions** | camelCase | `getPosition()`, `updateAll()` |
| **Variables** | camelCase | `playerHealth`, `entityCount` |
| **Member variables** | Prefix with `_` | `_registry`, `_systems` |
| **Constants** | UPPER_SNAKE_CASE | `MAX_ENTITIES`, `DEFAULT_PORT` |
| **Template parameters** | Single uppercase or PascalCase | `T`, `Component` |

### 3.3. File Naming

| Type | Convention | Example |
| --- | --- | --- |
| **Headers** | PascalCase.hpp | `Registry.hpp`, `PhysicsSystem.hpp` |
| **Source files** | PascalCase.cpp | `Registry.cpp`, `PhysicsSystem.cpp` |

### 3.4. Include Order

1. Corresponding header (for .cpp files)
2. C++ standard library
3. Third-party libraries (SFML, Asio)
4. Project headers

### 3.5. Header Guards

Use `#pragma once` at the top of all header files.

### 3.6. Formatting Tool

The project uses **clang-format** to enforce code style. Format your code before committing:

```bash
clang-format -i -style=file <file.cpp>
```

CI will automatically check formatting on all pushes.

---

## 4. Git Workflow

### 4.1. Protected Branches

| Branch | Protection |
| --- | --- |
| `main` | No direct push allowed |
| `dev` | No direct push allowed |

All changes must go through Pull Requests.

### 4.2. Branch Naming

| Type | Format | Example |
| --- | --- | --- |
| **Feature** | `feature/<description>` | `feature/add-multiplayer-lobby` |
| **Bugfix** | `fix/<description>` | `fix/collision-detection` |
| **Documentation** | `docs/<description>` | `docs/update-readme` |

### 4.3. Commit Message Format

All commits **must** follow this format:

```
<type>: <description>
```

**Allowed types:**

| Type | Description |
| --- | --- |
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |

**Examples:**

```
feat: add ResourceComponent for health management
fix: resolve AABB overlap detection bug
docs: update build instructions for Windows
```

**Invalid commits will be rejected by CI.**

### 4.4. Merge Commits

Merge commits are automatically allowed and don't need to follow the format:

```
Merge branch 'feature/xxx' into dev
```

---

## 5. Creating Components

Components are **data-only structs** used by the ECS.

### 5.1. Rules

| Rule | Description |
| --- | --- |
| **No methods** | Only constructors allowed |
| **No inheritance** | Components don't inherit from anything |
| **No virtual functions** | Breaks cache efficiency |
| **Public members only** | All data must be public |
| **POD types preferred** | Use primitive types when possible |

### 5.2. Component Structure

A component should contain:

| Element | Required | Description |
| --- | --- | --- |
| Data members | Yes | The actual data |
| Default values | Recommended | For optional fields |
| Documentation comment | Yes | Explain the component's purpose |

### 5.3. Where to Add

All components go in `src/Engine/Core/Components/StandardComponents.hpp`.

### 5.4. Component Checklist

Before submitting a new component:

- [ ] Is it data-only? (no methods except constructors)
- [ ] Are all members public?
- [ ] Does it use simple/POD types?
- [ ] Is it documented with a comment?
- [ ] Is it added to `StandardComponents.hpp`?

---

## 6. Creating Systems

Systems contain **all the game logic**. They process entities with specific components.

### 6.1. System Interface

All systems must inherit from `ISystem` and implement:

```cpp
void update(Registry& registry, system_context context) override;
```

### 6.2. System Guidelines

| Guideline | Description |
| --- | --- |
| **Single responsibility** | Each system does one thing |
| **Iterate over smallest pool** | Start with the rarest component |
| **Check component existence** | Always verify before accessing |
| **Use delta time** | For frame-independent logic |

### 6.3. System Structure

A system should:

1. Get the list of entities with its primary component
2. For each entity, check if required components exist
3. Process the entity using `context.dt` for time-based calculations

### 6.4. Registration Order

Systems are executed in the order they are registered. Typical order:

1. InputSystem
2. PhysicsSystem
3. CollisionSystem
4. ResourceSystem
5. BackgroundSystem
6. RenderSystem

### 6.5. System Checklist

Before submitting a new system:

- [ ] Does it inherit from `ISystem`?
- [ ] Does it implement `update()`?
- [ ] Does it check for required components?
- [ ] Does it use `context.dt` for time-based logic?
- [ ] Is it registered in the correct order?
- [ ] Is it documented?

---

## 7. Network Protocol

When adding new network messages, follow the RFC protocol specification.

### 7.1. Packet ID Ranges

| Range | Category | Channel |
| --- | --- | --- |
| `0x0001 - 0x00FF` | Connection & Authentication | TCP |
| `0x0100 - 0x01FF` | Lobby & Room Management | TCP |
| `0x0200 - 0x02FF` | Game Launch | TCP |
| `0x1000 - 0x1FFF` | Gameplay (Real-time) | UDP |
| `0x3000 - 0x3FFF` | Text Chat | TCP |
| `0x4000 - 0x4FFF` | Voice Chat (VoIP) | UDP |
| `0x5000 - 0x5FFF` | Critical Game Events | TCP |

### 7.2. Adding a New Packet

1. Choose the appropriate ID range based on category
2. Define the packet structure in the RFC document
3. Implement serialization/deserialization
4. Update [[Technical-Network|Technical-Network]] documentation

### 7.3. Packet Naming Convention

| Direction | Prefix | Example |
| --- | --- | --- |
| Client → Server | `C_` | `C_LOGIN`, `C_INPUT` |
| Server → Client | `S_` | `S_LOGIN_OK`, `S_SNAPSHOT` |

### 7.4. Network Checklist

Before adding a new packet:

- [ ] Is the packet ID in the correct range?
- [ ] Does it follow the naming convention?
- [ ] Is it documented in the RFC?
- [ ] Is serialization/deserialization implemented?
- [ ] Is the direction (TCP/UDP) appropriate?

---

## 8. Documentation

### 8.1. Code Documentation

| Element | Documentation Required |
| --- | --- |
| Classes | Brief description of purpose |
| Public methods | Description + parameters + return value |
| Components | Purpose and field descriptions |
| Systems | What it processes and when |

### 8.2. Documentation Files

| Document | Content |
| --- | --- |
| `Architecture.md` | High-level system overview |
| `Technical-ECS.md` | ECS engine specification |
| `Technical-Network.md` | Network protocol specification |
| `Contributing-Guide.md` | This document |
| `Build-Guide.md` | Build instructions |

### 8.3. Updating Documentation

When making changes:

- [ ] Update relevant technical documentation
- [ ] Update README if user-facing changes
- [ ] Add inline comments for complex logic

---

## 9. Pull Request Process

### 9.1. Before Creating a PR

1. Ensure your branch is up to date with `dev`
2. Run clang-format on all modified files
3. Verify all commit messages follow the format
4. Test your changes locally
5. Update documentation if needed

### 9.2. PR Requirements

| Requirement | Description |
| --- | --- |
| **Target branch** | `dev` (never directly to `main`) |
| **Title** | Clear description of changes |
| **Description** | What, why, and how |
| **CI checks** | All checks must pass |
| **Review** | At least 1 approval required |

### 9.3. PR Title Format

```
<type>: <brief description>
```

Examples:
- `feat: add player health system`
- `fix: resolve network packet ordering issue`
- `docs: update ECS documentation`

### 9.4. PR Description Template

```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Refactoring

## Checklist
- [ ] Code follows project style guidelines
- [ ] All CI checks pass
- [ ] Documentation updated (if needed)
- [ ] Tested locally
```

### 9.5. Review Process

1. Create PR targeting `dev` branch
2. Wait for CI checks to pass
3. Request review from team members
4. Address review comments
5. Once approved, squash and merge

---

## Related Documentation

| Document | Description |
| --- | --- |
| [[Architecture|Architecture]] | High-level system overview |
| [[Technical-ECS|Technical-ECS]] | ECS engine specification |
| [[Technical-Network|Technical-Network]] | Network protocol specification |
| [[CI-CD|CI-CD]] | Continuous Integration pipeline |
| [[Build-Guide|Build-Guide]] | Build instructions |