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

    JOP_GENERIC_CLONE(className)

    void update(const double deltaTime) override
    {
        const float delta = static_cast<float>(1.0 * deltaTime);
        getObject().rotate(delta, delta, 0.f);
    }
}
```
- See the reference for all available virtual methods.
- You'll need to include the macro `JOP_GENERIC_CLONE` to make your component compile. This is because `Component` has a pure virtual method called `clone` which needs to be overridden. The macro simply overrides the function and uses your component's copy constructor to create a copy of the component. This, of course also means that you'll need to have a valid copy constructor in all your components.