The sound buffer is class for loading audio files into memory for further usage. It associates with class `jop::SoundEffect`.

[**Basic usage**](https://github.com/DrJonki/Jopnal/wiki/Sound-Buffer)

A `````````jop::SoundBuffer````````` instance is loaded by `````````jop::ResourceManager`````````. It is mould for saving [SFML's](http://www.sfml-dev.org/index.php) char* array data also named [SoundBuffer](http://www.sfml-dev.org/documentation/2.0/classsf_1_1SoundBuffer.php#details) into memory. It is supposed to be used through `````````jop::ResourceManager````````` and this is done automatically with `jop::SoundEffect`. There should be no reason for developer to use this class directly. 

`````````jop::SoundBuffer````````` holds only load method and memory reserve for data. It is friend class for `jop::SoundEffect`.

Error is given if there is problem in loading data from file. Duplicating same buffer should not be possible. `````````jop::ResourceManager````````` Will create new `````````jop::SoundBuffer````````` instance only if there is not already one in memory with same file parameters.

For further manipulation check `````````jop::ResourceManager`````````'s [**resource managing tutorial**](https://github.com/DrJonki/Jopnal/wiki/Resource-Manager#checking-the-existence-of-a-resource).