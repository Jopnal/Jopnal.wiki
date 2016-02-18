Layers are tightly related to how Jopnal handles rendering. You'll use layers when you mean to use multiple different cameras and/or off-screen rendering.  
See the [reference page](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_layer.html) for more details on the methods mentioned on this page.

### Creating a new layer
1. Create a new layer using the `jop::Scene`'s `createLayer`. This function will construct the layer and set it active.
2. Set the camera using `setCamera`. If you don't, the default camera will be used.
3. Keep a reference to this layer around, as you will need to pass it to any `jop::Drawable` components you mean to use with this layer. If you don't pass the reference, the drawable won't be bound to any layer and thus, won't be drawn automatically.

```C++
Layer& ref = sceneObject.createLayer<Layer>("New Layer");
ref.setCamera(sceneObject.getObject("CameraObj").lock()->getComponent<jop::Camera>());
sceneObject.getObject("ObjectThatAlreadyExists").lock()->createComponent<DrawableType>(ref, "New Drawable");
```

- `Layer` is a non-final subsystem, so you can derive from it and define custom functionality.

### Binding additional layers
Layers are able to store references to other layers with the purpose of drawing the drawables bound to those other layers.

- You can bind another layer by calling `bindOtherLayer`. The other layer will remain bound until it's deleted or unbindOtherLayer is called.

### Off-screen rendering
To render off-screen, you would create and bind a `jop::RenderTexture` into a layer. You can do this by calling `setRenderTexture` from the layer you wish to bind the render texture into. To remove the binding, you would pass `nullptr` into the same function.