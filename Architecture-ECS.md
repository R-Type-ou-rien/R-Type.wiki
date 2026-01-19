# Technical Documentation - Entity Component System (ECS)

## Overview

This document provides comprehensive technical specification of the Entity Component System (ECS) architecture for the R-Type game engine, built with **C++20** and **SFML 3.0**.

---

## Core Philosophy

### Data-Oriented Design (DOD)

The ECS follows **Data-Oriented Design** principles rather than traditional OOP:

| Approach | Traditional OOP | Data-Oriented (ECS) |
|----------|-----------------|---------------------|
| Data location | Scattered across heap | Contiguous arrays |
| Cache efficiency | Poor (pointer chasing) | Excellent (sequential access) |
| Inheritance | Deep hierarchies | Composition |
| Logic location | Inside objects | Separate systems |

### Key Advantages

- **Cache efficiency**: Component data stored contiguously enables better CPU cache utilization
- **Flexibility**: Entities are composed of components at runtime
- **Separation of concerns**: Data (components) is separate from logic (systems)
- **Parallelization**: Systems can run in parallel on independent component sets

---

## Fundamental Concepts

### Entity

An **Entity** is simply a unique identifier (ID) representing a game object.

```cpp
using Entity = uint32_t;

// Entity has no inherent storage - it's just an ID
Entity player = registry.createEntity();  // Returns unique ID
```

### Component

A **Component** is a Plain Old Data (POD) struct containing only data fields.

```cpp
// Components are pure data - no methods, no virtual functions
struct transform_component_s {
    float x = 0.0f;
    float y = 0.0f;
    float rotation = 0.0f;
    float scale = 1.0f;
};

struct Velocity2D {
    float vx = 0.0f;
    float vy = 0.0f;
};
```

### System

A **System** is a function/class that processes entities with specific component combinations.

```cpp
class PhysicsSystem : public ISystem {
public:
    void update(Registry& registry, float deltaTime) override {
        // Process all entities with both transform and velocity
        auto view = registry.getView<transform_component_s, Velocity2D>();

        for (auto entity : view) {
            auto& transform = registry.getComponent<transform_component_s>(entity);
            auto& velocity = registry.getComponent<Velocity2D>(entity);

            transform.x += velocity.vx * deltaTime;
            transform.y += velocity.vy * deltaTime;
        }
    }
};
```

---

## Sparse Set Data Structure

The engine uses **Sparse Sets** for efficient component storage.

### Structure

```
Sparse Array (indexed by Entity ID)
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 2 │ - │ 0 │ - │ 1 │ - │ - │ 3 │  (maps entity → dense index)
└───┴───┴───┴───┴───┴───┴───┴───┘
  0   1   2   3   4   5   6   7    (entity IDs)

Dense Array (contiguous component data)
┌──────────┬──────────┬──────────┬──────────┐
│ Entity 2 │ Entity 4 │ Entity 0 │ Entity 7 │  (actual components)
└──────────┴──────────┴──────────┴──────────┘
     0          1          2          3        (dense indices)
```

### Operations Complexity

| Operation | Complexity |
|-----------|------------|
| Access component | O(1) |
| Add component | O(1) |
| Remove component | O(1) (swap-and-pop) |
| Iterate all | O(n) where n = component count |
| Check existence | O(1) |

### Implementation

```cpp
template<typename T>
class SparseSet {
    std::vector<size_t> _sparse;      // Entity ID → Dense index
    std::vector<Entity> _dense;        // Dense index → Entity ID
    std::vector<T> _components;        // Actual component data

public:
    void insert(Entity entity, T component) {
        _sparse[entity] = _dense.size();
        _dense.push_back(entity);
        _components.push_back(component);
    }

    void remove(Entity entity) {
        // Swap-and-pop for O(1) removal
        size_t index = _sparse[entity];
        Entity last = _dense.back();

        _dense[index] = last;
        _components[index] = _components.back();
        _sparse[last] = index;

        _dense.pop_back();
        _components.pop_back();
    }

    T& get(Entity entity) {
        return _components[_sparse[entity]];
    }
};
```

---

## Registry

The **Registry** is the central manager for entities and components.

### Key Methods

