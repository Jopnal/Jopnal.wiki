`Font` is used for loading font files and packing characters as glyphs into textures where they can be used for drawing text. Font is used as a `Resource` see [Resource Manager](https://github.com/Jopnal/Jopnal/wiki/Resource-Manager) for reference. 

# Loading a font
When loading a font all you will need is the path to the font file (Resources folder inside your project directory) and the desired size for the font in pixels. For example like this:
```C++
auto& myfont = jop::ResourceManager::getResource<jop::Font>("Fonts/myfont.ttf", 32);
```
### To note when loading a font
* Supported font format is .ttf (TrueType font)
* If a wrong path or invalid font is loaded default font will be used instead
* Different fonts may vary in quality when rendered

## Font packing
The main idea behind packing is to avoid the need for having every character in the font reserved in memory. Simply we use what we need principle.

After font is loaded and you want to use it for drawing text it will be packed in to a texture as a glyph. Instead of packing every character inside the font only the characters used in the text you are drawing will be packed in to the texture. Each different font you have loaded and are using will be packed on its own texture. If the glyphs inside the texture exceed its size the texture will be resized so that the packing can continue. 

