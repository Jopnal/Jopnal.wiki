# Linking to Jopnal (Visual Studio 2013)

***
### 1. [Download](https://github.com/DrJonki/Jopnal/releases/latest) the Jopnal library and extract it
___
### 2. Create a project
- Open Visual Studio 2013 and select **FILE->New Project...**
- Select **Win32 Project**, click **Next >**

![](http://s24.postimg.org/7fn30w11x/new_Project.png)

- Select **Empty Project**, click **Finish**

![](http://s24.postimg.org/qw7snew5x/project_Options.png)
___
### 3. Include the library
- **Right click** on your project and select **Properties**

![](http://s24.postimg.org/d19i4y1qt/project_Properties.png)

- From the menu on the left, select **Configuration Properties->C/C++->General**
- In the **Additional Include Directories** box, click on the arrow on the side and select **<Edit...>**

![](http://s24.postimg.org/o4oiwsxn9/include_Edit.png)

- Add the path to the library's **include** directory, click **OK**

![](http://s24.postimg.org/3yl0xx1zp/include_Dir.png)
___
### 4. Link to the library
- In the property pages, select **Configuration Properties->Linker->General**
- In the **Additional Library Directories** box, click on the arrow on the side and select **<Edit...>**

![](http://s24.postimg.org/6xrxl1bh1/lib_Dir_Edit.png)

- Add the path to the library's **lib** directory, click **OK**

![](http://s24.postimg.org/y9n6mdg7p/lib_Dir_Edit_Path.png)

- In the property pages, select **Configuration Properties->Linker->Input**
- Edit the **Additional Dependencies** field and add **jopnald.lib** and **jopnal-maind.lib**, click **OK**. (Note: In release configuration, you would leave out the 'd' suffix)

![](http://s24.postimg.org/i6apmkeol/input.png)

- Close the property pages by clicking **OK**

___
### 4. Add code
- Click on the **Source** filter under your project and select **Add->New Item...**

![](http://s24.postimg.org/q6kexb68l/create_File_Select.png)

- Select **C++ File** and click **Add**

![](http://s24.postimg.org/8hso5ouhh/add_File.png)

- Paste the code from below
- Finally create a new folder called **Resources** where your project file resides. You can easily find this location by right-clicking on your project in Visual Studio and selecting **Open Folder in File Explorer**
- Hit F5 to compile and run the program. If you see something akin to the next picture, then congratulations, you've successfully linked Jopnal!

![](http://s24.postimg.org/5u7t92qtx/finished.png)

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