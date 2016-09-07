`Sprite` is convenience component, used mainly for quick & easy 2D rendering.

### Usage
How `Sprite` differs from a regular `Drawable`, is that it contains its own `Mesh` and `Material`. For this reason, you won't need to worry about setting them up yourself.

By default the mesh is a rectangle, sized according to the default texture. The material has a single attribute enabled: `DiffuseMap`.

You may set the texture & mesh size by calling `setTexture` and `setSize`, respectively.