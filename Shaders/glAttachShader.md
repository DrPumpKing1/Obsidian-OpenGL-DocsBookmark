attach a shader object to a program object
```c
void glAttachShader(GLuint program, GLuint shader);
```
program -> specifies the program object to which a shader object will be attached
shader -> specifies the shader object that is to be attached
In order to create a complete shader program, there must be a way to specify the list of things that will be linked together. Program objects provide this mechanism. Shaders that are to be linked together in a program object must first be attached to that program object. glAttachShader attaches the shader object specified by shader to the program object specified by program.