The resource manager is a central class to handle all your resource loading.

### Resource directory
**Windows/Linux**: All paths to resources must be relative to the "Resources" folder in the working directory. What this means is that your resources must be in a folder called "Resources", which exists in the same directory as your executable.

**Android**: Resources are searched from the "assets" folder, relative to AndroidManifest.xml, as usual.

### Basic usage
A `jop::ResourceManager` instance is loaded by `jop::Engine::loadDefaultConfiguration`. It is supposed to be used as a singleton, and any attempts to create additional instances will result in an assertion failure.  

`jop::ResourceManager` has a more than one template functions to load resources. All of the functions will return a default/error resource in case the one asked fails to load.
```C++
1. T& get<T>(Args&&...);
2. T& getNamed<T>(std::string&, Args&&...);  
3. T& getEmpty<T>(Args&&...);
4. T& getExisting<T>(const std::string&);
5. T& copy<T>(const std::string&, const std::string&);
```

1. This version takes a string as its first argument, which is used to name the resource and also passed to the resource's `load` function. The rest of the Args are also passed.
2. This version, which always takes a std::string as an argument, will not pass the string into the resource's `load` function, only the Args. The string will be used to name the resource.  
3. This version will simply construct the resource, passing the arguments to the constructor, without calling the `load` function. The first argument must be a string, as it will be used to name the resource.  
4. This version can be used to get a resource that is already known to exist.  
5. Finally there's a method to copy an existing resource. The first argument is the resource's name you want to copy and the second a new name for the copied resource. To use this method, the resource must have a valid copy constructor.

All of these versions return a reference to the resource. If the resource failed to load and there's no default available, there will be an assertion failure.  
  
### Checking the existence of a resource  
You can poll the existence of a resource by using `ResourceManager::exists`. This method will take the name of the resource, plus an optional template argument with the type.

### Resource persistence
All resources have a certain persistence level. This value defines the importance of a certain resource and allows you to better control when/how resources are unloaded. The default persistence level for any resource is USHRT_MAX, which translates to the lowest possible importance.

Persistence levels from 0 to 2 are reserved for use by the engine systems. Only use this value for your own resources when you understand its implications.

### Unloading resources  
Every once in a while you might want to free up resources that aren't currently used. There are a couple of methods to do this:  
```C++
1. unload(const std::string&);
2. unload(const unsigned short persistence, const bool descending);
```
1. This method will unload the resource with the passed name. If not found or the resource has a persistence level of zero, nothing happens.
2. This will clear all the resources which pass the criteria. If descending is true, all resources with the specified or below persistence level will be removed. If descending is false, only the resources matching `persistence` will be removed. Needless to say, this system allows you to have resource grouping.  

The engine will never attempt to free resources it didn't allocate itself.

### Defining your own resources
The only requirements for being able to load your own resources using the resource manager are the following:  
- Your resource must inherit from `jop::Resource`. There are, however, no virtual methods you'll need to override.
- Your resource's constructor must take a `const std::string&` as the first argument. You can have more arguments, but then you can only use resource manager's `getEmpty`.
- If you wish to use the `ResourceManager` methods other than `getEmpty`, your resource must have a function called `load`, and its return value must be convertible to `bool`.
- If you wish to use `ResourceManager::get`, you'll need to have a `load` function which takes a `const std::string&` as its first argument.

### Default and error resources
`ResourceManager` has a feature that attempts to load a default resource in case of failure. If a resource fails to load, the resource manager first tries to call the resource's `getError` function. Next it tries to call `getDefault`. Only after both have failed, an assertion is called (and also failed).

To make `ResourceManager` consider error/default resources, you'll need to define either a static `getError` or `getDefault` function, or you can have both. The functions need to have the following signatures:
```C++
static T& getError();  
static T& getDefault();
```  

**Warning:** If you use `ResourceManager` to load the error/default resource (as you should), you'll want to use the `getEmpty` function to create the resource and then load it separately. Otherwise, if the error/default resource fails to load, it will lead to infinite recursion.

### Loading phase
`ResourceManager` has a feature called loading phases which is designed to make it easier to manage a large resource pool. Loading phases are most useful during scene switches & other situations where a lot of resources are loaded at once.

To begin a loading phase, call `ResourceManager::beginLoadPhase()`. After this call, the resource manager will begin to collect references of all resources loaded afterwards. Not much else happens before calling `endLoadPhase()`, which will compare the gathered list of resource references to the actual pool of resources. Resources which were not referenced will be unloaded and deleted. This system, should you use it optimally, will ensure that you'll never have to call `unload` manually.

### List of resources
- [SoundBuffer](Sound-Buffer)
- Mesh
  - BoxMesh
  - CapsuleMesh
  - CircleMesh
  - ConeMesh
  - CylinderMesh
  - RectangleMesh
  - SphereMesh
- Texture
  - Cubemap
  - CubemapDepth
  - Texture2D
  - Texture2DDepth
  - [TextureAtlas](TextureAtlas)
  - [AnimationAtlas](AnimationAtlas)
- [Font](Font)
- [Material](Material)
- Shader
- ShaderProgram
- [CollisionShape](CollisionShape)
  - BoxShape
  - CapsuleShape
  - [CompundShape](CompoundShape)
  - ConeShape
  - [ConvexHullShape](ConvexHullShape)
  - CylinderShape
  - FrustumShape
  - InfinitePlaneShape
  - RectangleShape
  - SphereShape
  - [TerrainShape](TerrainShape)
- [CollisionShape2D](CollisionShape)
  - BoxShape2D
  - CapsuleShape2D
  - CircleShape2D
  - CompundShape2D
  - ConeShape2D
  - ConvexHullShape2D
  - RectangleShape2D
  - TerrainShape2D