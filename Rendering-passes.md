Rendering passes allow you to control how sets of drawables are rendered. They allow you to specify the method and order of rendering. Render pass objects are managed by [`Renderer`](Renderer).

### Default setup
By default, each renderer creates two `RenderPass` objects. One for type BeforePost and one for AfterPost. Both of these passes use RenderPass::DefaultWeight as their weight.

### Pass types
There are two kinds of rendering pass types: BeforePost and AfterPost. BeforePost passes are run before post-processing, whereas AfterPost passes are run after.

### Pass objects


### Default pass type & weight
