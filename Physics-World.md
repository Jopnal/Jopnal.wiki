`World` is a class that is responsible for handling all the physics inside a [Scene](https://github.com/Jopnal/Jopnal/wiki/Scenes). The main idea of worlds is to simulate the physics worlds in time steps so that each object with physics components can update its behaviour reliably and simultaneously with other physical objects in the world. There are two types of worlds for two dimensional (2D) physics and three dimensional (3D) physics.

## Usage
When using world you do not need to create it separately since it is integrated in [Scene](https://github.com/Jopnal/Jopnal/wiki/Scenes). By calling `getWorld` from scene for the first time you will also create the world and return an instance to the world.

The methods regarding `World` in `Scene` are:

**NOTE:** All the methods take world dimension as a template argument! (2D / 3D : e.g. `getWorld<3>()` )

1. `getWorld`     - Get instance of the world
2. `worldEnabled` - Is world enabled? True if it has been enabled, false if not
3. `disableWorld` - Disable a world

Each time when creating a physics component (see [RigidBody](https://github.com/Jopnal/Jopnal/wiki/Rigid-Body)) you need to pass `World` instance into its constructor to allow it to bind itself into the world. This is because when the world is going through its `update` method also the physics components get properly updated.

### Additional methods
There are few additional methods in `World` that might come handy in your project. For 2D the method calls are similar, the one difference being the dimension of the vectors in parameters.

```C++
   // Parameters:
   // start = The start position of the ray
   // ray   = Ray to be shot
   // group = Collision group
   // mask  = The collision mask
1. checkRayClosest(const glm::vec3& start, const glm::vec3& ray, const short group, const short mask)
2. checkRayAllHits(const glm::vec3& start, const glm::vec3& ray, const short group, const short mask)
    // aabStart & aabEnd - Starting and ending point of the bounding box
3. checkOverlapAll(const glm::vec3& aabbStart, const glm::vec3& aabbEnd, const short group, const short mask)
```

1. This method shoots a ray and returns the closest hit as `RayInfo`
2. This method shoots a ray and returns all the hits in a `vector<RayInfo>`
3. This method checks and returns all the colliders that overlap with the bounding box in a `vector<Collider*>`

Other than this you do not need to worry about physics worlds any longer since scene will handle calling the `update` method.

## Debugging
By enabling debugging the world will draw all the collision shapes inside the scene and visualize collisions for you. This can be very useful especially when dealing with complex collision shapes. The `draw` method is being handled by scene so you do not need to worry about it.

World has a method for enabling debugging called `setDebugMode` which takes a single bool as parameter. You can also check debugMode by calling `debugMode` which returns true if debugging is enabled, false if not.
```C++
// Enable debugging in a scene
getWorld<3>().setDebugMode(true);
```
