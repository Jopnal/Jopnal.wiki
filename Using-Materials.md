Material are used to define how a single object looks and behaves under illuminated conditions. Jopnal's material system uses a standard convention in computer graphics, which is fairly simple to understand but can be utilized to achieve impressive visuals.

### Material attributes
`Material` contains a bit field which is used to describe its attributes. Material attributes are used to determine what sort of shader the material is going to need. To have a material that will, for example, have Phong-model lighting and a diffuse map, you would construct one like this:
```C++
using MA = jop::Material::Attribute; //< Not necessary, but reduces the amount needed to type

auto mat = jop::Material("myMat", MA::Phong | MA::DiffuseMap);
```

These attributes, once defined, would then be interpreted by `ShaderManager` and it would assemble a new shader, capable of rendering the material.

Notice that the material constructor takes a string as its first argument. This is because `Material` is a resource. Thus, the recommended way to load one is to use the resource manager.

### Reflection

### Maps

### Reflectivity