The listener is component that determines how sound is heard in relatively to itself. It is component and should be attached to same object as controlled camera is.

###Basic usage
A `jop::Listener` instance is created when listener component is created. However as static class it works even without component but it will be stuck at [0.0.0] coordinates. There also should be only one instance of `jop::Listener` for it uses same global variables and as such another instance will overwrite over later.

```c++
1. Listener(Object& object, const std::string& ID);
```  
```c++
1.  getObject("Object's name comes here")->createComponent<jop::Listener>("Any identifier will do");
```
As component listener does have default copy constructor so be mindful not to accidentally create two listeners when cloning objects.
Listeners update method is automated and it will update its position and direction according to its owner object.

Referenced methods are:
```c++
1. setGlobalVolume(float vol);
2. getGlobalVolume();
```
Global volume determines volume for all audio. Default is 100.f and range is 0.f-100.f.