Compound shapes are used when you want to combine multiple different collision shapes into one single shape. Compound shape allows you to use rough collision shapes to create very complex colliders and this can be very useful to optimize your games performance. When it comes to physics its always better to make it as simple as possible to avoid unnecessary calculation.

## Usage
```C++
// Load collision shape like any other
auto& compound = jop::ResourceManager::getNamed<jop::CompoundShape>("Compound");
// After the shape is loaded you can start attaching other shapes together as children for the compound

auto& box = jop::ResourceManager::getNamed<jop::BoxShape>("box", 2.f);


// The parameters are: The shape to be attached and the shapes local transform
compound.addChild(otherShape, otherShapesTransform);
```