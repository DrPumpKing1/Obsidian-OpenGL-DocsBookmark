creates a shader object
```c
GLuint glCreateShader(GLenum shaderType);
```
shaderType -> specifies the type of shader to be created. Must be one of: **GL_COMPUTE_SHADER**, **GL_VERTEX_SHADER**, **GL_TESS_CONTROL_SHADER**, **GL_TESS_EVALUATION_SHADER**, **GL_GEOMETRY_SHADER**, **GL_FRAGMENT_SHADER**
creates an empty shader object and returns a non-zero value by which it can be referenced