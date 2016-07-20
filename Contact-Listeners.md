`Contact listener` is a base class which you can use when you want to have some specific behaviour when objects collide between each other. In this tutorial you will learn how to create and use your own contact listeners.

* Each collider can have multiple different contact listeners, but a single instance of a contact listener can only be registered for a single collider. When registering a listener that is already registered for some collider to another collider the listener will be unregistered from the previous collider. See [RigidBody](https://github.com/Jopnal/Jopnal/wiki/Rigid-Body) for reference.

* Contact listeners can be used as triggers for example when object A collides with object B do X. In layman's terms if a player (object A) collides with a trap (object B) then player takes damage (X).

## Usage
1. Define a new class to be your contact listener. Derive from `jop::ContactListener` or `jop::ContactListener2D`
2. Provide your functionality by overriding the virtual functions.
3. Create an instance of your contact listener
4. Register your listener for a collider

## Creating a contact listener
**NOTE:** There are different implementations for 3D and 2D Contact listeners. The only difference being Overlap methods that are only supported for 3D listeners. Also when creating a 2D contact listener you need to use the 2D suffix correctly (ContactListener2D, Collider2D, ContactInfo2D).
```C++
class MyContactListener : public jop::ContactListener
{
    // The arguments here are:
    // A Collider that your collider (which has this listener registered) is colliding with
    // ContactInfo containing the position and normal vectors of the contact
    virtual void beginContact(jop::Collider& col, jop::ContactInfo& ci) override
    {
        // This is where you can specify your special behaviour when contact begins
        // For example:
        std::string otherName = col.getObject()->getID();
        if(otherName == "trap")
        {
             // player.takeDamage();
        }
    }
    virtual void endContact(jop::Collider& col) override
    {
        // Specify behaviour for when contact ends
    }

    // Overlapping is only supported in 3D Contact listeners
    // Overlap is called when the AABB's are overlapping
    virtual void beginOverlap(jop::Collider& col) override
    {
        // Specify behaviour
    }

    virtual void endOverlap(jop::Collider& col) override
    {
        // Specify behaviour
    }
}
```

### Registering a Contact Listener
After you have created your contact listener in order to use it you have to register it for a collider.
```C++
// Create an instance of your listener
MyContactListener myListener;
// RigidBody derives from Collider so we can call colliders registerListener method like this
myObject->getComponent<jop::RigidBody>()->registerListener(myListener);
```