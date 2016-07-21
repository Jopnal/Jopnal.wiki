Terrain shape is used when you want to create a collision shape that mimics the shape of a terrain. It is a good idea to have the collision shape created with terrain shape to be a simplified version of your actual terrain to help with your games performance.

Adjusting your terrain shape may prove difficult at times so it is a good idea to use worlds debug mode while working on it. (See [World](https://github.com/Jopnal/Jopnal/wiki/Physics-World))

## Usage
There are two overloads of the `load` method
```C++
1. load(const std::vector<glm::vec3>& points)
2. load(const std::vector<glm::vec3>& points, const std::vector<unsigned int>& indices)
```
1. Takes unindexed vertices (= triangles) as parameters.
2. Takes indexed vertices (= triangles) and the indices as parameters.

TODO: CheckRay