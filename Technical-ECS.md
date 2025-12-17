# Technical Documentation: ECS Architecture

This document provides the complete technical specification for the ECS (Entity Component System) game engine. This documentation covers **core components and systems** that are reusable across all games built with this engine.

For game-specific components and systems, refer to the respective game documentation.

---

## Document Information

| Metadata | Details |
| --- | --- |
| **Document** | Technical Specification |
| **Module** | ECS Game Engine (Core) |
| **Language** | C++17 |
| **Dependencies** | SFML 3.0 |

---

## 1. Introduction & Philosophy

### 1.1. Why Data-Oriented Design?

We use a **Data-Oriented Design (DOD)** architecture instead of traditional Object-Oriented Programming (OOP).

#### Traditional OOP Approach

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

* **Pointer Chasing**: Data scattered across memory
* **Cache Misses**: CPU constantly waiting for RAM
* **Virtual Functions**: Slow `update()` calls through vtables
* **Complex Inheritance**: Deep class hierarchies

#### Data-Oriented Design Approach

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

* **Cache Locality**: Same-type data stored contiguously
* **CPU Efficiency**: Data read in blocks (cache lines)
* **No Virtual Functions**: Simple structs, no vtables
* **Composition over Inheritance**: Flexible entity creation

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

**Rules for Components:**

* No methods (except constructors)
* No inheritance
* No virtual functions
* Only public data members
* Prefer primitive types

### 2.3. System

A system is a **function that processes entities** with specific components. Systems contain all the game logic.

```cpp
class ISystem {
public:
    virtual ~ISystem() = default;
    virtual void update(Registry& registry, system_context context) = 0;
};
```

### 2.4. How They Work Together

```
┌─────────────────────────────────────────────────────────────┐
│                        ENTITIES                              │
│  Player #1    Enemy #5    Bullet #12    PowerUp #3          │
└─────────────────────────────────────────────────────────────┘
        │           │           │             │
        ▼           ▼           ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                       COMPONENTS                             │
│                                                              │
│  Player #1:  [Position] [Velocity] [Sprite] [Health]        │
│  Enemy #5:   [Position] [Velocity] [Sprite] [Health]        │
│  Bullet #12: [Position] [Velocity] [Sprite]                 │
│  PowerUp #3: [Position] [Sprite]                            │
└─────────────────────────────────────────────────────────────┘
        │           │           │             │
        ▼           ▼           ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                        SYSTEMS                               │
│                                                              │
│  PhysicsSystem:   Updates [Position] using [Velocity]       │
│  RenderSystem:    Draws entities with [Position][Sprite]    │
│  CollisionSystem: Checks [Position][Hitbox] overlaps        │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Data Structure: Sparse Set

The **Sparse Set** is the heart of our ECS engine. It keeps data contiguous while supporting sparse entity IDs.

### 3.1. Structure Overview

The Sparse Set uses three synchronized arrays:

| Array | Purpose |
| --- | --- |
| **Sparse** | Maps Entity ID → Index in Dense array |
| **Dense** | Contiguous storage of component data |
| **Reverse Dense** | Maps Dense index → Entity ID |

```
Entity IDs:     [0]  [1]  [2]  [3]  [4]  [5]  ...  [1000]
                 │    │    │              │          │
                 ▼    ▼    ▼              ▼          ▼
┌─────────────────────────────────────────────────────────────┐
│  SPARSE ARRAY (indexed by Entity ID)                         │
│  [0]=0  [1]=2  [2]=1  [3]=-1  [4]=-1  [5]=3  ...  [1000]=4  │
└─────────────────────────────────────────────────────────────┘
                 │    │    │              │          │
                 ▼    ▼    ▼              ▼          ▼
┌─────────────────────────────────────────────────────────────┐
│  DENSE ARRAY (contiguous data)                               │
│  [0]       [1]       [2]       [3]       [4]                │
│  Data(0)   Data(2)   Data(1)   Data(5)   Data(1000)         │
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

When removing an element, we swap it with the last element to avoid holes in the dense array:

```
Before removing Entity 1 (at index 1):
Dense:   [Data0] [Data1] [Data2] [Data3]

Step 1: Swap Data1 with Data3 (last element)
Step 2: Update sparse[3] to point to index 1
Step 3: Pop the last element

After:
Dense:   [Data0] [Data3] [Data2]
```

