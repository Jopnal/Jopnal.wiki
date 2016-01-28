Scene is one of the fundamental building blocks for creating a game using Jopnal. In this tutorial, you'll learn how to define your own scene and put it to work.  
See the [reference page](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_scene.html) for more details on the methods mentioned on this page.

### Creating a scene
1. Define a new class to be your scene. Derive from `jop::Scene`
2. Define the constructor. Call the `jop::Scene` constructor in the initialization list and pass a string to identify your scene.
3. Provide your functionality by overriding the virtual functions. For all available methods, see the reference.

```C++
class MyScene : public jop::Scene
{
public:

    MyScene()
        : jop::Scene("My Awesome Scene")
    {}

    void postUpdate(const double deltaTime) override
    {
        // Some game update logic here...
    }
};
```

- The 'pre' and 'post' prefixes in the `update`, `fixedUpdate` and `draw` methods represent their timing. 'Pre' means the call takes place before all the objects inside the scene are processed, and the 'post' calls after.

### Adding your scene to the engine
1. From the `jop::Engine` object you created before, call the `createScene` function. This will call its constructor and set it as the active scene.
2. You scene will begin to be used once `runMainLoop` has been called.

```C++
eng.createScene<MyScene>();
```
- As you can see, the `createScene` function takes the type of your scene as a template argument. This means it's the engine that will take care of the construction and destruction. You will never need to manage scene objects yourself.

### The shared scene
`jop::Engine` contains a scene that always exists, regardless of the state of the "proper" scene. The shared scene can be used in setting up common functionality which is meant to be present always. For example, you could build your game's menu systems using the shared scene, so that the system would stay the same even when a new game world is loaded.  

You can access the shared scene by calling `jop::Engine::getSharedScene`.

There's also use `setSharedScene` to replace the default scene with a scene of another type.