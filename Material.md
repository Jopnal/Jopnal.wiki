Material are used to define how a single object looks and behaves under illuminated conditions. Jopnal's material system uses a standard convention in computer graphics, which is fairly simple to understand but can be utilized to achieve impressive visuals.

### Material attributes
`Material` contains a bit field which is used to describe its attributes. Material attributes are used to determine what sort of shader the material is going to need. To have a material that will, for example, have Phong-model lighting and a diffuse map, you would construct one like this:
```C++
// Not necessary, but reduces the amount needed to type
using MA = jop::Material::Attribute;

auto mat = jop::Material("myMat", false);
mat.setAttributes(MA::Phong | MA::DiffuseMap);
```

These attributes, once defined, would then be interpreted by `ShaderManager` and it would assemble a new shader, capable of rendering the material.

Notice that the second argument passed to the material's constructor is a boolean. When it is true, the material will try to determine automatically what attributes it needs. Rules for the automatic attributes are explained in the [reference](http://jopnal.net/Doxygen/classjop_1_1_material.html#a836b3b35c6e2c791c70770e5f3596d4e). Using the automatic attributes is convenient but may be error prone. When possible, you should prefer setting the attributes manually.

Notice that the material constructor takes a string as its first argument. This is because `Material` is a resource. Thus, the recommended way to load one is to use the resource manager.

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
- **Specular**: If this is present, it defines the areas on which the specular highlight will appear
- **Environment**: A cube map used to reflect a surrounding environment
- **Reflection**: Used to define the areas on which the environment will be reflected
- **Opacity**: An 8-bit map used to define the opacity values in fully or partially transparent object

You can set a map to be used by calling `setMap`.

### Reflectivity
Reflectivity is simply used to define the strength of the environment reflection. Zero means there's no reflection, while the value of 1 makes the surface mirror-like. The reflectivity valu ehas no effect if an environment map has not been set.

You can set the reflectivity value by calling `setReflectivity`.