This maintains contiguous data for cache-efficient iteration.

---

## 4. Core Classes

### 4.1. ISparseSet Interface

```cpp
class ISparseSet {
public:
    virtual ~ISparseSet() = default;
    virtual void removeId(std::size_t entity) = 0;
    virtual bool has(std::size_t entity) const = 0;
};
```

### 4.2. SparseSet\<T\>

```cpp
template <typename T>
class SparseSet : public ISparseSet {
public:
    void addID(std::size_t id, const T& data);
    void removeId(std::size_t id) override;
    bool has(std::size_t id) const override;
    T& getDataFromId(std::size_t id);
    std::vector<T>& getDataList();
    std::vector<std::size_t>& getIdList();
};
```

### 4.3. Registry

The Registry is the **central manager** for all entities and component pools.

```cpp
class Registry {
public:
    // Entity Management
    Entity createEntity();
    void destroyEntity(Entity id);

    // Component Management
    template <typename T> void addComponent(Entity id, T component);
    template <typename T> void removeComponent(Entity entity);
    template <typename T> T& getComponent(Entity entity);
    template <typename T> bool hasComponent(Entity entity);

    // Pool Access (for Systems)
    template <typename T> SparseSet<T>& getPool();
    template <typename T> std::vector<T>& getView();
    template <typename T> std::vector<std::size_t>& getEntities();
};
```

### 4.4. SystemManager

```cpp
class SystemManager {
public:
    explicit SystemManager(Registry& registry);
    
    template <typename T, typename... Args>
    void addSystem(Args&&... args);
    
    void updateAll(system_context context);
};
```

### 4.5. System Context

Passed to all systems during update, provides access to engine resources.

```cpp
struct system_context {
    float dt;                                    // Delta time (seconds)
    ResourceManager<sf::Texture>& texture_manager;
    sf::RenderWindow& window;
    InputManager& input;
};
```

---

## 5. Core Components

These components are **generic and reusable** across all games.

### 5.1. Overview

| Component | Purpose |
| --- | --- |
| **transform\_component\_s** | Position, scale, and rotation |
| **Velocity2D** | Movement speed |
| **sprite2D\_component\_s** | Visual representation |
| **TagComponent** | Entity identification |
| **BoxCollisionComponent** | Collision detection |
| **ResourceComponent** | Generic resources (health, mana, etc.) |
| **BackgroundComponent** | Scrolling backgrounds |

### 5.2. Transform Component

Stores position, scale, and rotation for an entity.

```cpp
struct transform_component_s {
    float x;
    float y;
    float scale_x = 1.0f;
    float scale_y = 1.0f;
    float rotation = 0.0f;
};
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x` | float | - | X position in world space |
| `y` | float | - | Y position in world space |
| `scale_x` | float | 1.0 | Horizontal scale factor |
| `scale_y` | float | 1.0 | Vertical scale factor |
| `rotation` | float | 0.0 | Rotation in degrees |

### 5.3. Velocity Component

Stores movement speed for physics calculations.

```cpp
struct Velocity2D {
    float vx;
    float vy;
};
```

| Field | Type | Description |
| --- | --- | --- |
| `vx` | float | Horizontal velocity (pixels/second) |
| `vy` | float | Vertical velocity (pixels/second) |

### 5.4. Sprite Component

Stores visual representation data for rendering.

```cpp
struct rect {
    float x, y, width, height;
};

struct sprite2D_component_s {
    handle_t<sf::Texture> handle;
    rect dimension = {0, 0, 0, 0};
    bool is_animated = false;
    float animation_speed = 0;
    int current_animation_frame = 0;
    float last_animation_update = 0;
    int z_index = 0;
};
```

| Field | Type | Description |
| --- | --- | --- |
| `handle` | handle\_t | Reference to texture in ResourceManager |
| `dimension` | rect | Source rectangle for sprite sheets |
| `is_animated` | bool | Enable frame animation |
| `animation_speed` | float | Frames per second |
| `z_index` | int | Render order (higher = front) |

### 5.5. Tag Component

Stores identification tags for entity categorization.

```cpp
struct TagComponent {
    std::vector<std::string> tags;
};
```

