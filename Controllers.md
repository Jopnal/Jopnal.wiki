`Jopnal` can support up to 16 controllers or joysticks, except on android `Jopnal` can currently handle only one controller. There are a total of five callbacks for controller handling. 

### Connects/disconnects
`WindowEventHandler` is able to detect when controllers are connected or disconnected. The callbacks for this are:  
```C++
void controllerConnected(const int index, const std::string& name);
void controllerDisconnected(const int index);
```  
The connected callback returns the index if the controller and its name in human-readable form. This callback is invoked at startup and whenever a new controller is connected.  
The disconnected callback is simply called when any existing controllers are disconnected. It will not be called during window destruction.  

### Axes
The controller axis callback looks like this: `void controllerAxisShifted(const int index, const int axisIndex, const float shift)`
It is called whenever the controller axis is in a state that overcomes the dead zone. The `Controller` class has enumerations for axes to help with identification.  Also, as you can see, the first argument is the controller index. This means that to use multiple controllers, you'll need to differentiate between them yourself using their indices.

### Buttons
The button callbacks look like this:  
```C++
void controllerButtonPressed(const int index, const int button);
void controllerButtonReleased(const int index, const int button);
```  
The `Controller` class has enumerations for controller buttons.

### Realtime
Functions:  
```C++
static int controllersPresent();
static bool iscontrollerPresent(const int index);
static bool isButtonDown(const int index, const int Button);
static glm::vec2 rightStickOffset(const int index);
static glm::vec2 leftStickOffset(const int index);
```  
for example:
```C++
if(jop::Controller::isButtonDown(0, jop::Controller::XBox::B))
{
if(jop::Controller::leftStickOffset(0).y>=0.8f)
exampleClimpUp();
else if(jop::Controller::leftStickOffset(0).y<=-0.8f)
exampleDropDown();
}
```  

The `Controller` class has enumerations for controller buttons.
