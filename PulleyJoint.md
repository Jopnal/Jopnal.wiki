# PulleyJoint  

Creates a pulley between the given rigidbodies. Simplified: as one body falls down, the other rises up. Distance between the bodies does not matter.

## PulleyJoint 3D  
No implementation.  

## PulleyJoint 2D  

Construction:  
`const float ratio,`  
`const glm::vec2& groundAnchorA,`  
`const glm::vec2& groundAnchorB,`  
`const glm::vec2& localAnchorA = glm::vec2(0.f, 0.f),`  
`const glm::vec2& localAnchorB = glm::vec2(0.f, 0.f)`  

`ratio` Ratio in which the length between the bodies increases/decreases in relation to each other.  
`groundAnchorX` Global coordinates where each body's connection is locked to.  
`localAnchorX` Local coordinates where the connection in the body starts from. Center by default.  
