`AnimatedSprite` is used when you need 2D animations in your project. In order to use animated sprites you need to understand and know how to use [AnimationAtlas](https://github.com/Jopnal/Jopnal/wiki/AnimationAtlas). `AnimatedSprite` derives from [GenericDrawable](https://github.com/Jopnal/Jopnal/wiki/Drawables#genericdrawable) and is used as a [Component](https://github.com/Jopnal/Jopnal/wiki/Components).


##Usage
In order to use animated sprites you need to create is as a component for some object. Since it is derived from `GenericDrawable` you need to pass a reference to the renderer as argument.
```C++
myObject->createComponent<jop::AnimatedSprite>(getRenderer());
```
There are some key methods you need to use to get your animation working.
```C++
1. setAnimationRange(const uint32 startIndex, const uint32 endIndex);
2. setFrameTime(const float seconds);
3. setAtlas(const AnimationAtlas& atlas);
4. play(const int repeat);
5. stop();
6. pause();
```
1. `setAnimationRange` is where you determine which frames inside the atlas you wish to use for this animation.
2. `setFrameTime` is used to determine how long each frame is displayed.
3. `setAtlas` is used to bind animation atlas to this sprite.
4. `play` starts the animation and repeats it as many times as given value. (default value is 1 and -1 will loop forever)
5. `stop` stops the animation. This is called by default when you create the sprite. When resuming animation by calling `play` the animation will start from the first frame in the range.
6. `pause` pauses the animation. When you resume animation by calling `play` the animation will continue from the frame you called pause on.

Minimalist use of animated sprite:
```C++
myObject->getComponent<jop::AnimatedSprite>().setAtlas(atlas).setAnimationRange(0, 5).setFrameTime(0.1f).play();
```
**Note:** The update method is called internally so you do not need to worry about updating the sprite yourself.