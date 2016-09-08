`Sprite` is convenience component, used mainly for quick & easy 2D rendering.

### Usage
How `Sprite` differs from a regular `Drawable`, is that it doesn't need to be manually set up with a mesh & material.

By default the mesh is a rectangle, sized according to the default texture. Only the drawable color and the set texture are used in rendering.

You may set the texture & mesh size by calling `setTexture` and `setSize`, respectively.