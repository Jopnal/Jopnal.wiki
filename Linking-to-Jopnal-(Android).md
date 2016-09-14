### Method 1

[Use the Android template project](https://github.com/Jopnal/Jopnal-android-template)

Using the template is recommended if you're not familiar with the Android build system, or just want to get going quickly.
The template project is constrained to pre-built Jopnal libraries with pre-defined settings, although it's entirely possible to just replace the included headers & libraries.


### Method 2 (recommended)

1. [Build Jopnal from source and install](https://github.com/Jopnal/Jopnal/wiki/Compiling-Jopnal-(Android))
2. Add jopnal-activity as a module to your Application.mk, before your application module
3. Link against jopnal as a shared library
4. Link against jopnal-main as a static **whole** library
5. Use your favorite method of building & deploying your application (ANT, Eclipse etc...)