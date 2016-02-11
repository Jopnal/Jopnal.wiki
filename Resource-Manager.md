The resource manager is a central class to handle all your resource loading.

### Basic usage
A `jop::ResourceManager` instance is loaded by `jop::Engine::loadDefaultConfiguration`. It is supposed to be used as a singleton, and any attmpts to create additional instances will result in an assertion failure.  

`jop::ResourceManager` has a couple of template functions to load resources:
```C++
std::weak_ptr<T> getResource<T>(const Args&...);

std::weak_ptr<T> getNamedResource<T>(const std::string&, const Args&...);  

std::weak_ptr<T> getEmptyResource<T>(const Args&...);
```

- The first version takes a string as its first argument, which is used to name the resource and also passed to the resource's `load` function. The Args are also passed.
- The latter version, which always takes a std::string as an argument, will not pass the string into the resource's `load` function, only the Args. The string will be used to name the resource.  
- The third version will simply construct the resource, passing the arguments to the constructor, without calling the `load` function. The first argument must be a string, as it will be used to name the resource.

All of these versions return a std::weak_ptr with the resource. If the pointer is empty, the load didn't succeed:
```C++
if (returnVal.expired())
{
    // loading failed
}
```

### Defining your own resources
The only requirements for being able to load your own resources using the resource manager are the following:  
- Your resource must inherit from `jop::Resource`. There are, however, no virtual methods you'll need to override.
- Your resource's constructor must take a `const std::string&` as the first argument. You can have more arguments, but then you can only use resource manager's `getEmptyResource`.
- Your resource must have a function called `load`, and its return value must be convertible to `bool`.
- If you wish to use `getResource`, you'll need to have a `load` function which takes a `const std::string&` as its first argument.

### Default and error resources
`ResourceManager` has a feature that attempts to load a default resource in case of failure. If a resource fails to load, the resource manager first tries to call the resource's `getError` function. Next it tries to call `getDefault`. Only after both have failed, an empty pointer is returned.

To make `ResourceManager` consider error/default resources, you'll need to define either a static `getError` or `getDefault` function, or you can have both. Both of the functions need to have the following signature:
```C++
static std::weak_ptr<T> getError();
```  

**Warning:** If you use `ResourceManager` to load the error/default resource (as you should), you'll want to use the `getEmptyResource` function to create the resource and then load it separately. Otherwise, if the error/default resource fails to load, it will lead to infinite recursion.