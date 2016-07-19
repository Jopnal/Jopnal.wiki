Rendering groups and masks are tightly coupled to the core of the rendering system. For very simple projects you probably don't need to care about them, but when it comes to selectively rendering certain objects, they become essential. An example for this would be to separate your game world from your HUD.  

To use said masks and groups, you'll need a basic understanding on how [bit fields](https://en.wikipedia.org/wiki/Bit_field) work.

### Masks
Masks are implemented as bit fields. Each bit represents a render group. Masks have a fixed size of 32 bits, and thus it's possible to have 32 different rendering groups. The default mask value is always 0x00000001, which means that only group 0 will be considered when rendering.

The following systems/classes have render masks that you can set:
- **Renderer:** In this case the mask defines which groups should be rendered at all. Take it as the activity flag for render groups
- **Camera:** The mask defines which objects will be rendered by a camera
- **LightSource**: The mask defines which objects the light should affect
- **EnvironmentRecorder**: The mask defines which objects should be rendered in an environment map

### Groups
Each drawable belongs in a group. The group defines which renderer components will consider it for drawing. For example, if a camera has a rendering mask of 0x00000005 (groups 2 and 3 enabled), and your drawable belongs to group 2, it will be drawn using the camera. If the group would be, for example, 4, the camera will skip drawing the object.

The default group is 0, which corresponds to a mask value 0x00000001. Groups from 0 to 31 are available.