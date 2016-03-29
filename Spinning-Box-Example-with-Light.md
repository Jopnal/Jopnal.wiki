This example is a continuation to the [previous example](https://github.com/DrJonki/Jopnal/wiki/Spinning-Box-Example). The parts which are the same won't be commented here.

```C++
#include <Jopnal/Jopnal.hpp>

class MyScene : public jop::Scene
{
private:

    jop::WeakReference<jop::Object> m_object;

public:
    
    MyScene()
      : jop::Scene ("MyScene"),
        m_object   ()
    {
        createChild("cam")->createComponent<jop::Camera>(getRenderer(), jop::Camera::Projection::Perspective);

        m_object = createChild("box");
        m_object->createComponent<jop::GenericDrawable>(getRenderer());
        m_object->setPosition(0.f, 0.f, -2.5f);
    }

    void preUpdate(const float deltaTime) override
    {
        m_object->rotate(0.5f * deltaTime, 1.f * deltaTime, 0.f);
    }
};

int main(int argc, char* argv[])
{
    JOP_ENGINE_INIT("MyProject", argc, argv);
    
    jop::Engine::createScene<MyScene>();

    return JOP_MAIN_LOOP;
}
```