On this page you'll find some important notes about Jopnal Engine that you should take into heart before starting development. This page is a constant work-in-progress and it's recommended you check back occasionally for any possible new information.

### Scope & stability
- Jopnal Engine has not been designed to be suitable for big projects out-of-the-box. You'll need to have decent knowledge about game engineering & computer graphics before attempting to create huge open worlds etc.
- As of right now, the engine is in a highly experimental state (particularly true for Android). It has been and is being used successfully to develop simple game projects, but there is still work to be done before we're comfortable calling it stable.

### Internals
- Jopnal Engine uses radians instead of degrees everywhere, **no exceptions**. If you prefer to work with degrees, there are [glm::degrees](http://glm.g-truc.net/0.9.4/api/a00136.html#ga034bdb53d458242c506e4d830c7df3aa) and [glm::radians](http://glm.g-truc.net/0.9.4/api/a00136.html#ga4fb76e28851c9ff6653532566084e091).

### Known issues
- ~~Audio functionality, as of now, is severely limited. Only buffered .wav sounds work reliably. Fixes are in the works.~~
- Shadows & reflections are disabled as of now. They are usable in indev 0.2, should you wish to try them. Will be resolved very soon.

## If developing on Android
- Several graphical features are missing or limited on OpenGL ES. These are for the most part mentioned in the reference.