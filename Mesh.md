Meshes can be imported or loaded from engine.
Engine includes Box, Capsule, 2D-Circle, Cone, Cylinder, Rectangle and Sphere meshes.

For importing see https://github.com/Jopnal/Jopnal/wiki/ModelLoader.

### Construction
Included meshes are loaded via ResourceManager with parameters for load methods.
```
BoxMesh::load(const float size, const bool invert) 
/// \param size Size of the box  
/// \param invert The cube is inside-out?  

CapsuleMesh::load(const float radius, const float height, const unsigned int rings, const bool normalizedTexCoords)  
/// \param radius The radius of the Capsule  
/// \param rings How many rings will the Capsule have  
/// \param normalizedTexCoords Normalize the texture coordinates. Texture will be flipped over  

CircleMesh::load(const float radius, int pointCount)  
/// \param radius Radius of the Circle  
/// \param pointCount How many points on the perimeter of the circle  

ConeMesh::load(const float radius, const float height, const int sectors, const bool dividedTexCoords)  
/// \param radius The radius of the Cone's lowest ring  
/// \param height How tall will the Cone be  
/// \param sectors How many blocks will form the exterior surface  
/// \param dividedTexCoords If true side will use coordinates 0.25-0.1 from texture and rest is used for bottom  

bool CylinderMesh::load(const float radius, const float height, const int sectors, const bool dividedTexCoords)  
/// \param radius The radius of the Cylinder  
/// \param height How tall will the Cylinder be  
/// \param sectors How many blocks will form the exterior surface  
/// \param dividedTexCoords If true side will use coordinates 0.25-0.75 from texture and rest is used for top and bottom  

RectangleMesh::load(const float size)  
/// \param size Size of the rectangle  

SphereMesh::load(const float radius, const unsigned int rings, const bool normalizedTexCoords)  
/// \param radius The radius of the sphere  
/// \param rings How many rings will the sphere have  
/// \param normalizedTexCoords Normalize the texture coordinates. Texture will be flipped over 
```  

### Usage  
For included mesh:
```C++
createChild("Example")->createComponent<jop::GenericDrawable(getRenderer()).getModel().setMesh(jop::ResourceManager::getNamed<jop::ConeMesh>("exampleMesh", 0.5f, 0.5f, 10, true));
```  
Imported:
Imported mesh comes automatically active, but it can be cloned. So if a same model is used many times it's good idea to keep base object that will be cloned and specialized for it's purpose.


