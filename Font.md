Font is used for loading font files and packing characters as glyphs into textures where they can be used for drawing text.

## Loading a font
When loading a font all you will need is the path to the font file (Resources folder in your project) and the desired size for the font in pixels. For example like this:
```C++
jop::ResourceManager::getResource<jop::Font>("Fonts/arial.ttf", 32);
```
### To note when loading a font
* Supported font type is .ttf (TrueType font)
* If a wrong path or invalid font is loaded default font will be used instead
* Different fonts may vary in quality

## Font packing


