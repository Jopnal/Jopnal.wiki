# WheelJoint  
Can be used to create wheels and other rotating applications. The body calling the `link` should be the chassis of the vehicle. First argument should be the body used as a wheel.  

## WheelJoint 3D  

Construction:  
`const float maxSteering = 0.7f,`  
`const glm::quat& jRot = glm::quat(0.f, 0.f, 0.f, 0.f),`  
`const glm::vec3& jPos = glm::vec3(0.f, 0.f, FLT_MAX)` 

`maxSteering` Maximum steering in radians. Applies to both +/- directions.  
`jRot` Rotation of the joint. By default is calculated via chassis and wheel global positions to be axis-aligned either by X- or Z-axis.  
`jPos` Position of the joint in world coordinates. By default goes to the middle of the wheel.  


## WheelJoint 2D  

Construction:  
`const glm::vec2& axis,`  
`const glm::vec2& localAnchorA,`  
`const glm::vec2& localAnchorB = glm::vec2(0.f, 0.f)`  

`axis` Single axis where movement is allowed.  
`localAnchorA` Where the wheel attached to. In world coordinates in relation to the center of the chassis.  
`localAnchorB` Where on the wheel the attachment point is. Center by default.