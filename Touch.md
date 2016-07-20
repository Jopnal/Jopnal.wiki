Touch is currently only supported for android.   
`WindowEventHandler` has a basic interface for capturing touch events.  

### Touch events
The following virtual functions are available:  
- `void WindowEventHandler::touchEvent(const int, const float, const float)`  
- `void WindowEventHandler::touchReleased(const int, const float, const float)`  
- `void WindowEventHandler::touchMoved(const int, const float, const float)`  
- `void WindowEventHandler::touchMovedApsolute(const int, const float, const float)`  
- ` void WindowEventHandler::touchScrolled(const float, const float)`  

The integer argument is the index number of touch or a finger, and floats are vertical and horizontal positions.  
Currently ten simultaneous touches are supported.   
Example:
```C++
void touchMoved(const int i, const float x, const float y) override
{
 if(i==0)
   findChild("example")->move(x, y, 0.f);
   else
    findChild("example")->rotate(x, 0.f, y);
}
```  
### Touch state  
Alternatively you can poll the current state of a touch. For this use function `isDown(const int id = 0)`:  
```C++
if (jop::Touch::isDown(0... 9))
//Do something
```
### Touch position  
You can get the current position of a touch, with funtion `getPosition(const int id = 0)`:  
```C++
if (jop::Touch::getPosition(0... 9) == glm::vec2(5, 5))
//Do something
```
If touch isn't happening getPosition returns (-1.f, -1.f). It's Recommended to use state and position functions together.  
Example:
```C++
 glm::vec2 currentTouch;

 if (jop::Touch::isDown())
    currentTouch = jop::Touch::getPosition();
``` 