Used for:

* Entity identification ("Player", "Enemy", "Projectile")
* Collision filtering
* Group operations

### 5.6. Collision Component

Stores collision detection data and callbacks.

```cpp
struct CollidedEntity {
    std::vector<Entity> tags;
};

struct BoxCollisionComponent {
    CollidedEntity collision;
    std::vector<std::string> tagCollision;
    std::function<void(Registry&, system_context, Entity)> callbackOnCollide;
};
```

| Field | Type | Description |
| --- | --- | --- |
| `collision` | CollidedEntity | Entities currently colliding with this one |
| `tagCollision` | vector\<string\> | Tags this entity can collide with |
| `callbackOnCollide` | function | Callback when collision occurs |

### 5.7. Resource Component

Generic resource system for health, mana, stamina, or any consumable stat.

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

| Field | Type | Description |
| --- | --- | --- |
| `resources` | map | Named resources ("health", "mana", etc.) |
| `empty_effects` | map | Callbacks when resource reaches 0 |

### 5.8. Background Component

Stores scrolling background data.

```cpp
struct BackgroundComponent {
    handle_t<sf::Texture> texture_handle;
    float x_offset = 0.f;
    float scroll_speed = 0.f;
};
```

---

## 6. Core Systems

### 6.1. System Execution Order

```
┌─────────────────────────────────────────────────────────────┐
│  1. InputSystem         - Update input states               │
├─────────────────────────────────────────────────────────────┤
│  2. PhysicsSystem       - Apply velocities to positions     │
├─────────────────────────────────────────────────────────────┤
│  3. BoxCollisionSystem  - Detect collisions                 │
├─────────────────────────────────────────────────────────────┤
│  4. ResourceSystem      - Update resources (regen, effects) │
├─────────────────────────────────────────────────────────────┤
│  5. BackgroundSystem    - Render scrolling backgrounds      │
├─────────────────────────────────────────────────────────────┤
│  6. RenderSystem        - Draw all sprites                  │
└─────────────────────────────────────────────────────────────┘
```

### 6.2. InputSystem

**Processes:** InputManager

**Responsibility:** Updates all input states from keyboard, mouse, and gamepad each frame.

```cpp
class InputSystem : public ISystem {
public:
    explicit InputSystem(InputManager& input);
    void update(Registry& registry, system_context context) override;
};
```

### 6.3. PhysicsSystem

**Processes:** Entities with `Velocity2D` + `transform_component_s`

**Responsibility:** Applies velocity to position each frame, using delta time for frame-independent movement.

```cpp
class PhysicsSystem : public ISystem {
public:
    void update(Registry& registry, system_context context) override;
};
```

**Logic:**

```
For each entity with Velocity2D:
    position.x += velocity.vx * deltaTime
    position.y += velocity.vy * deltaTime
```

### 6.4. BoxCollisionSystem

**Processes:** Entities with `BoxCollisionComponent` + `transform_component_s` + `TagComponent`

**Responsibility:** Detects AABB collisions between entities, filtered by tags, and executes callbacks.

```cpp
class BoxCollision : public ISystem {
public:
    void update(Registry& registry, system_context context) override;
};
```

**Logic:**

```
1. Clear all collision lists from previous frame
2. For each pair of collidable entities:
   - Check if tags match collision filter
   - Check AABB overlap
   - If collision: add to collision list
3. Execute callbacks for entities with collisions
```

### 6.5. ResourceSystem

**Processes:** Entities with `ResourceComponent`

**Responsibility:** Handles resource regeneration and triggers empty callbacks.

```cpp
class ResourceSystem : public ISystem {
public:
    void update(Registry& registry, system_context context) override;
};
```

**Logic:**

```
For each resource in entity:
    current += regenRate * deltaTime
    Clamp to [0, max]
    If current <= 0: trigger empty_effect callback
```

### 6.6. BackgroundSystem

**Processes:** Entities with `BackgroundComponent`

**Responsibility:** Updates scroll offset and renders tiled repeating backgrounds.

```cpp
class BackgroundSystem : public ISystem {
public:
    void update(Registry& registry, system_context context) override;
};
```

### 6.7. RenderSystem

**Processes:** Entities with `sprite2D_component_s` + `transform_component_s`

