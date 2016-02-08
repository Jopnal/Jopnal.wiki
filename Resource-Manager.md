The resource manager is a central class to handle all your resource loading.

### Basic usage
A `jop::ResourceManager` instance is loaded by `jop::Engine::loadDefaultConfiguration`. It is supposed to be used as a singleton, and any attmpts to create additional instances will result in an assertion failure.  

`jop::ResourceManager` has a couple of template functions to load resources:
```C++
std::weak_ptr<T> getResource<T>(const std::string&, const Args&...);

std::weak_ptr<T> getNamedResource<T>(const Args&...);
```

- The former version takes a string as its first argument, which is used to name the resource and also passed to the resource's `load` function. The Args are also passed.
- The latter version, which always takes a std::string as an argument, will not pass the string into the resource's `load` function, only the Args. The string will be used to name the resource.  

Both of these versions return a std::weak_ptr with the resource. If the pointer is empty, the load didn't succeed:
```C++
if (returnVal.expired())
{
    // loading failed
}
```

### Defining your own resources
The only requirements for being able to load your own resources using the resource manager are the following:  
- Your resource must inherit from `jop::Resource`. There are, however, no virtual methods you'll need to override.
- Your resource must have a function called `load`, and its return value must be convertible to `bool`.
- If you wish to use `getResource` rather than `getNamedResoure`, you'll need to have a `load` function which takes a `const std::string&` as its first argument.