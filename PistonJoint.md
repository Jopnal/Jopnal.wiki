# PistonJoint
Locks all but a single translation axis. Can be powered by a motor. Various limits and restrictions can be set. 3D-version can be rotated around the free translation axis.

## PistonJoint 3D

Construction: `const glm::vec3& jPos = glm::vec3(0.f, 0.f, FLT_MAX), const glm::quat& jRot = glm::quat(1.f, 0.f, 0.f, 0.f)`

`jPos` Position of the joint in world coordinates. Center in between the bodies by default.  
`jRot` Rotation of the joint = axis to traverse. Aligned with global X-axis by default.

## PistonJoint 2D

Construction: `const glm::vec2& axis`

`axis` Axis to traverse.