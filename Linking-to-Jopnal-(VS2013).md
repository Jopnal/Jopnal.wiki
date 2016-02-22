# Linking to Jopnal (Visual Studio 2013)

### 1. [Download](https://github.com/DrJonki/Jopnal/releases/latest) the Jopnal library and extract it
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
- Set **Use Library Dependency Inputs** to **Yes**. This is needed for serialization to work correctly.  

![](http://s23.postimg.org/shrpamoij/Untitled.png)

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
- Hit Ctrl+Shift+B to compile the program.
- Copy "Jopnal Resources.dll" from the "bin" folder into the Visual Studio working directory.
- Hit F5 in Visual Studio. If you see something akin to the next picture, then congratulations, you've successfully linked Jopnal!

![](http://s24.postimg.org/5u7t92qtx/finished.png)

***
### HelloWorld.cpp

``` c++
#include <Jopnal/Jopnal.hpp>

class TestScene : public jop::Scene
{
public:

    TestScene()
        : jop::Scene("TestScene")
    {}

    void postUpdate(const float deltaTime) override
    {
        static float count = 0.0f;
        count += deltaTime;

        // Close the engine after five seconds or when the window close button is pushed.
        if (count > 5.0f)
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

    // Create and load a TestScene
    eng.createScene<TestScene>();

    // Run the main loop. The engine will return once jop::Engine::exit() has been called.
    return eng.runMainLoop();
}