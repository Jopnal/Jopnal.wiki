The shader assembler is used to provide shaders for any combination of material attributes.

### Usage
When you call `setModel` from a drawable, by default the correct shader is fetched automatically. If, however, you need to apply the shader separately for any reason, you can use `ShaderAssembler`'s static function `getShader`, passing in the material attributes.

The shader assembler can only be used to fetch shaders which are assembled using the default über shader.

### Overriding the default über shader
Although you rarely need to, it is possible to override the provided shader sources:
```C++
jop::ShaderAssembler::setSource(jop::Shader::Type::Vertex, "#version 330 core ...");
```