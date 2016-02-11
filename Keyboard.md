`WindowEventHandler` has a basic interface for capturing keyboard input.  

The following virtual functions are available:  
- `void keyPressed(const int key, const int scanCode, const int mods)`
- `void keyReleased(const int key, const int scanCode, const int mods)`

The first argument is the virtual key code, which you can compare against the enums found in the `jop::Keyboard` class. Example:
```C++
if (key == jop::Keyboard::Escape)
    jop::Engine::exit();
```  

The seconds argument (scanCode) is the key's scan code, which you can use to differentiate keys in non-US key layouts.  

The third arguments is a bit field containing all the modifier keys that were pressed down at the time of the key press/release. Example:
```C++
if ((mods & jop::Keyboard::Modifier::Shift) != 0)
    // do stuff...
```