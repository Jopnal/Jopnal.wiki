Joints are a more advanced feature mainly used to build systems where rigidbodies interact with each other. For example: hydraulic press, pulley, car wheels. These are sometimes called constraints in other development tools.  

## Usage  

### Creation  
Creating a Joint is done by calling `link` from a rigidbody. 
* This calling body should generally be the heavier, larger or completely static body. This is designated as the `bodyA`.  
* Creating a joint places information of itself to both bodies, so that it can be destroyed by calling it from either body.  

Template argument:  
* Joint-to-be-created, e.g. `jop::RopeJoint2D`  
* ID for special tracking, unsigned integer. Zero by default.

Regular arguments:  
* The second rigidbody to attach the joint to. This is designated as `bodyB`.
* Boolean whether the linked bodies should collide with each other.  
* Rest of the arguments are specific to each joint.

Each joint has specific functions to retrieve and apply new values to the most crucial areas of the joint. Set-functions return reference to themselves, so they can be chained together.  

Note:  
At least one of the rigidbodies being linked must be a dynamic body.  
Some joints take in quaternions. `glm::eulerAngles`-functions can be used to convert these to-and-from radians.  

### Destruction  
Breaking a joint is done by calling `breakJoint` from a rigidbody which has a joint connected to it.
* Breaking a joint does not destroy any bodies connected to it.  
* Breaking a joint removes it automatically from both bodies it is connected to.

Template argument:  
* Joint-to-be-destroyed, e.g. `jop::WeldJoint`  
* ID for special tracking, unsigned integer. Zero by default.  

## Joints  
There are many pre-made Joints which can be used in several ways to achieve different results. Keep in mind that a single rigidbody can have several joints connected to it. Don't be afraid to experiment with different combinations!

* [GearJoint](https://github.com/Jopnal/Jopnal/wiki/GearJoint)
* [PistonJoint](https://github.com/Jopnal/Jopnal/wiki/PistonJoint)
* [PulleyJoint](https://github.com/Jopnal/Jopnal/wiki/PulleyJoint)
* [RopeJoint](https://github.com/Jopnal/Jopnal/wiki/RopeJoint)
* [RotationJoint](https://github.com/Jopnal/Jopnal/wiki/RotationJoint)
* [WeldJoint](https://github.com/Jopnal/Jopnal/wiki/WeldJoint)
* [WheelJoint](https://github.com/Jopnal/Jopnal/wiki/WheelJoint)

## Examples  

```C++
// Calling link from the first rigidbody.
// Creating a RopeJoint.
// Passing the second rigidbody in as the first argument.
// Should the linked bodies collide with each other.
// Other arguments as listed in the joint's constructor.
auto& craneChain = findChild("crane").getComponent<jop::RigidBody>()->link<jop::RopeJoint>(*findChild("chain")->getComponent<jop::RigidBody>(), false);
```  

```C++  
// Calling joint functions
findChild("cylinder1")->createComponent<jop::RigidBody2D>(getWorld<2>(), info2)
    .link<jop::RotationJoint2D>(starReady, true)
    .enableMotor(true)
    .setMotorForces(2.f, 500.f);

```