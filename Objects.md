Objects mainly represent the physical objects within the game world. Objects don't have much behaviour by themselves, but act as containers for different Components.  
See the [reference pages](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_object.html) for more details on the methods mentioned on this page.

### Creating objects
To create an object, use the scene's `createObject` method. This will create an object and return a reference to it that you can use to access/initialize it.

```C++
Object& ref = sceneObject.createObject("New Object");
ref.setPosition(0, 0, -50);
```

### Adding components
You can add components to an object by using the `createComponent` method. It takes as a template argument the type of the component you want to create. This method will return a reference to the component that you can use to access/initialize it.

```C++
ComponentType& ref = objectReference.createComponent<ComponentType>("Component Name", "PossibleExtraArgumentToPassToConstructor");
ref.doStuffWithTheComponent();
```

- `createComponent` automatically passes the object's reference as the first argument into the component's constructor. The constructors of the components you define should always accommodate this.