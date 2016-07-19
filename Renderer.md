The `Renderer` class is directly integrated into `Scene`. Renderers are used as the core rendering systems that will take care of the lighting, culling and rendering your drawables.


### Usage
Each time you create a new `Camera`, `LightSource`, `EnvironmentRecorder`, `World(2D)` or `Drawable`, you'll need to pass a `Renderer` instance into its constructor. This is because these objects will bind themselves into the renderer, so it can use them in rendering. Other than this, you might not have to worry about this system much more. Scene will take care of calling its draw() function.

`Renderer` supports setting a rendering mask. Each mask bit represents a rendering group which should be enabled. For more info on this, see the [next tutorial](https://github.com/DrJonki/Jopnal/wiki/Groups-and-Masks).

### Overriding the default renderer
`Renderer` is a polymorphic class, and has a single virtual function: `draw()`. You can override this function to provide your own rendering loop, should you need one.

You can register a custom renderer for your scene using `Scene::setRenderer`.