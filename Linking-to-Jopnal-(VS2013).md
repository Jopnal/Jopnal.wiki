# Linking to Jopnal (Visual Studio 2013)

***
### 1. [Download](https://github.com/DrJonki/Jopnal/releases/latest) the Jopnal library
### 2. Include (TODO)
### 3. Link (static/dynamic) (TODO)
### 4. Compile (TODO)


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
        static float count = 0.f;
        count += deltaTime;

        // Close the engine after three seconds
        if (count > 3.f)
            jop::Engine::exit();
    }
};

int main(int argc, char* argv[])
{
    // Construct a jop::Engine object
    jop::Engine eng("Jopnal Test Project", argc, argv);

    // Load the default configuration. Refer to this function's documentation
    // for details on what this does.
    eng.loadDefaultConfiguration();

    // Create and load a TestScene
    eng.createScene<TestScene>();

    // Run the main loop. The engine will return once jop::Engine::exit() has been called.
    return eng.runMainLoop();
}