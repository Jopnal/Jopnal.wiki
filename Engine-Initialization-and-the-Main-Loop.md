This tutorial will show you the initial starting-up of the Jopnal engine.  
See the [reference page](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_engine.html) for more details on the methods mentioned on this page.

### Engine construction
1. Use the JOP_ENGINE_INIT macro to initialize the engine. This will start up the engine and set up all underlying systems.
2. Use the JOP_MAIN_LOOP macro. This will start running the main loop and all the systems will begin their cycle.

```C++
#include <Jopnal/Jopnal.hpp>

int main(int argc, char* argv[])
{
    // Initialize the engine.
    //
    // The first argument is your project name. This is needed to initialize the config data directories.
    // The second and third arguments are for passing the arguments from main().
    JOP_ENGINE_INIT("MyProject", argc, argv)

    // Start the main loop
    return JOP_MAIN_LOOP;
}
```
- You can always use the standard entry point (main) as long as you've linked to jopnal-main.lib.
- You can close the program by clicking the window's close button (the red X).