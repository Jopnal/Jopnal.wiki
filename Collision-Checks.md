Collision checks are processed by `Collider` class.

## Collision check types
### Check overlap
Check overlap checks whether the axis-aligned bounding boxes of two colliders are overlapping. The major advantage in this is that its very fast to check whether colliders are overlapping. But this wont actually provide accurate results on whether colliders are actually touching or just close to each other.
### Check contact
Check contact provides the accurate result whether colliders are touching or not. Doing this is more expensive and slower than checking overlap but it provides exact results.
### Check ray
Check ray is used for ray casting. It provides a result if a ray is piercing a collider.