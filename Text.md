`Text` is used when you want to draw text in your project. Text's main features include multiple different styles, kerning and support for different fonts. Text inherits from [GenericDrawable](https://github.com/Jopnal/Jopnal/wiki/Drawables#genericdrawable) and is used as a [Component](https://github.com/Jopnal/Jopnal/wiki/Components).

# Usage
To use text for drawing you will need an `Object` that has the text `component` created for it. But there are some additional necessary methods that need to be called before you can actually render and see the text on your screen. At least you will need the actual string you wish to render and a color for it. Simple usage:
```C++
jop::WeakReference<jop::Object> myText;
// Reference to the renderer as parameter just like in other drawables
myText->createComponent<jop::Text>(getRenderer()).setString("Hello world!).setColor(jop::Color::Red);
```
This will result in a red "Hello world!" text in (0, 0, 0) location, using default size, default font and default style.

For advanced usage you can use the following methods:
* setFont(const jop::Font& font) - See [Font](https://github.com/Jopnal/Jopnal/wiki/Font) for reference
* setStyle(const uint32 style) - See below for styles
* Note that text size is determined by font size!

### Styles
Text supports multiple styles simultaneously. What this means you can use any number of the styles at the same time how ever you desire. By default no style will be active. Styles include:
* Italic
* Underlined
* Strikethrough
```C++
// Using all styles at the same time
setStyle(jop::Text::Underlined|jop::Text::Strikethrough|jop::Text::Italic)
```


