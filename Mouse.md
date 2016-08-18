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
Like with keyboard keys, you can query the current state of a button, using `isButtonDown(const int button)`:
```C++
if (jop::Mouse::isButtonDown(jop::Mouse::Left))
    shoot();
```
### Mouse mode 
Mouse can be visible, hidden or locked into center of the screen, using `setMouseMode(const Mode mode)`.  

Available modes:  
- **Visible** - _Makes cursor visible and behave normally._  
- **Hidden** - _Makes cursor invisible when its not over the client area of the window, but does not restrict it from leaving._  
- **Frozen** - _Hides and grabs the cursor, providing virtual and unlimited cursor movement._  
```C++
jop::Mouse::setMouseMode(jop::Mouse::Frozen);
```
### Mouse clipping 
You can restrict freed mouse into aplication's window, using `setClipping()`:
```C++
jop::Mouse::setMouseMode(jop::Mouse::Visible)
jop::Mouse::setClipping();
```
If you want to restrict mouse into some area for example ingame menu, you can do so using  
`setClipping(const int minX, const int maxX, const int minY, const int maxY)`:  
Parameters are equal to resolution.
```C++
jop::Mouse::setClipping(glm::ivec2(0,100), glm::ivec2(0,100)); ///< Mouse will be stuck in upper left corner.
```
You can free mouse, using `releaseClipping()`:
```C++
jop::Mouse::releaseClipping();
```