Joints are a more advanced feature mainly used to build systems where rigidbodies interact with each other. For example: hydraulic press, pulley, car wheels. These are sometimes called constraints in other development tools.  

## Usage  

### Creation  
Creating a Joint is done by calling `link` from a rigidbody. 
* This calling body should generally be the heavier, larger or completely static body. This is designated as the `bodyA`.  
* Creating a joint places information of itself to both bodies, so that it can be destroyed by calling it from either body.  

Template argument:  
* Joint-to-be-created, e.g. `jop::RopeJoint2D`  
* ID for special tracking, unsigned integer. Zero by default.

Regular arguments:  
* The second rigidbody to attach the joint to. This is designated as `bodyB`.
* Boolean whether the linked bodies should collide with each other.  
* Rest of the arguments are specific to each joint.

Each joint has specific functions to retrieve and apply new values to the most crucial areas of the joint. Set-functions return reference to themselves, so they can be chained together.  

Note:  
At least one of the rigidbodies being linked must be a dynamic body.  
Some joints take in quaternions. `glm::eulerAngles`-functions can be used to convert these to-and-from radians.  

### Destruction  
Breaking a joint is done by calling `breakJoint` from a rigidbody which has a joint connected to it.
* Breaking a joint does not destroy any bodies connected to it.  
* Breaking a joint removes it automatically from both bodies it is connected to.

Template argument:  
* Joint-to-be-destroyed, e.g. `jop::WeldJoint`  
* ID for special tracking, unsigned integer. Zero by default.  

## Joints  
There are many pre-made Joints which can be used in several ways to achieve different results. Keep in mind that a single rigidbody can have several joints connected to it. Don't be afraid to experiment with different combinations!

* [GearJoint](https://github.com/Jopnal/Jopnal/wiki/GearJoint)
* [PistonJoint](https://github.com/Jopnal/Jopnal/wiki/PistonJoint)
* [PulleyJoint](https://github.com/Jopnal/Jopnal/wiki/PulleyJoint)
* [RopeJoint](https://github.com/Jopnal/Jopnal/wiki/RopeJoint)
* [RotationJoint](https://github.com/Jopnal/Jopnal/wiki/RotationJoint)
* [WeldJoint](https://github.com/Jopnal/Jopnal/wiki/WeldJoint)
* [WheelJoint](https://github.com/Jopnal/Jopnal/wiki/WheelJoint)

## Examples  

```C++
// Calling link from the first rigidbody.
// Creating a RopeJoint.
// Passing the second rigidbody in as the first argument.
// Should the linked bodies collide with each other.
// Other arguments as listed in the joint's constructor.
auto& craneChain = findChild("crane").getComponent<jop::RigidBody>()->link<jop::RopeJoint>(*findChild("chain")->getComponent<jop::RigidBody>(), false);
```  

```C++  
// Calling joint functions
findChild("cylinder1")->createComponent<jop::RigidBody2D>(getWorld<2>(), info2)
    .link<jop::RotationJoint2D>(starReady, true)
    .enableMotor(true)
    .setMotorForces(2.f, 500.f);

```

```C++
//WRECKING BALL DEMO

//Creates a wall of boxes and smashes it with a freely-moving wrecking ball

//Floor
{
    std::vector<glm::vec3> floor =
    {
        glm::vec3(90.f, 0.f, 90.f),
        glm::vec3(90.f, 0.f, -90.f),
        glm::vec3(-90.f, 0.f, 90.f),
        glm::vec3(-90.f, 0.f, -90.f),
        glm::vec3(-90.f, 0.f, 90.f),
        glm::vec3(90.f, 0.f, -90.f)
    };

    jop::RigidBody::ConstructInfo groundInfo(jop::ResourceManager::getNamed<jop::TerrainShape>("ground", floor));
    createChild("ground")->createComponent<jop::RigidBody>(getWorld<3>(), groundInfo);
}

//Wall
{
    auto& house = createChild("house");
    float h_box = 1.f;

    jop::RigidBody::ConstructInfo boxInfo(jop::ResourceManager::getNamed<jop::BoxShape>("box", h_box * 2.f), jop::RigidBody::Type::Dynamic, 5.f);
    boxInfo.restitution = 0.f;

    int base = 10;
    for (int i = 0; i < base; ++i)
    {
        for (int j = 0; j < base; ++j)
        {
            auto& s = house->createChild("");
            s->setPosition((float(i - base)) + (h_box * i), (float(j)) + (h_box * i), 0.f);
            s->createComponent<jop::RigidBody>(getWorld<3>(), boxInfo);
        }
    }

    {
        jop::RigidBody::ConstructInfo wallInfo(jop::ResourceManager::getNamed<jop::BoxShape>("stWall", glm::vec3(1.f, 25.f, 3.f)), jop::RigidBody::Type::Static);
        auto lWall = house->createChild("lWall");
        auto rWall = house->createChild("rWall");

        lWall->setPosition(-base - h_box, 12.f, 0.f);
        lWall->createComponent<jop::RigidBody>(getWorld<3>(), wallInfo);

        rWall->setPosition(base + h_box, 12.f, 0.f);
        rWall->createComponent<jop::RigidBody>(getWorld<3>(), wallInfo);
    }
}

//Wrecking ball
{
    jop::RigidBody::ConstructInfo craneInfo(jop::ResourceManager::getNamed<jop::BoxShape>("crane", glm::vec3(1.f, 1.f, 1.f)), jop::RigidBody::Type::Static);
    auto crane = createChild("crane");
    crane->setPosition(0.f, 60.f, 0.f);
    crane->createComponent<jop::RigidBody>(getWorld<3>(), craneInfo);


    jop::RigidBody::ConstructInfo chainInfo(jop::ResourceManager::getNamed<jop::BoxShape>("chain", glm::vec3(1.f, 1.f, 3.f)), jop::RigidBody::Type::Dynamic, 80.f);
    for (int i = 0; i < 10; ++i)
    {
        auto& c = crane->createChild("");
        c->setPosition(0.f, 0.f, 4.f + (4.f * (float)i));
        c->createComponent<jop::RigidBody>(getWorld<3>(), chainInfo);
    }

    unsigned int craneSize = crane->getChildren().size();
    for (int i = 0; i < craneSize - 1; ++i)
    {
        auto* cLink = crane->getChildren()[i].getComponent<jop::RigidBody>();
        auto* nLink = crane->getChildren()[i + 1].getComponent<jop::RigidBody>();

        cLink->link<jop::RopeJoint>(*nLink, false);
    }

    {
        jop::RigidBody::ConstructInfo wrballInfo(jop::ResourceManager::getNamed<jop::SphereShape>("wrball", glm::pi<float>() * 1.5f), jop::RigidBody::Type::Dynamic, 160.f);
        auto wrBall = createChild("wrBall");
        wrBall->setPosition(0.f, 60.f, 10.f + (4.f * (float)crane->getChildren().size()));
        wrBall->createComponent<jop::RigidBody>(getWorld<3>(), wrballInfo);

        crane->getComponent<jop::RigidBody>()->link<jop::RopeJoint>(*crane->getChildren().begin()->getComponent<jop::RigidBody>(), false);

        crane->getChildren().back().getComponent<jop::RigidBody>()->link<jop::RopeJoint>(*wrBall->getComponent<jop::RigidBody>(), false);
    }
}
```