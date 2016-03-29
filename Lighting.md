The `LightSource` component is, as you might guess, a component which provides lighting functionality.

### Light types
Three different types of light sources are available:
- **Directional**: This sort of light source has no beginning or end, only a direction. A directional light affects all drawables within a scene and doesn't take attenuation into the lighting calculation
- **Spot**: Emits light in the shape of a cone
- **Point**: Emits light to all directions

When you construct a new light, you must pass its type into its constructor, as it cannot be changed afterwards.

### Intensity
`LightSource` defines three color values, used together with material's reflection values to calculate the final color. Thus, the color values are called "ambient", "diffuse" and "specular".

You can set the intensity by calling `setIntensity`.

### Attenuation
Attenuation values are used to dim the light when it's further away from the illuminated object. Attenuation is defined by three floating-point values:
- Constant
- Linear
- Quandratic (or exponental)

Higher values mean that the light will attenuate more quickly. You can set the attenuation values by calling `setAttenuation`. You can also pass a preset enum into this function, in which case you don't need to worry about choosing the right values. See the `LightSource` reference for all the available presets.

### Range
The range doesn't affect how the light looks, but acts as the factor used in deciding which lights touch which objects. You must set this correctly to make sure the light illuminates all the objects it's supposed to. The range is set automatically when you set the attenuation using a preset.

### Cutoff
The cutoff values are used only with spot lights, and have no effect with other types of light sources. The values define the angle that the light will illuminate the objects inside. The inner cutoff value defines the area inside which the light is at its strongest, and the outer cutoff value is used to dim the light towards the cone's edges. To achieve a spot light with a sharp edge, both cutoff values should be the same.

The angles are assumed to be in radians.

### Shadows
All light types support casting shadows. To enable shadow casting for a light source, all you need to do is call `setCastShadows(true)`. The light will then cast shadows on objects that are set to receive shadows.