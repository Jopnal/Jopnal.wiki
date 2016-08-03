# RopeJoint  
A RopeJoint works like a single piece of rope or a link of a chain. It lets the bodies to get close to each other but not further away than the maximum length. Currently the maximum length of the rope is distance between the bodies upon creation.  
Note:  
Where accurate computations are needed, a rope made from several rigidbodies should be used.  
When default initializing the joints, the connection is placed at the center of the body, thus allowing it to rotate freely.  

## RopeJoint 3D  

 Currently connects to the center of mass.  

## RopeJoint 2D  

Construction:  
`const glm::vec2& anchorA = glm::vec2(0.f, 0.f),`  
`const glm::vec2& anchorB = glm::vec2(0.f, 0.f));`  

`anchorX` Anchor point in bodyX to connect the joint to in local coordinates. Center of area by default.

Example:  
Creating a bridge  
```C++
for (unsigned int i = 0; i < bridgePlanks - 1; ++i)
{
    auto* cLink = b->getChildren()[i].getComponent<jop::RigidBody2D>();
    auto* nLink = b->getChildren()[i + 1].getComponent<jop::RigidBody2D>();
    cLink->link<jop::RopeJoint2D>(*nLink, true,
        glm::vec2(0.9f, 0.f),
        glm::vec2(-0.9f, 0.f)
        );
    cLink->getJoint<jop::RopeJoint2D>()->setDamping(cLink->getJoint<jop::RopeJoint2D>()->getDamping().first, 1.f);
}
```

