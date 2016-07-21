Terrain shape is used when you want to create a collision shape that mimics the shape of a terrain. It is a good idea to have the collision shape created with terrain shape to be a simplified version of your actual terrain to help with your games performance. See [CollisionShape](https://github.com/Jopnal/Jopnal/wiki/CollisionShape) for more detailed information.

Adjusting your terrain shape may prove difficult at times so it is a good idea to use worlds debug mode while working on it. (See [World](https://github.com/Jopnal/Jopnal/wiki/Physics-World))

## Usage
There are two overloads of the `load` method
```C++
1. load(const std::vector<glm::vec3>& points)
2. load(const std::vector<glm::vec3>& points, const std::vector<unsigned int>& indices)
```
1. Takes unindexed vertices (= triangles) as parameters.
2. Takes indexed vertices (= triangles) and the indices as parameters.

```C++
// Terrain shape is used same way as other collision shapes
// You just need to setup your vertices vector properly
auto& tshape = jop::ResourceManager::getNamed<jop::TerrainShape>("tshape", vertices);
```

There is also a unique `checkRay` method defined for terrain shape which can be used to shoot a ray into the terrain shape and return a single triangle if hit.

`checkRay(const glm::vec3& start, const glm::vec3 ray)`

This method returns a terrain shape ray info that contains:
* Triangle index (unsigned int)
* Triangle points (glm::vec3 triangle[3])
* Result if hit (bool)
