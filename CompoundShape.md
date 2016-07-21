Compound shapes are used when you want to combine multiple different collision shapes into one single shape. Compound shape allows you to use rough collision shapes to create very complex colliders and this can be very useful to optimize your games performance. When it comes to physics its always better to make it as simple as possible to avoid unnecessary calculation. See [CollisionShape](https://github.com/Jopnal/Jopnal/wiki/CollisionShape) for more.

## Usage
By getting a compound shape from resource manager it will hold no data before the first collision shape gets added. After you have your initial shape attached the following ones will be added relative to the first shape. 
```C++
// Load collision shape like any other
auto& compound = jop::ResourceManager::getNamed<jop::CompoundShape>("Compound");

// After the compound is loaded you can start attaching other shapes together as children for it

// Create a shape
auto& box = jop::ResourceManager::getNamed<jop::BoxShape>("box", 2.f);

// Create Transform variable to determine where the shape goes
glm::vec3 position(0.f, 0.f, 0.f);
glm::vec3 scale(1.f, 1.f, 1.f);
glm::vec3 rotation(0.f, 0.f, 0.f);
jop::Transform::Variables tVar(position, scale, rotation);

// When adding first child you will also determine the center point for your compound
// and the following shapes will be added relative to that position 
compound.addChild(box, tVar);
// Now we have a compound shape which contains a box shape

// Adding a second child

// Create a shape
auto& sphere = jop::ResourceManager::getNamed<jop::SphereShape>("sphere", 1.f);

// Transform variables now need to be relative to the first shape
glm::vec3 position2 (-4.f, 0.f, 0.f);
glm::vec3 scale2 (1.f);
glm::vec3 rotation2(0.f);
jop::Transform::Variables tVar2(position2, scale2, rotation2);

// Add shape to compound
compound.addChild(sphere, tVar2);
// Now we have a compound with a BoxShape in the middle and a SphereShape to the left of it.
```