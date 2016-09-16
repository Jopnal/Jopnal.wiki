Here you'll learn how to build Jopnal from the ground up, using the CMake build system. **For this tutorial, you'll need to have either Visual Studio 2013 or 2015 installed**.

***
### 1. [Download and install CMake](https://cmake.org/download/) (version 3.1 or greater required)
- Use the default settings while installing  

### 2. [Download](https://github.com/Jopnal/Jopnal/archive/master.zip) the latest master and extract
### 3. Generate the project files with CMake
- **Start CMake**
- **Set the source path to point where you downloaded the master**:  

![](https://s11.postimg.org/uwtn7qjg3/source_Path.png)
- **Set the output path (the engine will be compiled into this folder)**:  

![](https://s4.postimg.org/j6h7bvegt/out_Path.png)
- **Click "Configure"**
- **Set the correct generator.**  (for Visual Studio 2013, you would choose "Visual Studio 12 2013"):  

![](https://s13.postimg.org/jgex2vnt3/generator.png)
- **Click "Finish"**
- **Wait for it to configure, after which, check "JOP_BUILD_EXAMPLES". Leave everything else at default:**  

![](https://s21.postimg.org/jztioozav/options.png)
- **Click "Configure" again, and then "Generate".**
- **Wait for the generation to be done, after which you may close CMake**  

### 4. Compile the engine & examples
- **Go to the CMake output folder.** This is the second folder you set up in CMake.
- **Double click on "Jopnal.sln". Visual Studio should automatically open:**  

![](https://s10.postimg.org/cw5pdqrbt/files.png)
- **Set the start-up project. Choose any of the examples**:  

![](https://s11.postimg.org/ovckdrljn/startup.png)
- **Hit F5, and the engine, all the dependencies and the examples will be compiled. Once done, the example you chose as the start-up will start. If this all happens successfully, you've successfully compiled Jopnal!**
- You may now start to develop your games. You may use one of the examples as a base, or you may follow the [linking tutorial](Linking-to-Jopnal-(VS)) to create a new project from scratch (only this time using the .lib and .dll files from the compiled project).