Basic transformation system is provided. You can freely translate(move), scale and rotate your objects.

Jopnal supports a hierarchical transformation model. What this means that you may add objects as children of other objects, which will then follow their parents' transformations.  

### Moving, scaling and rotating
- Move an object with move() or setPosition(). +Z is towards the screen, +X is to the right and +Y is upwards  
- Scale an object using scale() or setScale()
- Rotate an object using rotate, setRotation() or lookAt(). You can apply rotations as euler angles, axis-angle or a quaternion

### Quarying transformations
- Use getLocalPosition(), getLocalScale() and getLocalRotation() to query transformations
- Rotation will be returned as a quaternion, which you can convert to angles using glm::eulerAngle() if needed

- Global transformations can be fetched using getGlobal*(), where * is either Position, Scale or Rotation.

### Ignoring parent transformation  
You can set a child object to ignore its parent's whole transformation, by calling setIgnoreParent(). The child object's transformation will then behave as if it didn't have a parent, while preserving its place within the parent-child chain.

For more selective parent transform ignorance, you may use `setIgnoreTransform`. With this function, you may specifically set the object to ignore its parent's rotation, scale and translation.