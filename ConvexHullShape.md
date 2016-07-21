Convex hull shape allows you to construct a shape from vertices giving you the freedom to create complex collision shapes that serve your projects needs. See [CollisionShape](https://github.com/Jopnal/Jopnal/wiki/CollisionShape) for more information.

## Usage
There are two overloads of the `load` method
```C++
1. load(const std::vector<glm::vec3>& points)
2. load(const std::vector<glm::vec3>& points, const std::vector<unsigned int>& indices)
```
1. Takes unindexed vertices (= triangles) as parameters.
2. Takes indexed vertices (= triangles) and the indices as parameters.

```C++
// Convex hull shape is used same way as other collision shapes
// You just need to setup your vertices vector properly
auto& convexHull = jop::ResourceManager::getNamed<jop::ConvexHullShape>("chull", vertices);
```