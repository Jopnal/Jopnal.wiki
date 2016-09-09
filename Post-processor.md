Jopnal features a post-processing system with several features. These features are controlled by `SettingManager`, see [the list of settings](List-of-settings).

## Features
### Tone mapping
Tone mapping is usually used in conjunction with HDR rendering (which is supported). The tone mapping algorithm will balance out intense lighting values in heavily lit scenes, preventing the loss of visible features of the geometry.

The exposure used with tone mapping can be configured with the setting `engine@Graphics|Postprocessor|Tonemapping|fExposure` (default: 1.0). Higher values will make the final image brighter.

### Gamma correction
[Gamma correction](http://www.cambridgeincolour.com/tutorials/gamma-correction.htm) is usually used only with lit scenes. Gamma correction will balance out the incorrect gamma values within the final scene, resulting in better image quality.

The gamma ramp value can be configured with the setting `engine@Graphics|Postprocessor|GammaCorrection|fGamma` (default: 2.2).

**Using gamma correction requires the use of sRGB diffuse & emission textures. See** `engine@Graphics|Texture|bAllowSRGB`.

### Dithering
Dithering is used to prevent [color banding](https://en.wikipedia.org/wiki/Colour_banding). Using this effect, however, may lead to a slightly grainy looking image in certain scenes, so you should only enable it when color banding is an issue.

### Bloom
[Bloom](https://en.wikipedia.org/wiki/Bloom_(shader_effect)) is a powerful effect which emphasizes really bright areas & objects. When bloom is applied, areas with bright colors will cast a visible "shadow" around them, as if the color was bleeding into their surroundings.

Several configuration values exist for bloom (prefix `engine@Graphics|Postprocessor|Bloom|`):
- `fThreshold`: What is the color intensity threshold for maximum bloom value. Default: 2.0 when using HDR rendering, 1.0 otherwise.
- `uKernelSize`: Size of bloom blur kernel. Higher values create a wider bloom effect, but are also more costly. Default: 5.
- `fSubThresholdExponent`: Color values below `fThreshold` will be pow'd by this value. Higher value means that the sub-threshold values will weaken more quickly, the less intensity they have. Default: 4.
- `bHDR`: Use HDR color buffers for the bloom textures? Enabling this will make the bloom effect more pronounced, at the cost of memory and performance. Default: true when using HDR rendering, false otherwise.