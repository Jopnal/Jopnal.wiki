# Linking to Jopnal (Visual Studio 2013)

***
### 1. [Download](https://github.com/DrJonki/Jopnal/releases/latest) the Jopnal library and extract it
### 2. Create a project
1. Open Visual Studio 2013 and select **FILE->New Project...**
2. Select **Win32 Project**, click **Next >**
3. Select **Empty Project**, click **Finish**

### 3. Include the library
1. **Right click** on your project and select **Properties**
2. From the menu on the left, select **Configuration Properties->C/C++->General**
3. In the **Additional Include Directories** box, click on the arrow on the side and select **<Edit...>**
4. Add the path to the library's **include** directory, click **OK**

### 4. Link to the library
1. In the property pages, select **Configuration Properties->Linker->General**
2. In the **Additional Library Directories** box, click on the arrow on the side and select **<Edit...>**
3. Add the path to the library's **lib** directory, click **OK**
4. In the property pages, select **Configuration Properties->Linker->Input**
5. Edit the **Additional Dependencies** field and add **jopnald.lib** and **jopnal-maind.lib**, click **OK**. (Note: In release configuration, you would leave out the 'd' suffix)
6. Close the property pages by clicking **OK**

### 4. Add code
1. Click on the **Source** filter under your project and select **Add->New Item...**
2. Select **C++ File** and click *Add*
3. Paste the code from below
4. Finally create a new folder called **Resources** where your project file resides. You can easily find this location by right-clicking on your project in Visual Studio and selecting **Open Folder in File Explorer**
5. Hit F5 to compile and run the program. If you see something akin to the next picture, then congratulations, you've successfully linked Jopnal!


***
### HelloWorld.cpp

``` c++
#include <Jopnal/Jopnal.hpp>

class EventHandler : public jop::WindowEventHandler
{
public:

    EventHandler(jop::Window& window)
        : jop::WindowEventHandler(window)
    {}

    void closed() override
    {
        jop::Engine::exit();
    }
};

class TestScene : public jop::Scene
{
public:

    TestScene()
        : jop::Scene("TestScene")
    {}

    void postUpdate(const double deltaTime) override
    {
        static double count = 0.0;
        count += deltaTime;

        // Close the engine after three seconds or when the window close button is pushed.
        if (count > 5.0)
            jop::Engine::exit();
    }
};

// You can use standard main instead of WinMain as long as you correctly linked to jopnal-main.lib
int main(int argc, char* argv[])
{
    // Construct a jop::Engine object
    jop::Engine eng("JopTestProject", argc, argv);

    // Load the default configuration. Refer to this function's documentation
    // for details on what this does.
    eng.loadDefaultConfiguration();

    // One thing the previous function does is create a window with the default settings.
    // Let us fetch that window and set the event handler.
    eng.getSubsystem<jop::Window>()->setEventHandler<EventHandler>(/* Window reference will automatically be passed */);

    // Create and load a TestScene
    eng.createScene<TestScene>();

    // Run the main loop. The engine will return once jop::Engine::exit() has been called.
    return eng.runMainLoop();
}