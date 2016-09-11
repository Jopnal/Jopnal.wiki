Material are used to define how a single object looks and behaves under illuminated conditions. Jopnal's material system uses a standard convention in computer graphics, which is fairly simple to understand but can be utilized to achieve impressive visuals.

### Lighting model
`Material` has several different lighting models, each of which produces differing visuals when enabled.

You may set the lighting model by calling `setLightingModel`. The models are mutually exclusive, and only one may be enabled at a time. For a list of models, see the [material reference page](http://jopnal.net/doxygen/classjop_1_1_material.html).

### Reflection
The reflection values are used to define how the material reflects light. The following reflection attributes are available:
- Ambient
- Diffuse
- Specular
- Emission
- Shininess

The first three are used in lighting calculations together with the light's intensity values. Emissive color doesn't interact with light, but is instead added to the final color. The shininess attribute defines how the material scatters light, and in turn, affects the strength of the specular highlight. You can set these attributes by calling `setReflection` and `setShininess`.

### Maps
Maps, or textures, are the next step in providing further detail. Jopnal's `Material` supports the following maps:
- **Diffuse**: Defines the "base" color values for the surface
- **Emission**: Added to the final lighting value
- **Specular**: If this is present, it defines the areas on which the specular highlight will appear
- **Gloss**: An 8-bit map used to multiply the shininess value
- **Environment**: A cube map used to reflect a surrounding environment
- **Reflection**: Used to define the areas on which the environment will be reflected
- **Opacity**: An 8-bit map used to define the opacity values in fully or partially transparent object

You can set a map to be used by calling `setMap`.

### Reflectivity
Reflectivity is simply used to define the strength of the environment reflection. Zero means there's no reflection, while the value of 1 makes the surface mirror-like. The reflectivity value has no effect if an environment map has not been set.

You can set the reflectivity value by calling `setReflectivity`.