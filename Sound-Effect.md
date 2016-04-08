The sound effect is main tool for creating sounds. It is component for objects and reads audio data from memory.

###Basic usage
A `jop::SoundEffect` instance is created when new `jop::SoundEffect` component is created into object of choice.
It is inherited from `jop::SoundSource` as is [`jop::SoundStream`](https://github.com/DrJonki/Jopnal/wiki/Sound-Stream). `jop::SoundSource` is base class and is not used directly. It is either created with name as parameter or it can be cloned from another object. In which case it is created with same values and data including audio.
```c++
1. SoundEffect(Object& object, const std::string& ID); 
2. SoundEffect(const SoundEffect& other);
```
Object is inherited automatically and is not needed to actually include in parameters in actual code. Here is example of usage.
```c++
1. getObject("Object's name comes here")->createComponent<jop::SoundEffect>("Sound's name comes here");  
2. cloneObject("Origin object's name comes here", "Clone object's name comes here");
```
Referenced methods are:
```c++
1.  setBuffer(const SoundBuffer& buffer);
2.  play();
3.  stop();
4.  pause();
5.  getStatus();
6.  setLoop(const bool loop);
7.  speedOfSound(const bool use);
8.  setGlobalSpeedOfSound(float speed);
9.  setPersonalSpeed(float speed);
10. setVolume(const float vol);
11. setPitch(const float value);
12. setListener(const bool toggle);
13. setAttenuation(const float at);
14. setMinDistance(const float min);
```
Every set methods has get-//- method to retrieve data.

1.  Takes reference to `jop::SoundBuffer` to insert into `jop::SoundEffect`'s buffer.
2.  Plays the sound. If boolean true is included into parameter, sound will not be restarted if it is already one playing.
3.  Stops sound from playing and resets it.
4.  Pauses sound allowing it to continue from same offset when play is called.
5.  Returns playing, paused or stopped as enumeration.
6.  Sets sound to start over when it is finished.
7.  If given parameter true [speedOfSound](https://github.com/DrJonki/Jopnal/wiki/Sound-Effect#speed-of-sound) will allow automated calculation when sound is actually played based on distance.
8.  Sets global multiplier for speed of sound that all sound use. (FTL_MIN-FTL_MAX) Default is 1.f.
9.  Sets personal multiplier for speed of sound that only owning sound instance uses.(FTL_MIN-FTL_MAX) Default is 1.f.
10. Sets volume for sound. (0-100.f) Default is 100 and it is maximum.
11  Sets pitch for sound. (0-2.f) Default is 1.f. It can be set to higher values but it is not meant to be higher and as such causes instability to the program.
12. Allows usage of [`jop::Listener`](https://github.com/DrJonki/Jopnal/wiki/Listener) that calculates position of the sound. Default is false and that allows sound to be heard from it's absolute position. Parameter true set sound to be heard as if it were next to camera.
13. Handles how fast sound's volume fades away based on distance. (0-100.f) Default is 1.f. 0.f Means that its volume will always be the same were it far or close.
14. Determines how far camera must be from sounds origin before sound starts fading. (1 or higher). Default is 1. 0 is forbidden.

For detailed reference list check [SoundEffect's reference page](http://jopnal.net/Doxygen/annotated.html).
Example code for using creating and using sound.
```C++
         getObject("Object")->createComponent<jop::SoundEffect>("Sound")
         ->speedOfSound(true)
         .setBuffer(jop::ResourceManager::getResource<jop::SoundBuffer>("TestSound.wav"))
         .setLoop(true)
         .setListener(false);

        static_cast<jop::SoundEffect&>(*getObject("Object")->getComponent("Sound")).play(true);
```
This code creates `jop::SoundEffect` Sound into `jop::Object` Object. Makes it calculate speed of sound. Gets audio file named TestSound.wav from memory or as in this case `jop::ResourceManager` creates new one. Then it sets sound to repeat and finally makes sure it is heard with surround effect from the level.

Our play function is possible do many ways but this is the exact version.
First it tells to compiler that we are looking sound then it finds reference from correct object into correct sound file.
after that we can use `jop::SoundEffect` Sound methods as play() with being certain that we are only making changes into desired sound. Parameter true enables check that if sound is already playing it will not reset in middle of playing by developer's own mistake. But if sound would be for example gunfire we would want it to false so it starts over with every bullet.

###Updating

`jop::SoundEffect` updates its position automatically straight from `jop::Object`'s position. But in special cases it can be updated manually without problems straight from reference. Speed of sound once enabled calculates and updates also automatically and is awaken in `jop::SoundEffect`'s own update.

###Speed of Sound

Constructs as follows time=distance/(343.f*Global*Personal)  
- Time is how much time takes from call `play()` method to the sound actually play.  
- Distance is calculated from origin sound's object's position and camera position.  
- 343 meters per seconds is basic speed of sound in clear air in density of 1.2041 kg/m³.  
- Global is determined by `setGlobalSpeedOfSound()` and it can manipulate base speed into slower or faster.  
- Personal is determined by `setPersonalSpeed()`and it can manipulate speed only for its owner component.  

As speed of sound is multiplied with variables it will drastically change with small values. It has been declined to go zero or smaller for it makes no sense to have sound that stays still or travels negatively.

Whole process of managing actual calculation is automatic and protected from direct manipulation.
As it is calculation process will run only once and it will not correct time taken for sound to be heard from camera's position so one moving fast will hear sound same time as one that is still if distance for both is same.