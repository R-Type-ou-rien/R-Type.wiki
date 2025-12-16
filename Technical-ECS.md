# Technical Documentation: ECS Architecture

This document provides the complete technical specification for the R-Type Entity Component System (ECS) engine. For high-level architecture overview, refer to [[Architecture|Architecture]].

---

## Document Information

| Metadata | Details |
| --- | --- |
| **Document** | Technical Specification |
| **Module** | ECS Game Engine |
| **Language** | C++17 |
| **Dependencies** | SFML 3.0 |

---

## 1. Introduction & Philosophy

### 1.1. Why Data-Oriented Design?

We moved from an **Object-Oriented Programming (OOP)** architecture to a **Data-Oriented Design (DOD)** architecture.

#### Before (OOP Approach)

```
┌─────────────────────────────────────────────────────────────┐
│  Entity Object                                               │
│  ├── Component* position    ──────> [Position data] (heap)  │
│  ├── Component* velocity    ──────> [Velocity data] (heap)  │
│  ├── Component* sprite      ──────> [Sprite data] (heap)    │
│  └── Component* health      ──────> [Health data] (heap)    │
└─────────────────────────────────────────────────────────────┘
```

**Problems:**
- **Pointer Chasing**: Data scattered across memory
- **Cache Misses**: CPU constantly waiting for RAM
- **Virtual Functions**: Slow `update()` calls through vtables
- **Complex Inheritance**: Deep class hierarchies

#### Now (DOD Approach)

```
┌─────────────────────────────────────────────────────────────┐
│  Entity = just an ID (uint32_t)                              │
│                                                              │
│  Position Pool:  [Pos0][Pos1][Pos2][Pos3][Pos4]... (contiguous)│
│  Velocity Pool:  [Vel0][Vel1][Vel2][Vel3][Vel4]... (contiguous)│
│  Sprite Pool:    [Spr0][Spr1][Spr2][Spr3][Spr4]... (contiguous)│
│  Health Pool:    [HP0 ][HP1 ][HP2 ][HP3 ][HP4 ]... (contiguous)│
└─────────────────────────────────────────────────────────────┘
```

**Advantages:**
- **Cache Locality**: Same-type data stored contiguously
- **CPU Efficiency**: Data read in blocks (cache lines)
- **No Virtual Functions**: Simple structs, no vtables
- **Composition over Inheritance**: Flexible entity creation

---

## 2. Core Concepts

### 2.1. Entity

An entity is **nothing more than a unique identifier**. It doesn't "own" anything physically.

```cpp
using Entity = uint32_t;
```

| Property | Value |
| --- | --- |
| **Type** | `uint32_t` |
| **Range** | 0 to 4,294,967,295 |
| **Purpose** | Unique identifier for game objects |
| **Storage** | No storage - just an ID number |

### 2.2. Component

A component is a **POD (Plain Old Data) struct**. It contains **no logic**, only raw data.

```cpp
// ✓ GOOD - Pure data struct
struct Position {
    float x;
    float y;
};

// ✗ BAD - Contains logic
struct Position {
    float x, y;
    void move(float dx, float dy) { x += dx; y += dy; }  // NO!
};
```

**Rules for Components:**
- No methods (except constructors)
- No inheritance
- No virtual functions
- Only public data members
- Prefer primitive types

### 2.3. System

A system is a **function that processes entities** with specific components. Systems contain all the game logic.

```cpp
class ISystem {
public:
    virtual ~ISystem() = default;
    virtual void update(Registry& registry, system_context context) = 0;
};
```

---

## 3. Data Structure: Sparse Set

The **Sparse Set** is the heart of our ECS engine. It keeps data contiguous while supporting sparse entity IDs.

### 3.1. Structure Overview

