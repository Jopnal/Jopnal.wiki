Objects mainly represent the physical objects within the game world. Objects don't have much behavior by themselves, but act as containers for different components.  
See the [reference pages](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_object.html) for more details on the methods mentioned on this page.

### Creating objects
To create an object, use the scene's `createChild` method. This will create an object and return a reference to it that you can use to access/initialize it.

```C++
jop::WeakReference<jop::Object> ref = myScene.createChild("New Object");
ref->setPosition(0, 0, -50);
```

The objects are stored in a std::vector, which implies that its contents may be reallocated as objects are created/deleted, invalidating all references. `jop::WeakReference` is meant to remedy this. It will keep track of the objects address and update it when it changes, so you may always access the object in a safe way as long as you keep a copy of the reference around. When handling objects that may be deleted at any time, you may check one's existence by calling the `WeakReference` method `expired()`, which will return true if the object doesn't exist any more.

### Adding components
You can add components to an object by using the `createComponent` method. It takes as a template argument the type of the component you want to create. This method will return a reference to the component that you can use to access/initialize it.

```C++
ComponentType& ref = objectReference.createComponent<ComponentType>("PossibleArgumentsToPassToConstructor");
ref.doStuffWithTheComponent();
```

- `createComponent` automatically passes the object's reference as the first argument into the component's constructor. The constructors of the components you define should always accommodate this.
- Unlike when using objects, components are guaranteed to keep the same memory address for their whole life time. Thus it's safe to refer to them using a regular reference.

### Querying objects
[See the `find*` methods](http://jopnal.net/doxygen/classjop_1_1_object.html#a0aca180d0d9393221dbfc5b1b60434ab)
