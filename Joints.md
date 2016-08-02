Joints are a more advanced feature mainly used to build systems where rigidbodies interact with each other. For example: hydraulic press, pulley, car wheels. These are sometimes called constraints in other development tools.  

## Usage  
Creating a Joint is done by calling `link` from a rigidbody. This should generally be the heavier, larger or completely static body. This is designated as the `bodyA`.  
The `link` takes the joint-to-be-created in as a template argument.  
Next argument is the second rigidbody to attach the joint to. This is designated as `bodyB`.
Rest of the arguments are specific to each joint.

Note:  
At least one of the rigidbodies being linked must be a dynamic body.
```C++
// Calling link from the first rigidbody.
// Creating a RopeJoint.
// Passing the second rigidbody in as the first argument.
// Other arguments as listed in the joint's constructor.
auto& craneChain = findChild("crane").getComponent<jop::RigidBody>()->link<jop::RopeJoint>(*findChild("chain")->getComponent<jop::RigidBody>(), false);
```


## Joints  
There are many pre-made Joints which can be used in several ways to achieve different results. Keep in mind that a single rigidbody can have several joints connected to it. Don't be afraid to experiment with different combinations!

### 3D Joints  

* [GearJoint](https://github.com/Jopnal/Jopnal/wiki/Joints/GearJoint)


### 2D Joints  

