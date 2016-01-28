`Subsystem` is meant for situations where you need to define some engine-wide functionality you can't use the shared scene for.  
See the [reference page](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_subsystem.html) for more details on the methods mentioned on this page.

### Defining a sub system
Essentially, to define a custom sub system, you'll create a class that inherits from `jop::Subsystem`.

```C++
class MetricsObserver : jop::Subsystem
{
public:

    MetricsObserver()
      : jop::Subsystem("Metrics Observer")
    {}

    void postDraw() override
    {
        // Do some stuff after rendering...
    }
}
```

### Adding a sub system to engine
Simply call `createSubsystem` from a `jop::Engine` object to construct and set the sub system active.

```C++
engineObject.createSubsystem<MetricsObserver>();
```