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

  // Variant which ignores the return type in case it causes compilation errors
  JOP_BIND_MEMBER_COMMAND_NORETURN(&Myclass::someFunc, "someFunc");

JOP_END_COMMAND_HANDLER(MyHandler)
```

**Extending and existing handler**  
In some cases you might want to hook into an existing command handler to add to its commands, such as when deriving a class from `jop::Component`. In these cases you'll use `JOP_DERIVED_COMMAND_HANDLER`:
```C++
// Notice that no namespace is specified for Component
JOP_DERIVED_COMMAND_HANDLER(Component, MyDerivedHandler)

  // Bind your functions like in the previous example...

JOP_END_COMMAND_HANDLER(MyDerivedHandler)
```  
Now when messages are sent to components, MyDerivedHandler's commands will be considered as well.  
**Note:** When using a derived command handler, it must be registered in the same namespace as the original. In `jop::Component`'s case, `MyDerivedHandler` would exist in the `jop` namespace.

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