```
Entity IDs:     [0]  [1]  [2]  [3]  [4]  [5]  ...  [1000]
                 │    │    │              │          │
                 ▼    ▼    ▼              ▼          ▼
┌─────────────────────────────────────────────────────────────┐
│  SPARSE ARRAY (indexed by Entity ID)                         │
│  Maps Entity ID → Index in Dense Array                       │
│                                                              │
│  [0]=0  [1]=2  [2]=1  [3]=-1  [4]=-1  [5]=3  ...  [1000]=4  │
│    │      │      │      │       │       │            │       │
│    │      │      │    (none)  (none)    │            │       │
└────┼──────┼──────┼──────────────────────┼────────────┼───────┘
     │      │      │                      │            │
     ▼      ▼      ▼                      ▼            ▼
┌─────────────────────────────────────────────────────────────┐
│  DENSE ARRAY (contiguous data)                               │
│  Index:  [0]      [1]      [2]      [3]      [4]            │
│  Data:   [Data0]  [Data2]  [Data1]  [Data5]  [Data1000]     │
└─────────────────────────────────────────────────────────────┘
     │      │      │                      │            │
     ▼      ▼      ▼                      ▼            ▼
┌─────────────────────────────────────────────────────────────┐
│  REVERSE DENSE (Entity ID at each dense index)               │
│  Index:  [0]    [1]    [2]    [3]    [4]                    │
│  Entity: [0]    [2]    [1]    [5]    [1000]                 │
└─────────────────────────────────────────────────────────────┘
```

### 3.2. Operations Complexity

| Operation | Complexity | Description |
| --- | --- | --- |
| **Access** | O(1) | Direct index via `sparse[EntityID]` |
| **Iteration** | O(n) | Linear scan of dense array (cache-friendly) |
| **Add** | O(1) | Append to dense, update sparse |
| **Remove** | O(1) | Swap & Pop technique |
| **Has** | O(1) | Check sparse array bounds and value |

### 3.3. Swap & Pop Removal

When removing an element, we swap it with the last element to avoid holes:

```
Before removing Entity 1:
Dense:   [Data0] [Data1] [Data2] [Data3]
Reverse: [0]     [1]     [2]     [3]

Remove Entity 1 (index 1):
1. Swap Data1 with Data3 (last element)
2. Update sparse[3] to point to index 1
3. Pop the last element

After:
Dense:   [Data0] [Data3] [Data2]
Reverse: [0]     [3]     [2]
```

---

## 4. Implementation

### 4.1. ISparseSet Interface

```cpp
class ISparseSet {
public:
    virtual ~ISparseSet() = default;
    virtual void removeId(std::size_t Entity) = 0;
    virtual bool has(std::size_t Entity) const = 0;
};
```

### 4.2. SparseSet<T> Template

```cpp
template <typename data_type>
class SparseSet : public ISparseSet {
private:
    std::vector<int> _sparse;           // Entity ID → Dense Index
    std::vector<data_type> _dense;      // Contiguous component data
    std::vector<std::size_t> _reverse_dense;  // Dense Index → Entity ID

public:
    void addID(std::size_t id, const data_type& data);
    void removeId(std::size_t id) override;
    bool has(std::size_t id) const override;
    data_type& getDataFromId(std::size_t id);
    std::vector<data_type>& getDataList();
    std::vector<std::size_t>& getIdList();
};
```

### 4.3. Registry

The Registry is the **central manager** for all entities and component pools.

```cpp
class Registry {
private:
    Entity _nextId = 0;
    std::unordered_map<std::type_index, std::unique_ptr<ISparseSet>> _pools;
    std::vector<Entity> _deadEntities;

public:
    // Entity Management
    Entity createEntity();
    void destroyEntity(Entity id);

    // Component Management
    template <typename Component>
    void addComponent(Entity id, Component component);
    
    template <typename Component>
    void removeComponent(Entity entity);
    
    template <typename Component>
    Component& getComponent(Entity entity);
    
    template <typename Component>
    bool hasComponent(Entity entity);

    // Pool Access
    template <typename Component>
    SparseSet<Component>& getPool();
    
    template <typename Component>
    std::vector<Component>& getView();
    
    template <typename Component>
    std::vector<std::size_t>& getEntities();
    
    template <typename... Components>
    std::tuple<SparseSet<Components>&...> view();
};
```

### 4.4. SystemManager

