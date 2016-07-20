`WindowEventHandler` has a basic interface for capturing keyboard input.  

### Key events
The following virtual functions are available:  
- `void keyPressed(const int key, const int scanCode, const int mods)`
- `void keyReleased(const int key, const int scanCode, const int mods)`
- `void textEntered(const unsigned int)`  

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

Function `textEntered(const unsigned int)` gives unicode value of the pressed key.  

### Key state  
Alternatively you can poll the current state of a key. For this the function `isKeyDown(const int key)` is available:  
```C++
if (jop::Keyboard::isKeyDown(jop::Keyboard::W))
    moveForward();
```

### Virtual keyboard  
If you are developing for android you can open or close virtual keyboard with function `showVirtualKeyboard(const bool show)`  
```C++
jop::Keyboard::showVirtualKeyboard(true);             ///< Opens keyboard.
//Capture input here.

 if (jop::Keyboard::isKeyDown(jop::Keyboard::Enter))
{
     //Use captured input here.
     jop::Keyboard::showVirtualKeyboard(false);       ///< Closes keyboard.
}

```