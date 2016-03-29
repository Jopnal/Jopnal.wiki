Jopnal's material system supports static and dynamic environment reflections.

### Static environment maps
To use a static environment map, you must first load a cube map, after which you need to set it as a material's environment map. Refer to the `CubeMap` reference on how to load one.

### EnvironmentRecorder
To enable dynamic environment maps, they must be rendered before they can be used. `EnvironmentRecorder` is used to render a dynamic environment map, which can then be used with a material.

`EnvironmentRecorder` is a component, which is bound to an object. All you need to do to is to create one and it will begin rendering its surrounding environment. By itself, though, it's nothing more than a glorified `sleep()` command, and you'll need to bind the texture it provides into a material to display it.

You should use dynamic environment maps sparingly, if at all. Each new recorder means that the whole scene is rendered one additional time, which will result in possibly unacceptable fps drops on weaker hardware. What you might want to do, is to set a recorder inactive after the first frame, while continuing to use its texture.