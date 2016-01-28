This tutorial will show you the initial starting-up of the Jopnal engine and how to begin adding your own functionality.  
 See the [reference page](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_engine.html) for more details on the methods mentioned on this page.

### Engine construction
1. Contruct a `jop::Engine` object. The constructor will take three arguments: The project name and the arguments passed from main().
2. Call the engine member function `loadDefaultConfiguration`. This will do some basic sub system initialization. However, instead of calling this function, it is possible to load all the required sub systems yourself with the `createSubsystem` function.
3. Call the engine member function `runMainLoop`. This will start up the main game loop and all the systems will begin their cycle.

```C++
int main(int argc, char* argv[])
{
    // Construct a jop::Engine object
    jop::Engine eng("JopTestProject", argc, argv);

    // Load the default configuration. Refer to this function's documentation
    // for details on what this does.
    eng.loadDefaultConfiguration();

    // Run the main loop
    return eng.runMainLoop();
}
```
- You can always use the standard entry point (main) as long as you've linked to jopnal-main.lib.
- The above example gets the engine running, but is not really usable like this. For one, you cannot close the resulting program other than killing it in the task manager or your IDE.