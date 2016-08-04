# RotationJoint  

Attaches bodies together and allows rotation.  

## RotationJoint 3D  

Construction:  
`const glm::vec3& jPos = glm::vec3(0.f, 0.f, FLT_MAX)` Position of the joint in world coordinates. Middle in between the bodies by default.


## RotationJoint 2D  

Construction:  
`const glm::vec2& localAnchorA = glm::vec2(0.f,0.f)` Position of the joint in local coordinates of bodyA. Center of bodyA by default.  

Anchor point in bodyB can not be changed and is always at the center of the body.  