```cpp
class Registry {
public:
    // Entity management
    Entity createEntity();
    void destroyEntity(Entity entity);
    bool isEntityValid(Entity entity);

    // Component management
    template<typename T>
    T& addComponent(Entity entity, T component = {});

    template<typename T>
    void removeComponent(Entity entity);

    template<typename T>
    T& getComponent(Entity entity);

    template<typename T>
    bool hasComponent(Entity entity);

    // Querying
    template<typename... Components>
    View<Components...> getView();
};
```

### Usage Examples

```cpp
Registry registry;

// Create entities
Entity player = registry.createEntity();
Entity enemy = registry.createEntity();

// Add components
registry.addComponent<transform_component_s>(player, {100.0f, 200.0f});
registry.addComponent<Velocity2D>(player, {5.0f, 0.0f});
registry.addComponent<sprite2D_component_s>(player, playerSprite);

// Query entities
auto view = registry.getView<transform_component_s, Velocity2D>();
for (auto entity : view) {
    auto& transform = registry.getComponent<transform_component_s>(entity);
    auto& velocity = registry.getComponent<Velocity2D>(entity);
    // Process entity...
}

// Destroy entity
registry.destroyEntity(enemy);
```

---

## System Manager

The **SystemManager** orchestrates system registration and execution order.

### Registration

```cpp
class SystemManager {
public:
    template<typename T, typename... Args>
    void registerSystem(Args&&... args);

    void update(Registry& registry, float deltaTime);
};

// Usage
SystemManager systems;
systems.registerSystem<InputSystem>();
systems.registerSystem<PhysicsSystem>();
systems.registerSystem<CollisionSystem>();
systems.registerSystem<RenderSystem>();
```

### Execution Order

Systems execute in registration order. The recommended order is:

```
┌─────────────┐
│   Input     │  ← Capture player/network input
├─────────────┤
│   Physics   │  ← Apply velocities and forces
├─────────────┤
│  Collision  │  ← Detect and resolve collisions
├─────────────┤
│  Resources  │  ← Update health, energy, timers
├─────────────┤
│ Background  │  ← Update parallax scrolling
├─────────────┤
│   Render    │  ← Draw to screen
└─────────────┘
```

---

## Core Components Reference

### Transform

```cpp
struct transform_component_s {
    float x = 0.0f;        // X position
    float y = 0.0f;        // Y position
    float rotation = 0.0f; // Rotation in degrees
    float scale = 1.0f;    // Uniform scale
};
```

### Velocity

```cpp
struct Velocity2D {
    float vx = 0.0f;  // Horizontal velocity
    float vy = 0.0f;  // Vertical velocity
};
```

### Sprite

```cpp
struct sprite2D_component_s {
    std::string texturePath;
    sf::IntRect sourceRect;    // Spritesheet region
    bool animated = false;
    int frameCount = 1;
    int currentFrame = 0;
    float frameTime = 0.1f;
    float animationTimer = 0.0f;
    RenderLayer layer = RenderLayer::Default;
};
```

### Collision

```cpp
struct BoxCollisionComponent {
    float width = 0.0f;
    float height = 0.0f;
    float offsetX = 0.0f;
    float offsetY = 0.0f;
    bool isTrigger = false;
    std::function<void(Entity, Entity)> onCollision;
};
```

### Tag

```cpp
struct TagComponent {
    std::string tag;  // e.g., "player", "enemy", "projectile"
};
```

### Resource (Health/Energy)

```cpp
struct ResourceComponent {
    float current = 100.0f;
    float maximum = 100.0f;
    float regenRate = 0.0f;
};
```

### Pattern (AI Movement)

```cpp
struct PatternComponent {
    enum class Type { Linear, Sinusoidal, Circular, Waypoint };
    Type type = Type::Linear;
    std::vector<sf::Vector2f> waypoints;
    float speed = 100.0f;
    float amplitude = 50.0f;
    float frequency = 1.0f;
};
```

---

## Input System

### Input Manager

```cpp
class InputManager {
public:
    // Keyboard
    bool isKeyPressed(sf::Keyboard::Key key);
    bool isKeyJustPressed(sf::Keyboard::Key key);
    bool isKeyJustReleased(sf::Keyboard::Key key);

    // Mouse
    sf::Vector2i getMousePosition();
    bool isMouseButtonPressed(sf::Mouse::Button button);

    // Action-based input
    void bindAction(const std::string& action, sf::Keyboard::Key key);
    bool isActionActive(const std::string& action);
};
```

### Action Binding Example

