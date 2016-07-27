AnimationAtlas is used when you want to load a single texture which contains a sheet used for animations. AnimationAtlas is derived from [TextureAtlas](https://github.com/Jopnal/Jopnal/wiki/TextureAtlas).

##Usage
To use animation atlas you need to know how many frames there are inside your sheet you are loading, so that we can calculate the locations for each frame inside the texture properly.
```C++
// Get your animation atlas resource
auto& animAtlas = jop::ResourceManager::getEmpty<jop::AnimationAtlas>("animAtlas");

// How many frames does your sheet have in each dimension? (x,y)
const glm::uvec2 frames(5, 5);

// Load atlas with path to your sheet and frames
animAtlas.load("sheet.png", frames);
```
In the case you might have different sized frames for different animations inside your atlas, you need to calculate the frames correctly for each of those animations. You need to have an atlas for each different frame size you might have.
```C++
// Get resources for each atlas you are going to need
auto& atlas1 = jop::ResourceManager::getEmpty<jop::AnimationAtlas>("atlas1");
auto& atlas2 = jop::ResourceManager::getEmpty<jop::AnimationAtlas>("atlas1");

// How many frames does each part of the sheet have?
const glm::uvec2 frames(5, 5);
const glm::uvec2 frames2(4, 5); // Second part of the sheet only has 4 frames on X axis

// First part of the sheet contains 5x5 frames of the size 20x20
glm::vec2 min1(0,0);
glm::vec2 max1(100, 100);
// Second part of the sheet contains 4x5 frames of the size 25x20
glm::vec2 min2(100, 100);
glm::vec2 max2(200, 200);

// Load only the area bounded by min1, max1 from the sheet
atlas1.load("sheet.png", frames1, min1, max2);
// Load only the area bounded by min2, max2 from the same sheet
atlas2.load("sheet.png", frames2, min2, max2);
```


### Sprite sheet requirements
For each animation inside the sheet the dimensions of the frames must stay constant. What this means is that you can have a sprite sheet which has multiple different animations with variable frame sizes for each animation, but when creating `AnimatedSprite` you need to have constant frame size for each different animation you wish to use.