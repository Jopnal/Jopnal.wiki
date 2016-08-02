# GearJoint  

Bodies rotate around their `rotAxis` in relation to each other with a ratio of `ratio`.  
Creating a gear with individual teeth as rigidbodies would be quite tedious and the collisions tedious to compute, this makes the creation of contraptions easier.  

## GearJoint 3D

Construction:  
`const glm::vec3& rotAxisA,`  
`const glm::vec3& rotAxisB,`  
`const float ratio = 1.f`  

`rotAxisX` Axes around which the body rotates when other body is rotated around its.  
`ratio` Ratio of the rotations.  


## GearJoint 2D  

Not yet implemented.