```cpp
InputManager input;

// Setup bindings
input.bindAction("move_left", sf::Keyboard::A);
input.bindAction("move_right", sf::Keyboard::D);
input.bindAction("jump", sf::Keyboard::Space);
input.bindAction("shoot", sf::Keyboard::J);

// In game loop
if (input.isActionActive("move_left")) {
    velocity.vx = -PLAYER_SPEED;
}
if (input.isActionJustPressed("shoot")) {
    spawnProjectile(player);
}
```

---

## Resource Manager

Manages game assets (textures, sounds, fonts).

```cpp
class ResourceManager {
public:
    // Textures
    TextureHandle loadTexture(const std::string& path);
    sf::Texture& getTexture(TextureHandle handle);

    // Sounds
    SoundHandle loadSound(const std::string& path);

    // Fonts
    FontHandle loadFont(const std::string& path);
};
```

### Handle System

Handles use **generation counters** to detect stale references:

```cpp
struct TextureHandle {
    uint32_t index;      // Index in texture array
    uint32_t generation; // Increments on resource reload
};
```

---

## View System

**Views** provide efficient iteration over entities with specific components.

```cpp
// Single component view
auto transforms = registry.getView<transform_component_s>();
for (auto entity : transforms) {
    auto& t = registry.getComponent<transform_component_s>(entity);
}

// Multi-component view (intersection)
auto movable = registry.getView<transform_component_s, Velocity2D>();
for (auto entity : movable) {
    // Only entities with BOTH components
}

// With component exclusion (advanced)
auto enemies = registry.getView<transform_component_s, EnemyTag>()
                       .exclude<PlayerTag>();
```

---

## Performance Recommendations

### Do

- Keep components **small** (< 64 bytes ideal)
- Use `getView<T>()` for iteration (accesses contiguous dense arrays)
- Batch similar operations together
- Prefer **composition over inheritance**
- Use tags (empty components) for entity categorization

### Don't

- Put **virtual functions** in components
- Use **pointers** inside components (use Entity IDs instead)
- Perform **nested entity lookups** in tight loops
- Create **god components** with too many fields
- Inherit from components

### Example: Good vs Bad

```cpp
// BAD - Pointer in component
struct BadComponent {
    Entity* parent;           // Pointer - bad!
    virtual void update();    // Virtual - bad!
};

// GOOD - Entity ID reference
struct GoodComponent {
    Entity parent = INVALID_ENTITY;  // ID reference - good!
    // No methods - logic goes in systems
};

// BAD - Nested lookup in loop
for (auto entity : view) {
    auto& parent = registry.getComponent<Parent>(entity);
    auto& parentTransform = registry.getComponent<transform_component_s>(parent.entity);
    // Pointer chasing on every iteration!
}

// GOOD - Cache parent transforms first
std::unordered_map<Entity, transform_component_s*> parentCache;
// ... populate cache ...
for (auto entity : view) {
    auto* parentTransform = parentCache[parent.entity];  // O(1) lookup
}
```

---

## Memory Layout Visualization

```
Traditional OOP (scattered heap allocations):
┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐
│Obj1 │───►│Obj2 │───►│Obj3 │───►│Obj4 │
└─────┘    └─────┘    └─────┘    └─────┘
  ↓          ↓          ↓          ↓
Random     Random     Random     Random
 heap       heap       heap       heap
 addr       addr       addr       addr

ECS (contiguous component arrays):
Transform Components:
┌──────┬──────┬──────┬──────┬──────┬──────┐
│  T1  │  T2  │  T3  │  T4  │  T5  │  T6  │  ← Cache-friendly!
└──────┴──────┴──────┴──────┴──────┴──────┘

Velocity Components:
┌──────┬──────┬──────┬──────┐
│  V1  │  V2  │  V3  │  V4  │  ← Cache-friendly!
└──────┴──────┴──────┴──────┘
```

---

## File Locations

| File | Purpose |
|------|---------|
| `src/Engine/Core/ECS/Registry/registry.hpp` | Core entity/component management |
| `src/Engine/Core/ECS/SystemManager/` | System orchestration |
| `src/Engine/Core/ECS/Utils/sparse_set/` | Sparse set implementation |
| `src/Engine/Core/ECS/ISystem.hpp` | System interface |
| `src/Engine/Lib/Components/` | Standard components |
| `src/Engine/Lib/Systems/` | Core systems |
