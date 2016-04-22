Messages are a robust system meant for communication between different engine and game systems.

### Description
A message takes the form of a string, coupled with a return value wrapper. The string is meant to contain the information needed to process and respond to the message, while the data part is meant to write return data to. The wrapper can be empty if you don't need a return value.

Methods for receiving messages are present in `Engine`, `Scene`, `Subsystem`, `Object `and `Component`. The `sendMessage` method in `Engine` and `Object` don't allow custom response logic to be added, as these classes are non-polymorphic.

You can call the `sendMessage` method on any of the mentioned systems, and it will forward the message to all the underlying systems. Alternatively, you can call `jop::broadcast` to relay a message to the whole system.

**Please note:** While the message system can be quite useful in many situations, overworking it may have a negative performance impact. Whenever possible, you should opt for storing references to objects you need to send messages to so you can call their functions directly.

### Message format
- A typical message might have the following format:
  - `"setActive 1"`
  - This message, sent via `jop::broadcast`, would call `setActive(true)` on all class instances that have this function registered.
- Filter bit
  - You can include a filter in the beginning of the message to determine where it should be forwarded to.
  - The filter bit takes form in a pair of square brackets with the filtering symbols inside. (Example: `"[SuSc]"`)
  - You can leave out the filter if you want the message to be forwarded everywhere.
  - The following filtering symbols are available:
    - Engine (`"En"`)
    - Subsystem (`"Su"`)
    - Shared scene (`"Sh"`)
    - Scene (`"Sc"`)
    - Object (`"Ob"`)
    - Component (`"Co"`)
  - You can also filter by id (present in all the mentioned systems except `Engine`). To utilize this feature, in the filter field, type either:
    - `=yourID` (the ID matches `yourID` exactly)
    - `*yourID` (the ID contains `yourID`)
  - There's also the function to differentiate between built-in engine commands and overridden functions.
    - `-c` (Command), message will be forwarded to commands only
    - `-m` (Message), message will be forwarded to virtual `sendMessageImpl` calls only
    - You must not use both of these. If you want to forward the message both directions, leave this bit out of the filter
  - Filtering by tags is also supported. For tag filtering you'll use the "<>" or "()" brackets inside the filter field. Multiple tags are separated with a comma (,).
    - `<>` (Object must have all the specified tags)
    - `()` (Object must have any of the specified tags)
  - The filter has to appear in the **very beginning** of the message, otherwise it will be disregarded or worse, it may produce errors.
  - **Warning!**
    - The message class assumes certain order when parsing a filter field. This order must be followed in order to forward the message only to the right places.
    - Correct order example: `"[SuObCo-m*static_(tag,tag2)]"`

- Note that every command and filter string is handled in a **case-sensitive** context!

### Message result
From a `receiveMessageImpl` you override, you may return either `jop::Message::Result::Continue` or `jop::Message::Result::Escape`. The former means that after the call, the message will still be forwarded to the remaining destinations. Returning the latter causes the whole message chain to return and not forward it anywhere else.

### Message class
Whenever you pass a message in `string + jop::Any` form it will get converted into a `Message` class instance. This class will handle separating the filter, command and arguments from the string to make the system more efficient and streamlined. Any `sendMessageImpl` functions you override will have as an argument a reference to an instance of this class. Refer to the documentation on how to utilize this class.

### Example messages
- `removeComponent Camera` removes all components named "Camera" from every object.
- `[Ob] setRotation 10 10 0` sets the rotation of all objects to [10, 10, 0].
- `[Ob*patt] move 1 0.5 0.001` moves all the objects with "patt" in their ids.
- `[En] exit` exits the engine.

### Binding functions to messages
See the [command tutorial](https://github.com/DrJonki/Jopnal/wiki/Commands).

### Future improvements
As of now, the system is quite limited on how commands can be handled.
These are the improvements that **might** be included in the message system down the line.
- Nested commands (For example: `setActive (getChild wasd(isActive))`)
- Tokens in place of arguments to replace with the current object's id or some other attribute of the object that went through the filter (For example: `[Sc*objTag] cloneObject *id`)
`)