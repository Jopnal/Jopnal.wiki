ModelLoader is an integral component when you seek to load a model and translate it to Jopnal's parent-child structure. ModelLoader requires Jopmodel (".jop") file(s) in the project's "Resources"-directory. See [here](https://github.com/Jopnal/Jopmodel/wiki) for more information on creating these files.

### Usage  
Loading models in to the scene is with a template argument for `createComponent` function and calling its `load` function. Directory structure can be used in the load function.  
Example: `object->createComponent<jop::ModelLoader>().load("models/model1.jop")`  