```cpp
class SystemManager {
private:
    Registry& _registry;
    std::vector<std::unique_ptr<ISystem>> _systems;

public:
    explicit SystemManager(Registry& registry);
    
    template <typename T, typename... Args>
    void addSystem(Args&&... args);
    
    void updateAll(system_context context);
};
```

### 4.5. System Context

```cpp
struct system_context {
    float dt;                              // Delta time
    ResourceManager<sf::Texture>& texture_manager;
    sf::RenderWindow& window;
    InputManager& input;
};
```

---

## 5. Component Reference

### 5.1. Core Components

| Component | Fields | Description |
| --- | --- | --- |
| **transform_component_s** | `x, y, scale_x, scale_y, rotation` | Position and transformation |
| **Velocity2D** | `vx, vy` | Movement speed |
| **sprite2D_component_s** | `handle, dimension, is_animated, animation_speed, z_index` | Visual representation |
| **BoxCollisionComponent** | `collision, tagCollision, callbackOnCollide` | Collision detection |
| **TagComponent** | `tags` | Entity identification tags |
| **ResourceComponent** | `resources, empty_effects` | Health, mana, etc. |

### 5.2. Component Definitions

#### Transform Component
```cpp
struct transform_component_s {
    float x;
    float y;
    float scale_x = 1.0;
    float scale_y = 1.0;
    float rotation = 0;
};
```

#### Velocity Component
```cpp
struct Velocity2D {
    float vx;
    float vy;
};
```

#### Sprite Component
```cpp
struct sprite2D_component_s {
    handle_t<sf::Texture> handle;
    rect dimension = {0.0f, 0.0f, 0.0f, 0.0f};
    bool is_animated = false;
    float animation_speed = 0;
    int current_animation_frame = 0;
    float last_animation_update = 0;
    int z_index = 0;
};
```

#### Collision Component
```cpp
struct BoxCollisionComponent {
    CollidedEntity collision;
    std::vector<std::string> tagCollision;
    std::function<void(Registry&, system_context, Entity)> callbackOnCollide;
};
```

#### Tag Component
```cpp
struct TagComponent {
    std::vector<std::string> tags;
};
```

#### Resource Component
```cpp
struct ResourceStat {
    float current;
    float max;
    float regenRate;
};

struct ResourceComponent {
    std::map<std::string, ResourceStat> resources;
    std::map<std::string, std::function<void()>> empty_effects;
};
```

### 5.3. Gameplay Components

#### Action Script Component
```cpp
using ActionCallback = std::function<void(Registry&, system_context, Entity)>;

struct ActionScript {
    std::unordered_map<Action, ActionCallback> actionOnPressed;
    std::unordered_map<Action, ActionCallback> actionOnReleased;
    std::unordered_map<Action, ActionCallback> actionPressed;
};
```

#### Pattern Component (AI)
```cpp
struct PatternComponent {
    std::vector<std::pair<float, float>> waypoints;
    int current_index = 0;
    float speed = 100.0f;
    bool loop = false;
    bool is_active = true;
};
```

#### Shooter Component
```cpp
struct Shooter {
    sf::Keyboard::Key shootKey;
    float projectileSpeed;
    float projectileLifetime;
    float fireRate;
    float timeSinceLastShot = 0.f;
};
```

#### Background Component
```cpp
struct BackgroundComponent {
    handle_t<sf::Texture> texture_handle;
    float x_offset = 0.f;
    float scroll_speed = 0.f;
};
```

### 5.4. R-Type Specific Components

| Component | Fields | Description |
| --- | --- | --- |
| **ChargeSystemComponent** | `current_charge, state` | Charged shot system |
| **CompanionControllerComponent** | `id_follow, state` | Force module attachment |
| **ScoreComponent** | `point_value` | Enemy score value |
| **NetworkIdentityComponent** | `netId, isMyPlayer, lastUpdateTick` | Network synchronization |

---

## 6. System Reference

### 6.1. System Execution Order

