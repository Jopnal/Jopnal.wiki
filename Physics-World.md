`World` is a class that is responsible for handling all the physics inside a scene. The main idea of worlds is to simulate the physics worlds in time steps so that each object with physics components can update its behaviour reliably and simultaneously with other physical objects in the world.


## Usage
When using world you do not need to create it separately since it is integrated in `Scene`. By calling `getWorld` from scene for the first time you will also create the world and return an instance to the world.

The methods for `World` in `Scene` are:
**NOTE:** All the methods take world dimension as a template argument! (2D / 3D : e.g. getWorld<3>())
1. `getWorld` - Get instance of the world
2. `worldEnabled` - Is world enabled? True if it has been enabled, false if not
3. `disableWorld` - Disable a world

Each time when creating physics component (see RigidBody) you need to pass `World` instance into its constructor to allow it to bind itself into the world. This is because when the world is going through its `update` method also the physics components get properly updated.

