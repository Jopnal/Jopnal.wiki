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


        // Create an object with a directional light component
        auto light = createChild("light");
        light->createComponent<jop::LightSource>(getRenderer(), jop::LightSource::Type::Directional);

        // Move the light to the right and set it to point to the left
        // Notice that the rotation is expected to be in radians
        light->setPosition(5.f, 0.f, 0.f).setRotation(0.f, glm::radians(90.f), 0.f);

        // We must modify our box object's material attributes to make it take the light into account
        auto drawable = m_object->getComponent<jop::GenericDrawable>();
        auto material = drawable->getModel().getMaterial();
        material->setAttributeField(material->getAttributeField() | jop::Material::Attribute::Phong);

        // When the material attributes are changed, the shader must also be updated.
        // Here we use jop::ShaderManager, which you always should when using built-in
        // graphics functionality
        drawable->setShader(jop::ShaderManager::getShader(material->getAttributeField()));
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

### Exercises
- Apply constant rotation to the light source
- Play around with the light's intensity values. Find out how to make a colored light
- Try adding the `Material` attribute into your object's drawable component. Try adjusting the reflection values to make your box look as realistic as possible