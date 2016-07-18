Components are _the thing_ in a component based architecture (obviously). They define much of the engine and game specific functionality and you'll most likely find yourself using them quite a lot when developing with Jopnal.  
See the [reference pages](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_component.html) for more details on the methods mentioned on this page.

### Defining components
Components, by themselves, don't do anything. You'll need to provide any functionality you need yourself. This is what a really simple component might look like:
```C++
class ObjectRotator : public jop::Component
{
public:

    ObjectRotator(jop::Object& objRef)
      : jop::Component(objRef)
    {}

    void update(const float deltaTime) override
    {
        getObject().rotate(deltaTime, deltaTime, 0.f);
    }
}
```
- See the reference for all available virtual methods.
- Copying components works a bit differently than in standard C++. Component's copy constructor takes two arguments: the other component to be copied and a reference to the new object it'll be bound to. If you mean to clone objects that use a specific component, you'll need to define the component's copy constructor correctly, as well as override its `clone()` method. For this, see the `JOP_GENERIC_COMPONENT_CLONE` macro.