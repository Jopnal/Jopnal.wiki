Collision shapes are an important part of the engines physics system. Whenever creating physics components they need to have a collision shape assigned for them. See [RigidBody](https://github.com/Jopnal/Jopnal/wiki/Rigid-Body) for detailed info about implementation.

## Usage
Collision shapes are used as resources (see [Resource Manager](https://github.com/Jopnal/Jopnal/wiki/Resource-Manager)) and thus need to be loaded with `Resource Manager`. For example when loading a BoxShape:
```C++
// Collision shape as template argument
// For parameters: Name for the resource and the shapes load methods parameters
auto& boxShape = jop::ResourceManager::getNamed<jop::BoxShape>("Box", 2.f);
```

## Collision Shapes
There are plenty of pre-made collision shapes to choose from to achieve the best results in your case scenario both in 2D and 3D. In order to load them properly you need to pass the right arguments for the load methods that vary with each shape.

### 3D Shapes
* BoxShape           - `load(const float size) or load(const glm::vec3& extents)`
* CapsuleShape       - `load(const float radius, const float height)`
* CompoundShape      - Combination of shapes (See [CompoundShape](https://github.com/Jopnal/Jopnal/wiki/CompoundShape))
* ConeShape          - `load(const float radius, const float height)`
* ConvexHullShape    - Create custom shape from triangles (See [ConvexHullShape](https://github.com/Jopnal/Jopnal/wiki/ConvexHullShape))
* CylinderShape      - `load(const glm::vec3& extents)`
* InfinitePlaneShape - `bool load(const glm::vec3& normal) (by default (0.f, 1.f, 0.f)`
* RectangleShape     - `load(const float size) or load(const glm::vec3& extents)`
* SphereShape        - `load(const float radius)`
* TerrainShape       - See [TerrainShape](https://github.com/Jopnal/Jopnal/wiki/TerrainShape)

### 2D Shapes
* CircleShape     - `load(const float radius)`
* ConvexHullShape - Create custom shape from triangles (See [ConvexHullShape](https://github.com/Jopnal/Jopnal/wiki/ConvexHullShape))
* RectangleShape  - `load(const float sizeX, const float sizeY)`
* TerrainShape    - See [TerrainShape](https://github.com/Jopnal/Jopnal/wiki/TerrainShape)


## Performance
You should not face any specific performance issues and don't need to worry about it, but if you do its good to keep in mind when working with collision shapes that complex physics can affect your games performance. So to optimize your physics world you should try to simplify your physics as much as possible. What this means in practice is that try to achieve your goals with as few collision shapes as possible and as simple shapes as possible.