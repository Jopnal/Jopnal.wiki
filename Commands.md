Coupled with the message system, come commands. Commands allow you to bind functions so that they can be called via messages.  

### Registering new commands
To bind a function to a command, you must first have a `CommandHandler` instance. The easiest way to create a new instance is to use the supplied macros:  
```C++
JOP_REGISTER_COMMAND_HANDLER(MyHandler)

  // Function binders here

JOP_END_COMMAND_HANDLER(MyHandler)
```  
These two macros will create a new `CommandHandler` instance. To make it have static storage duration, you should register it in the global scope of a .cpp file.  

The functions are bound using the macros `JOP_BIND_COMMAND` and `JOP_BIND_MEMBER_COMMAND` as well as their variants: 
```C++
JOP_REGISTER_COMMAND_HANDLER(MyHandler)
  
  // Basic versions of the bind macro. The first argument is a pointer to the function and the second
  // is the command name, which will be used when calling the command. The command name can be different
  // from the function name.
  JOP_BIND_COMMAND(&myFreeFunction, "myFreeFunction");
  JOP_BIND_MEMBER_COMMAND(&MyClass::memFunc, "memFunc");

  // When binding a function which is one of multiple overloads, you'll need to explicitly specify
  // the signature.
  JOP_BIND_COMMAND((void (*)(int, float))&someFuncOverload, "someFuncOverload");

  // Should you want to bind multiple overloads of the same function, you'll need to give them all a different name.
  // Also see the previous example.
  JOP_BIND_COMMAND((void (*)(int))&someFuncOverload, "someFuncOverload2");

  // Variant which returns Message::Result::Escape when called
  JOP_BIND_MEMBER_COMMAND_ESCAPE(&MyClass::funcShouldEscape, "funcShouldEscape");

JOP_END_COMMAND_HANDLER(MyHandler)
```

### Calling the bound functions
There's a dedicated macro for calling a command: 
```C++
jop::Any instance, returnVal;
JOP_EXECUTE_COMMAND(MyHandler, "someFuncOverload 1 2.0", instance, returnVal);
```
This macro will consider both free and member commands, unless the instance reference is empty, in which case only free functions will be considered. The return value reference can be empty as well, in which case the return value will be ignored. 

### Limitations
There are a few known limitations with the system:  
- You cannot register functions that return non-const references