```
┌─────────────────────────────────────────────────────────────┐
│                    GAME LOOP                                 │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  1. BackgroundSystem    - Render scrolling backgrounds      │
├─────────────────────────────────────────────────────────────┤
│  2. RenderSystem        - Draw all sprites                  │
├─────────────────────────────────────────────────────────────┤
│  3. InputSystem         - Update input states               │
├─────────────────────────────────────────────────────────────┤
│  4. BoxCollision        - Detect collisions                 │
├─────────────────────────────────────────────────────────────┤
│  5. ActionScriptSystem  - Execute player actions            │
├─────────────────────────────────────────────────────────────┤
│  6. PatternSystem       - Update AI movement patterns       │
├─────────────────────────────────────────────────────────────┤
│  7. PhysicsSystem       - Apply velocities to positions     │
└─────────────────────────────────────────────────────────────┘
```

### 6.2. System Implementations

#### PhysicsSystem
Updates entity positions based on their velocities.

```cpp
void PhysicsSystem::update(Registry& registry, system_context context) {
    auto& velocities = registry.getView<Velocity2D>();
    const auto& entities = registry.getEntities<Velocity2D>();

    for (size_t i = 0; i < entities.size(); ++i) {
        Entity entity = entities[i];
        if (registry.hasComponent<transform_component_s>(entity)) {
            auto& pos = registry.getComponent<transform_component_s>(entity);
            auto& vel = velocities[i];
            pos.x += vel.vx * context.dt;
            pos.y += vel.vy * context.dt;
        }
    }
}
```

#### RenderSystem
Draws all entities with sprite components.

```cpp
void RenderSystem::update(Registry& registry, system_context context) {
    const auto& entityIds = registry.getEntities<sprite2D_component_s>();

    for (Entity entity : entityIds) {
        if (registry.hasComponent<transform_component_s>(entity)) {
            transform_component_s& transform = registry.getComponent<transform_component_s>(entity);
            sprite2D_component_s& spriteData = registry.getComponent<sprite2D_component_s>(entity);
            drawEntity(transform, spriteData, context);
        }
    }
}
```

#### BoxCollisionSystem
Detects collisions between entities based on tags.

```cpp
void BoxCollision::update(Registry& registry, system_context context) {
    auto& entities = registry.getEntities<BoxCollisionComponent>();

    // Clear previous collisions
    for (auto entity : entities) {
        auto& col = registry.getComponent<BoxCollisionComponent>(entity);
        col.collision.tags.clear();
    }

    // Check all pairs
    for (auto entity_a : entities) {
        // ... collision detection logic
        if (collision_detected) {
            collision_comp.collision.tags.push_back(entity_b);
        }
        
        // Execute callback if collision occurred
        if (collision_comp.callbackOnCollide && !collision_comp.collision.tags.empty())
            collision_comp.callbackOnCollide(registry, context, entity_a);
    }
}
```

#### ActionScriptSystem
Executes bound action callbacks based on input.

```cpp
void ActionScriptSystem::update(Registry& registry, system_context context) {
    std::vector<size_t> entities = registry.getEntities<ActionScript>();

    for (auto entity : entities) {
        ActionScript script = registry.getComponent<ActionScript>(entity);

        for (auto [action_name, function] : script.actionOnPressed) {
            if (context.input.isJustPressed(action_name))
                function(registry, context, entity);
        }

        for (auto [action_name, function] : script.actionPressed) {
            if (context.input.isPressed(action_name))
                function(registry, context, entity);
        }

        for (auto [action_name, function] : script.actionOnReleased) {
            if (context.input.isJustReleased(action_name))
                function(registry, context, entity);
        }
    }
}
```

#### PatternSystem
Updates AI entity movement along waypoint paths.

```cpp
void PatternSystem::update(Registry& registry, system_context context) {
    const auto& entities = registry.getEntities<PatternComponent>();
    float tolerance = 5.0f;

    for (auto entity : entities) {
        auto& transform = registry.getComponent<transform_component_s>(entity);
        auto& path = registry.getComponent<PatternComponent>(entity);

        if (!path.is_active || path.waypoints.empty())
            continue;

        std::pair<float, float> target = path.waypoints[path.current_index];
        float distance = /* calculate distance */;

        if (distance <= tolerance) {
            path.current_index++;
            if (path.current_index >= path.waypoints.size()) {
                path.loop ? path.current_index = 0 : path.is_active = false;
            }
        } else {
            // Move towards target
            transform.x += (dx / distance) * path.speed * context.dt;
            transform.y += (dy / distance) * path.speed * context.dt;
        }
    }
}
```