**Responsibility:** Draws all visible entities to the screen.

```cpp
class RenderSystem : public ISystem {
public:
    void update(Registry& registry, system_context context) override;
};
```

**Logic:**

```
For each entity with Sprite:
    Get texture from ResourceManager
    Apply source rectangle (for sprite sheets)
    Apply transform (position, scale, rotation)
    Draw to window
```

---

## 7. Input System

### 7.1. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     InputManager                             │
├─────────────────────────────────────────────────────────────┤
│  Bindings:  Action Name → List of InputBindings             │
│  States:    Action Name → Current ActionState               │
└─────────────────────────────────────────────────────────────┘
```

### 7.2. Supported Input Types

| Type | Description |
| --- | --- |
| **Keyboard** | Any keyboard key |
| **Mouse Button** | Left, Right, Middle, etc. |
| **Gamepad Button** | Controller buttons (A, B, X, Y, etc.) |
| **Gamepad Axis** | Joysticks and triggers with threshold |

### 7.3. Action State

Each action tracks its current state:

| Field | Type | Description |
| --- | --- | --- |
| `pressed` | bool | Currently held down |
| `justPressed` | bool | Pressed this frame (rising edge) |
| `justReleased` | bool | Released this frame (falling edge) |
| `holdTime` | float | Duration held in seconds |

### 7.4. InputManager API

| Method | Description |
| --- | --- |
| `bindAction(action, binding)` | Bind an input to an action name |
| `update(dt)` | Update all input states (call each frame) |
| `isPressed(action)` | Check if action is currently held |
| `isJustPressed(action)` | Check if action was pressed this frame |
| `isJustReleased(action)` | Check if action was released this frame |
| `isShortPress(action, threshold)` | Check for tap (hold < threshold) |
| `isLongPress(action, threshold)` | Check for hold (hold >= threshold) |

---

## 8. Resource Management

### 8.1. Handle System

Resources are accessed via **handles** instead of raw pointers. Handles include a generation counter to detect stale references.

```cpp
template <typename T>
struct handle_t {
    uint32_t id;
    uint32_t generation;
};
```

### 8.2. ResourceManager API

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

## 9. Engine Integration

### 9.1. ECS Class

Main engine class combining all subsystems.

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

### 9.2. ClientGameEngine

High-level game engine wrapper.

```cpp
class ClientGameEngine {
public:
    explicit ClientGameEngine(std::string window_name);
    
    void setInitFunction(std::function<void(ECS&)> init_func);
    void setUserFunction(std::function<void(ECS&)> update_func);
    
    int init();
    int run();
};
```

| Method | Description |
| --- | --- |
| `setInitFunction` | Called once at startup (create entities, bind inputs) |
| `setUserFunction` | Called every frame (custom game logic) |
| `init` | Initialize engine and systems |
| `run` | Start game loop |

---

## 10. Creating Custom Systems

### 10.1. System Template

```cpp
class MySystem : public ISystem {
public:
    void update(Registry& registry, system_context context) override {
        const auto& entities = registry.getEntities<MyComponent>();
        
        for (auto entity : entities) {
            // Check for required components
            // Process entity
        }
    }
};
```

### 10.2. Registration

```cpp
ecs.systems.addSystem<MySystem>();
ecs.systems.addSystem<OtherSystem>(constructor_args...);
```

---

## 11. Performance Guidelines

### 11.1. Best Practices

| Practice | Reason |
| --- | --- |
| Keep components small | Better cache utilization |
| Use `getView<T>()` for iteration | Returns contiguous dense array |
| Batch similar operations | Process all entities of same type together |
| Prefer composition | Combine simple components vs. complex ones |

### 11.2. Anti-Patterns

| Anti-Pattern | Reason |
| --- | --- |
| Virtual functions in components | Breaks cache efficiency |
| Pointers in components | Causes pointer chasing |
| Large components | Wastes cache space |
| Nested entity lookups in loops | O(n²) performance |

---

## Related Documentation

| Document | Description |
| --- | --- |
| [Home](Home) | Project overview and architecture |
| [Technical-Network](Technical-Network) | Network protocol specification |
| [How-to-contribute](How-to-contribute) | Contribution guidelines |
| [CI-Documentation](CI-Documentation) | CI/CD pipeline |