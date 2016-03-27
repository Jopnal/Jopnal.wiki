Model is, quite simply, just a wrapper for a mesh and a material. They're also used when you want to load a mesh from a file, along with its material data.

### Usage
**Loading an .obj file**  
`Model` is not an actual resource, but it still has its own `load` methods. One of the overloads takes a file path, plus an optional options structure. This method, upon success, fills up the vertex & material data so it can be used with a `Drawable`.

**Mesh::LoadOptions**  
When loading a model, you can pass an optional LoadOptions structure to modify the process. You may choose the following options:
- centerOrigin (boolean): The vertices will be shifted so that their origin is at the center
- flipV (boolean): Flip the V texture coordinate
- generateNormals(boolean): Attempt to generate the surface normals, in case they don't already exist
- transform (Transform): Set this to other than identity to pre-transform the vertices. If centerOrigin s true, the vertices will be centered first and then transformed.

All the boolean flags are `false` by default. `transform` is `Transform::Identity` by default.