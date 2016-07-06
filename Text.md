Text is used when you want to draw text in your project. Text's main features include multiple different styles, kerning and support for different fonts.

# Usage
To use text for drawing you will need an Object that has the text component created for it. Simply:
```C++
jop::WeakReference<jop::Object> myText;
// Reference to the renderer as parameter just like in other drawables
myText->createComponent<jop::Text>(getRenderer());
```