#### ResourceSystem
Handles resource regeneration and empty effects.

```cpp
void ResourceSystem::update(Registry& registry, system_context context) {
    auto& entities = registry.getEntities<ResourceComponent>();

    for (auto entity : entities) {
        ResourceComponent& resComp = registry.getComponent<ResourceComponent>(entity);

        for (auto& [type, stat] : resComp.resources) {
            // Apply regeneration
            if (stat.regenRate != 0.0f)
                stat.current += stat.regenRate * context.dt;

            // Clamp to max
            if (stat.current > stat.max)
                stat.current = stat.max;

            // Trigger empty effect
            if (stat.current <= 0.0f) {
                stat.current = 0.0f;
                if (resComp.empty_effects.count(type))
                    resComp.empty_effects[type]();
            }
        }
    }
}
```

---

## 7. Input System

### 7.1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     InputManager                             │
├─────────────────────────────────────────────────────────────┤
│  ActionRegistry        - Registered action names            │
│  _bindings             - Action → InputBinding[]            │
│  _states               - Action → ActionState               │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     InputBinding                             │
├─────────────────────────────────────────────────────────────┤
│  • Keyboard Key                                              │
│  • Mouse Button                                              │
│  • Gamepad Button                                            │
│  • Gamepad Axis (joystick, trigger)                         │
└─────────────────────────────────────────────────────────────┘
```

### 7.2. Input Types

```cpp
enum class InputDeviceType {
    Keyboard,
    MouseButton,
    GamepadButton,
    GamepadAxis,
};

struct InputBinding {
    InputDeviceType device = InputDeviceType::Keyboard;
    sf::Keyboard::Key key = sf::Keyboard::Key::Unknown;
    sf::Mouse::Button mouseButton = sf::Mouse::Button::Left;
    unsigned int joystickId = 0;
    unsigned int joystickButton = 0;
    sf::Joystick::Axis axis = sf::Joystick::Axis::X;
    float axisThreshold = 50.f;
    int axisSign = +1;
};
```

### 7.3. Action States

```cpp
struct ActionState {
    bool pressed = false;
    bool justPressed = false;
    bool justReleased = false;
    float holdTime = 0.f;
    float lastReleaseHoldTime = 0.f;
};
```

### 7.4. InputManager API

| Method | Description |
| --- | --- |
| `bindAction(action, binding)` | Bind an input to an action |
| `update(dt)` | Update all input states |
| `isPressed(action)` | Check if action is currently held |
| `isJustPressed(action)` | Check if action was just pressed this frame |
| `isJustReleased(action)` | Check if action was just released this frame |
| `isShortPress(action, threshold)` | Check for tap (hold < threshold) |
| `isLongPress(action, threshold)` | Check for hold (hold >= threshold) |

### 7.5. Usage Example

```cpp
// Setup bindings
InputManager input;
input.bindAction("MoveUp", { InputDeviceType::Keyboard, sf::Keyboard::Key::Z });
input.bindAction("MoveUp", { InputDeviceType::Keyboard, sf::Keyboard::Key::W });
input.bindAction("Shoot", { InputDeviceType::Keyboard, sf::Keyboard::Key::Space });

// Gamepad support
InputBinding padShoot;
padShoot.device = InputDeviceType::GamepadButton;
padShoot.joystickId = 0;
padShoot.joystickButton = 0;  // A button
input.bindAction("Shoot", padShoot);

// In game loop
input.update(dt);

