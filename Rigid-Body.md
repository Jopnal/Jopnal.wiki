`RigidBody` is a basic physics component which you will need whenever you need physics inside your project. Basically a rigid body is just a shape defined by the user that is implicitly defined to be non-deformable. (See [Components](https://github.com/Jopnal/Jopnal/wiki/Components) for reference)

## Pre-requisites
When creating a `RigidBody` component it needs a reference to [World](https://github.com/Jopnal/Jopnal/wiki/Physics-World) and `ConstructInfo` as parameters.

### Construct Info
Construct info contains some vital data needed for rigid bodies such as:
* Collision shape ([CollisionShape](https://github.com/Jopnal/Jopnal/wiki/CollisionShape))
* Body type (See types below)
* Mass
* Collision Filter group
* Collision filter mask
* Friction
* Rolling Friction
* Restitution

```C++
// Creating an example construct info
auto& myShape = jop::ResourceManager::getNamed<jop::BoxShape>("box", 5.f);
float mass = 1.f;

jop::RigidBody::ConstructInfo myInfo(myShape, jop::RigidBody::Type::Dynamic, mass);
````
### RigidBody types (RigidBody::Type)
* Static    - A non-moving body
* Dynamic   - A moving body
* Kinematic - A user-animated body

Sensor types (= no collision response)
* StaticSensor    - A non-moving
* KinematicSensor - User-animated

### 2D vs 3D
There are different implementations for 2D and 3D. What this means for you is that when dealing with 2D you just need to use the 2D suffix properly and to remember use the correct dimensions. All the method calls are similar for both 2D and 3D.

## Usage
Using rigid bodies is quite simple after you've got the pre-requisites down. It is just like using any other `Component`.
```C++
myObject->createComponent<jop::RigidBody>(getWorld<3>(), myInfo);
```
### Interacting with RigidBody
After you have managed to create your rigid body you probably want to do something with it. There are multiple methods for manipulating the rigidbody in the physics world.
1. setGravity(const float scale) // not similar in 2D/3D ?
2. setLinearVelocity(const glm::vec3& linearVelocity)
3. setAngularVelocity(const glm::vec3& angularVelocity)
4. applyForce(
5. etc etc

## Listeners
A rigid body can have a listener registered for it. Contact listeners are designed to be a multipurpose attachment for colliders. For example listeners could be used as triggers. See [Contact Listeners](https://github.com/Jopnal/Jopnal/wiki/Contact-Listeners) for more detailed information.
