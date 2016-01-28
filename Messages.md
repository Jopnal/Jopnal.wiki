Messages are a robust system meant for communication between different engine and game systems.

### Description
A message takes the form of a string, coupled with a void*. The string is meant to contain the information needed to process and respond to the message, while the pointer part is primarily meant to write return data to or pass extra data not feasible to be sent in string form.

Methods for receiving messages are present in `Engine`, `Scene`, `Subsystem`, `Object `and `Component`. The `sendMessage` method in `Engine` and `Object` don't allow custom response logic to be added, as these classes are non-polymorphic.

You can call the `sendMessage` method on any of the mentioned systems, and it will forward the message to all the underlying systems. Alternatively, you can call `jop::broadcast` to relay a message to the whole system.

### Message format
- A typical message might have the following format:
  - `"setActive (1) where(id contains static_)"`
  - Basically: `"command (argument1, argument2, ...) extra(directives)"`
- Filter bit
  - You can include a filter in the beginning of the message to determine where it should be forwarded to.
  - The filter bit takes form in a pair of square brackets with the filtering symbols inside. (Example: `"[SuSc]"`)
  - You can leave out the filter if you want the message to be forwarded everywhere.
  - The following filtering symbols are available:
    - Subsystem (`"Su"`)
    - Scene (`"Sc"`).
  - The filter has to appear in the **very beginning** of the message, otherwise it will be disregarded or worse, it may produce errors.

### Message result
WIP

### Message utilities
There's a class called `MessageUtil`, which contains some useful functions for handling messages. See the [reference](http://drjonki.github.io/Jopnal/Doxygen/classjop_1_1_message_util.html) for details.