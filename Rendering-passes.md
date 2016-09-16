Rendering passes allow you to control how sets of drawables are rendered. They allow you to specify the method and order of rendering. Render pass objects are managed by [`Renderer`](Renderer).

### Default setup
By default, each renderer creates two `RenderPass` objects. One for type BeforePost (SortedRenderPass) and one for AfterPost (OrderedRenderPass). Both of these passes use RenderPass::DefaultWeight as their weight.

### Pass types
There are two kinds of rendering pass types: BeforePost and AfterPost. BeforePost passes are run before post-processing, whereas AfterPost passes are run after.

### Pass objects
Two types are already defined in the engine:  

1. SortedRenderPass: Used for 3D environments. Opaque drawables are sorted front-to-back, while translucent drawables are sorted the other way around. Lighting & depth testing are enabled. The default BeforePost pass is of this type.  

2. OrderedRenderPass: Mainly for 2D rendering. The drawables are drawn in the order they're added. Depth testing & lighting are disabled. The default AfterPost pass is of this type.

You may also define your own render pass types by deriving your own class from `RenderPass` and overriding its `draw()` function. For directions, see the `RenderPass` [source](https://github.com/Jopnal/Jopnal/blob/master/src/Jopnal/Graphics/RenderPass.cpp).

### Default pass type & weight
You may define the default pass type & weight, to be used with drawables when they're not specified in their constructors.
The functions for these are: `RenderPass::setDefaultType()` and `RenderPass::setDefaultWeight()`.