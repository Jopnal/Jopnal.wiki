# RopeJoint  

## RopeJoint 3D  

Currently only stiff ropes can be created in 3D. Where accurate computations are needed, a rope make from several rigidbodies should be used.  

Example:  
```C++  
for (int i = 0; i < craneSize; ++i)
{
    if (i < craneSize - 1)
    {
         auto* cLink = crane->getChildren().at(i).getComponent<jop::RigidBody>();
         auto* nLink = crane->getChildren().at(i + 1).getComponent<jop::RigidBody>();
         cLink->link<jop::RopeJoint>(*nLink, false);
    }
}
```

## RopeJoint 2D  

Construction:  
`const float length,`  Length of the rope.  
`const bool stiff` Should the rope be stiff like a pole or soft like a real rope.


