WindowEventHandler provides the means to access the window events. It doesn't provide too many bells & whistles but is easy to extend upon to provide the input system for your game.

### Basic Usage
`WindowEventHandler` is a polymorphic class you'll need to inherit from to provide your functionality. It provides several virtual callbacks for different types of input. See the [reference](http://jopnal.net/Doxygen/classjop_1_1_window_event_handler.html).  

This is what a very basic event handler might look like:  
```C++
class MyEventHandler : public jop::WindowEventHandler
{
public:

    MyEventHandler(jop::Window& windowRef)
      : jop::WindowEventHandler(windowRef)
    {}

    void closed() override
    {
        jop::Engine::exit();
    }

    void keyPressed(const int key, const int /*scan code*/ , const int /* modifiers */) override
    {
        if (key == jop::Keyboard::Escape)
            closed();
    }
};
```

To make a window use the brand new event handler, you'll need to bind it first. You can do this by calling the `jop::Window` method `setEventHandler`:
```C++
jop::Window* myWindow = jop::Engine::getSubsystem<jop::Window>();

myWindow->setEventHandler<MyEventHandler>();
```  
The reference to the window will be passed automatically as the first argument.