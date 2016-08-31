ModelLoader is an integral component when you seek to load a model and translate it to Jopnal's parent-child structure. ModelLoader requires [Jopmodel](https://github.com/Jopnal/Jopmodel/wiki) files (".jopm") in the project's "Resources"-directory.

### Usage  
Loading models in to the scene is simply done with a template argument for `createComponent` function and calling its `load` function. Directory structure can be used in the load function. Only one model file can be loaded per load call.  
Example: `object->createComponent<jop::ModelLoader>().load("models/model1.jop")`