if (input.isPressed("MoveUp")) { /* move */ }
if (input.isJustPressed("Shoot")) { /* fire */ }
if (input.isLongPress("Shoot", 0.5f)) { /* charged shot */ }
```

---

## 8. Actor Abstraction Layer

The engine provides an **Actor abstraction** for easier entity manipulation.

### 8.1. Class Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                        AActor                                │
│  Base class for all game objects                            │
│  Components: TagComponent, transform_component_s,           │
│              BoxCollisionComponent                          │
└─────────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
┌─────────────────────┐       ┌─────────────────────┐
│    StaticActor      │       │   DynamicActor      │
│  (alias for AActor) │       │  + Velocity2D       │
│                     │       │  + ActionScript     │
│  Use for:           │       │  + ResourceComponent│
│  - Backgrounds      │       │  + PatternComponent │
│  - Obstacles        │       │                     │
│  - UI elements      │       │  Use for:           │
│                     │       │  - Players          │
└─────────────────────┘       │  - Enemies          │
                              │  - Projectiles      │
                              └─────────────────────┘
```

### 8.2. AActor API

```cpp
class AActor {
public:
    AActor(ECS& ecs, const std::string name);
    virtual ~AActor();

    Entity getId();

    // Tags
    std::vector<std::string> getTags();
    void setTags(const std::vector<std::string> tags);
    void addTag(const std::string tag);
    void removeTag(const std::string tag);

    // Transform
    std::pair<float, float> getPosition();
    void setPosition(std::pair<float, float> pos);
    float getRotation();
    void setRotation(float rotation);
    void setScale(std::pair<float, float> scale);
    std::pair<float, float> getScale();

    // Sprite
    void setTexture(const std::string pathname);
    void setTextureDimension(rect dimension);
    void setAnimation(bool state);
    void setAnimationSpeed(float speed);
    void setDisplayLayer(int layer);

    // Collision
    void setCollisionTags(std::vector<std::string> tags);
    void addCollisionTag(const std::string tag);
    void removeCollisionTag(const std::string tag);
};
```

### 8.3. DynamicActor API

```cpp
class DynamicActor : public AActor {
public:
    DynamicActor(ECS& ecs, bool playable, const std::string name);

    // Resources (Health, Mana, etc.)
    void addResourceStat(const std::string res_name, ResourceStat& resource);
    float getMaxResourceStat(const std::string res_name);
    float getCurrentResourceStat(const std::string res_name);
    void setCurrentResourceStat(const std::string res_name, float current);
    void addEmptyEffect(const std::string res_name, std::function<void()> effect);

    // Velocity
    void setVelocity(std::pair<float, float> velocity);
    std::pair<float, float> getVelocity();

    // AI Patterns (for non-playable entities)
    void setPattern(std::vector<std::pair<float, float>> waypoints);
    void setPatternActive(bool state);
    void setPatternLoop(bool state);
    void setPatternSpeed(float speed);

    // Input Callbacks (for playable entities)
    void bindActionCallbackOnPressed(Action action, ActionCallback callback);
    void bindActionCallbackPressed(Action action, ActionCallback callback);
    void bindActionCallbackOnReleased(Action action, ActionCallback callback);
};
```

---

## 9. Resource Management

### 9.1. Slot Map

A generational index-based container for safe resource handles.

```cpp
template <typename data_type>
struct handle_t {
    uint32_t id;
    uint32_t generation;
    
    bool operator==(const handle_t& handle) const;
    static handle_t Null();
};

template <typename data_type>
class SlotMap {
public:
    handle_t<data_type> insert(const data_type& data);
    bool has(handle_t<data_type> handle);
    std::optional<std::reference_wrapper<data_type>> get_data(handle_t<data_type> handle);
    void remove(handle_t<data_type> handle);
};
```

### 9.2. ResourceManager

```cpp
template <typename T>
class ResourceManager {
public:
    handle_t<T> load_resource(const std::string& path, T resource);
    bool is_loaded(const std::string& path);
    std::optional<handle_t<T>> get_handle(const std::string& path);
    bool has_resource(handle_t<T> handle);
    std::optional<std::reference_wrapper<T>> get_resource(handle_t<T> handle);
};
```

---

## 10. Game Engine Integration

### 10.1. ECS Class

```cpp
class ECS {
public:
    Registry registry;
    SystemManager systems;
    ResourceManager<sf::Texture> _textureManager;
    InputManager input;

    ECS();
    ECS(unsigned int width, unsigned int height, const std::string& title);
    
    void update(system_context context);
    sf::RenderWindow& getWindow();
};
```

