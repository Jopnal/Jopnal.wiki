TextureAtlas is a collection of textures and its used when you want to load multiple textures with one call either from file or from memory. TextureAtlas is used as a `Resource`. (See [Resource Manager](https://github.com/Jopnal/Jopnal/wiki/Resource-Manager))

## Basic Usage
To use an atlas you simply need to get it using the resource manager and call the load method with correct parameters containing the size of the atlas and textures.
```C++
// Get an atlas and give the created resource a name
auto& myAtlas = jop::ResourceManager::get<jop::TextureAtlas>("MyAtlas");
// Load textures inside your atlas
const glm::vec2 atlasSize(512,512);
myAtlas.load(atlasSize, myTexture1, myTexture2);
```
**Note:** This load method can take a variable amount of arguments inside of it and they do not need to be just textures. You can also use the file path to a texture or a `jop::Image`
```C++
// Atlas with 4 textures
myAtlas.load(atlasSize, myTexture1, myTexture2, myImage1, "cat.png");
```
### Accessing textures inside atlas
After you have created your atlas and added textures inside it you will at some point need to retrieve specific textures from the atlas. The way this works is that you can get the coordinates of a single texture inside the texture atlas by specifying the index of the texture. The indexes of textures inside the atlas will be in the same order as you have loaded them starting from 0.
```C++
// Coordinates are in the form of a pair of two vectors 
// first one containing the minimum bounds of the texture
// and second one the maximum bounds of the texture
std::pair<glm::vec2, glm::vec2> coords;
// Get the coordinates for second texture inside atlas
coords = myAtlas.getCoordinates(1)
```
### Drawing with atlas
To use this specific texture in drawing the texture in atlas needs to be set for a `material` and then a `mesh` needs to know the coordinates where the specific texture is inside the atlas. There are specific overloads created for `BoxMesh` and `RectangleMesh` load methods for this use.

```C++
// For RectangleMesh
1. load(const float size, const glm::vec2& min, const glm::vec2& max);

// For BoxMesh 
2. load(const float size, const TextureAtlas& atlas, const unsigned int front, const unsigned int left, const unsigned int back, const unsigned int right, const unsigned int top, const unsigned int bottom, const bool invert);

3. load(const float size, std::pair<glm::vec2, glm::vec2> front, std::pair<glm::vec2, glm::vec2> left, std::pair<glm::vec2, glm::vec2> back, std::pair<glm::vec2, glm::vec2> right, std::pair<glm::vec2, glm::vec2> top, std::pair<glm::vec2, glm::vec2> bottom, const bool invert);
```
1. For `RectangleMesh` the parameters are simply the size of the mesh and the maximum and minimum bounds which we get from the atlas (getCoordinates()) 

2. The first overload for `BoxMesh` takes as parameters the size for the box mesh, reference to the atlas, texture indexes for each face of the box and a bool value if the textures should be on the outside or inside of the box.

3. The second overload for `BoxMesh` does not take the reference to the atlas, but takes the coordinates for each face of the box.

### Loading from JSON file
Instead of writing every textures path separately you can create a JSON file which contains all the paths to the textures you wish to add into the atlas. Or if you have a single file containing a sheet of textures you can create a file where you specify where each texture is inside your file. These may come handy when creating and loading sprite sheets for example.

There is a specific load method overload made to load JSON files:
```C++
load(const std::string& path, const LoadMode mode);
```
Which takes the path to the .json file and a load mode as parameters. The load modes you need to use and know are `LoadMode::Separate` and `LoadMode::Sheet`. Separate mode is on by default.

For each load mode there is a different JSON template you need to follow in your file in order to load the atlas properly.

* Separate -template
```C++
{
    "sizeX" : 256,
    "sizeY" : 256,

    "textures" :
    [
        "one.png",
        "two.png",
        "three.png",
        "four.png"
    ]
}
```
This template simply takes the size for the atlas to be created and an array of paths to your images which you would want to have in the atlas.

* Sheet -template
```C++
{
    "path" : "sheet.png",
    
    "textures" :
    [
    
    {
        "start" : [0,0],
        "end" : [64,64]
    },
    {
        "start" : [64,0],
        "end"   : [128, 64]
    },
    {
        "start" : [0, 64],
        "end" : [64, 128]
    },
    {
        "start" : [64, 64],
        "end" : [128, 128]
    }    
    ]
}
```
The sheet template needs the path to the sprite sheet and in the textures array you must specify where each sprite is inside the sheet. In the example you would have a sheet with 4 images with size of 64x64.