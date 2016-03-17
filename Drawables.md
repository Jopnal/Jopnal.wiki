`Drawable` is a component which defines an additional virtual function: `draw()`. Drawables are used as proxies by `Renderer` when rendering.

### Usage
Drawable acts as a container for a [`Model`](https://github.com/DrJonki/Jopnal/wiki/Model) and a [`Shader`](https://github.com/DrJonki/Jopnal/wiki/Shader). Additionally it defines the logic of how a single object is drawn.

- You can set a drawable's mesh & material by calling `setModel`. Refer to the Model tutorial on how to construct and use one.
- By default a drawable will fetch the a shader from `ShaderManager` when you set its model, matched to the material. You may set a different shader by calling `setShader`.
- Drawable has boolean flags that control if the object should receive lights or shadows and if it should cast shadows. The mothods for setting these are `setReceiveLights()`, `setReceiveShadows()` and `setCastShadows()`.

### GenericDrawable
`GenericDrawable` is a basic but versatile drawable implementation, which is designed to work together with shaders produced by `ShaderManager`. GenericDrawable can be used to render pretty much any sort of mesh with pretty much any sort of material.