Sky boxes can be used to fake an environment which doesn't follow any camera's transformation, thus creating the illusion of a really expansive surrounding world.

### Usage
To use a sky box, all you need to do is to create an object & create a `SkyBox` component. It will be drawn automatically by all cameras that have the appropriate mask bits set.

A sky box requires a complete cube map to work. To set one, you may call 'setMap'.