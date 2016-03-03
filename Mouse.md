`WindowEventHandler` has a single virtual method for mouse movement, two for mouse buttons and one for the scroll wheel. Additionally there are callbacks for when the cursor leaves or enters the window.

### Entered/left
When the cursor leaves the window, the virtual method `mouseLeft` is called. Respectively, `mouseEntered` is called when it's brought back.

### Mouse movement
The callback for mouse movement in `WindowEventHandler` is: `void mouseMoved(const float x, const float y)`.
When the mouse mode is `Frozen`, the coordinates are relative to the last mouse position, otherwise they're in screen coordinates, with the origin in the top-left corner of the window.  
  
To get the current position of the cursor, you may call `getCursorPosition()`.

### Mouse buttons
The mouse button callbacks work much the same ways as the [keyboard](https://github.com/DrJonki/Jopnal/wiki/Keyboard) callbacks. Only difference is that they do not receive a scan code:
```C++
void mouseButtonPressed(const int button, const int mods);  
void mouseButtonReleased(const int button, const int mods);
```

### Scroll wheel
There's a single callback for capturing scroll wheel events: `void mouseScrolled(const int x, const int y)`.  
As you can see, it supports both vertical and horizontal scrolling.  

### Mouse button state  
Like with keyboard keys, you can query the current state of a button, using `mouseButtonDown(const int button)`:
```C++
if (myEventHandler.mouseButtonDown(jop::Mouse::Left))
    shoot();
```