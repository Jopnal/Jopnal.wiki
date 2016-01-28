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

    void update(const double deltaTime) override
    {
        const float delta = static_cast<float>(1.0 * deltaTime);
        getObject().rotate(delta, delta, 0.f);
    }
}
```
- See the reference for all available virtual methods.