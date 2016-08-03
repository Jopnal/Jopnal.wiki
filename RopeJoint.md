# RopeJoint  
A RopeJoint works like a single piece of rope or a link of a chain. It lets the bodies to get close to each other but not further away than the maximum length. Currently the maximum length of the rope is distance between the bodies upon creation.  
Note:  
Where accurate computations are needed, a rope made from several rigidbodies should be used.  

## RopeJoint 3D  

 Currently connects to the center of mass.  

## RopeJoint 2D  

Construction:  
`const glm::vec2& anchorA = glm::vec2(0.f, 0.f),`  
`const glm::vec2& anchorB = glm::vec2(0.f, 0.f));`  

`anchorX` Anchor point in bodyX to connect the joint to in local coordinates. Center of area by default.