### 10.2. ClientGameEngine

```cpp
class ClientGameEngine {
public:
    explicit ClientGameEngine(std::string window_name);
    
    int init();
    int run();
    
    void setUserFunction(std::function<void(ECS& ecs)> user_function);
    void setInitFunction(std::function<void(ECS& ecs)> user_function);
};
```

### 10.3. Usage Example

```cpp
int main() {
    ClientGameEngine engine("R-Type");

    // Setup function (called once at start)
    engine.setInitFunction([](ECS& ecs) {
        // Create player
        DynamicActor player(ecs, true, "Player");
        player.setPosition({100, 300});
        player.setTexture("assets/player.png");
        
        ResourceStat health = {100, 100, 0};
        player.addResourceStat("health", health);
        
        // Bind inputs
        ecs.input.bindAction("MoveUp", {InputDeviceType::Keyboard, sf::Keyboard::Key::Z});
        player.bindActionCallbackPressed("MoveUp", [](Registry& reg, system_context ctx, Entity e) {
            auto& vel = reg.getComponent<Velocity2D>(e);
            vel.vy = -200.f;
        });
    });

    // Update function (called every frame)
    engine.setUserFunction([](ECS& ecs) {
        // Custom per-frame logic
    });

    return engine.run();
}
```

---

## 11. Creating Custom Systems

### 11.1. System Template

```cpp
#pragma once
#include "ISystem.hpp"

class MyCustomSystem : public ISystem {
public:
    MyCustomSystem() = default;
    ~MyCustomSystem() = default;

    void update(Registry& registry, system_context context) override {
        const auto& entities = registry.getEntities<MyComponent>();

        for (auto entity : entities) {
            if (!registry.hasComponent<OtherRequiredComponent>(entity))
                continue;

            auto& myComp = registry.getComponent<MyComponent>(entity);
            auto& otherComp = registry.getComponent<OtherRequiredComponent>(entity);

            // Your logic here
            myComp.value += otherComp.modifier * context.dt;
        }
    }
};
```

### 11.2. Registering Systems

```cpp
// In ClientGameEngine::init() or your setup code
_ecs.systems.addSystem<MyCustomSystem>();
_ecs.systems.addSystem<AnotherSystem>(constructor_arg1, constructor_arg2);
```

---

## 12. Performance Guidelines

### 12.1. Do's

| Practice | Reason |
| --- | --- |
| Keep components small | Better cache utilization |
| Use contiguous iteration | `getView<T>()` returns dense array |
| Batch similar operations | Process all entities of same type together |
| Prefer composition | Combine simple components vs. complex ones |

### 12.2. Don'ts

| Anti-Pattern | Reason |
| --- | --- |
| Virtual functions in components | Breaks cache efficiency |
| Pointers in components | Causes pointer chasing |
| Large components | Wastes cache space |
| Nested entity lookups | O(n²) performance |

### 12.3. Iteration Best Practices

```cpp
// ✓ GOOD - Single iteration over dense array
const auto& entities = registry.getEntities<Velocity2D>();
auto& velocities = registry.getView<Velocity2D>();

for (size_t i = 0; i < entities.size(); ++i) {
    Entity entity = entities[i];
    if (registry.hasComponent<transform_component_s>(entity)) {
        auto& vel = velocities[i];
        auto& pos = registry.getComponent<transform_component_s>(entity);
        // Process...
    }
}

// ✗ BAD - Repeated getComponent calls
for (auto entity : registry.getEntities<Velocity2D>()) {
    auto& vel = registry.getComponent<Velocity2D>(entity);  // Extra lookup
    // ...
}
```

---

## Related Documentation

| Document | Description |
| --- | --- |
| [[Architecture|Architecture]] | High-level system overview |
| [[Technical-Network|Technical-Network]] | Network protocol specification |
| [[Technical-Client|Technical-Client]] | Client architecture |
| [[Technical-Server|Technical-Server]] | Server architecture |
| [[Contributing-Guide|Contributing-Guide]] | Code style guidelines |