The sound buffer is class for loading audio files into memory for further usage. It associates with class `jop::SoundEffect`.

###Basic usage

A `````````jop::SoundBuffer````````` instance is created by `````````jop::ResourceManager`````````. It is mould for saving audio as char* array data into memory. It is supposed to be used through `````````jop::ResourceManager````````` and this is done automatically with `jop::SoundEffect`. There should be no reason for developer to use this class directly. 

`````````jop::SoundBuffer````````` holds only load method and memory reserve for data. It is friend class for `jop::SoundEffect`.

Error is given if there is problem in loading data from file. Duplicating same buffer should not be possible.
`jop::SoundEffect` relies into this class and as such `````````jop::SoundBuffer````````` instance should not be deleted from memory before `jop::SoundEffect` instances that use its content.

For further manipulation check `````````jop::ResourceManager`````````'s [**resource managing tutorial**](https://github.com/DrJonki/Jopnal/wiki/Resource-Manager#checking-the-existence-of-a-resource).