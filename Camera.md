Cameras do pretty much what you'd expect them to; they control from which position and angle your game world is rendered from. 

### Usage
`Camera` is a component, which needs to be bound into an object. It will then use the object's transformation to construct the view transform.

The transformation is controlled by the object the camera is bound to, but the component itself has a few parameters you can adjust.

- The projection mode, set with `setProjectionMode`. Can be either orthographic or perspective
- In perspective mode, the parameters you can set are the **field of view** and aspect ratio
  - The field of view is in **vertical radians**. You can calculate the desired vertical fov using [this site](http://www.rjdown.co.uk/projects/bfbc2/fovcalculator.php). **Don't forget to convert to radians as well.**
  - The aspect ratio is the ratio of the width and height. You may call `setAspectRatio` directly or use `setSize` and it'll be calculated for you
- In orthographic mode, you can set the vertical and horizontal size
- Both projection modes allow you to set the near and far clipping planes

### Default settings
By default the camera has the following settings:

- Perspective projection
  - FoV: 0.96 radians (55 degrees)
  - Aspect ratio: Fetched from the main window (e.g. 1080p = 1920 / 1080)
  - Near clipping plane: 1.0
  - Far clipping plane: 1000.0
- Ortographic projection:
  - Size: 2 x 2 (X and Y go from -1.0 to 1.0)
  - Near clipping plane: -1.0
  - Far clipping plane: 1.0

### Viewports
You may use camera's `setViewport` function to set the view port. It takes two float vectors, the starting and ending points. The start and end coordinates are in normalized, relative coordinates. For example, to select a view port that is in the lower left and fills 1/4th of the screen you would pass [0.0, 0.0] and [0.5, 0.5].

The view port origin is at the lower left of the screen, as is the OpenGL way.

### Off-Screen Rendering
`Camera` has an internal [RenderTexture](http://jopnal.net/Doxygen/classjop_1_1_render_texture.html), which always exists but by default isn't enabled. You can use Camera's `getRenderTexture()` to access it and set it up as you wish. When the render texture is valid, it will be automatically used to draw the camera's view.