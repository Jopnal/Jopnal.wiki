`WindowEventHandler` is able to receive entered text from the window. This is ideal for the use in UI text fields, for example, where unicode input is required.  

The virtual method for receiving text events is:
```C++
void textEvent(const unsigned int codePoint);
```  

This callback will receive an unicode code point which has taken into account for all the modifiers and the locale.