The sound stream is secondary tool for creating sounds and is meant to be used for long music tracks.  
It is component for objects and reads audio data straight from file.

###Basic usage
A `jop::SoundStream` instance is created when new `jop::SoundStream` component is created into object of choice.
It is inherited from `jop::SoundSource` as is [`jop::SoundEffect`](https://github.com/DrJonki/Jopnal/wiki/Sound-Effect). `jop::SoundSource` is base class and is not used directly. It is either created with name as parameter or it can be cloned from another object. In which case it is created with same values and data including path to file.
```c++
1. SoundStream(Object& object, const std::string& ID);` 
2. SoundStream(const SoundEffect& other);
```

`jop::SoundStream` uses same methods as `jop::SoundEffect` and as such its [tutorial page](https://github.com/DrJonki/Jopnal/wiki/Sound-Effect) should be read first.

There are actually only two differences between them. But own classes were created because these classes read information
differently.

[SoundStream's reference page](http://jopnal.net/Doxygen/annotated.html)  
**Firstly** instead of setBuffer() of `jop::SoundEffect` we use:

```c++
1.  setPath(const std::string& path);
```
1.  This will open file where from `jop::SoundStream` reads its audio.  
    This path will remain open and as memory's burden as long as `jop::SoundStream` instance remains so it is advisable to         
    delete it when it is no more needed. Especially in projects that have already big memory usage.

**Secondly** `jop::SoundStream` as it is does not use nor support  [speed of sound](https://github.com/DrJonki/Jopnal/wiki/Sound-Effect#speed-of-sound).
