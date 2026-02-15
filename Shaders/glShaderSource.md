replaces the source code in a shader object
```c
void glShaderSource(GLuint shader, GLsizei count, const GLchar **string, const GLint *length);
```
shader -> specifies the handle of the shader object whose source code is to be replaced
count -> specifies the number of elements in the string and length arrays
string -> specifies an array of pointers to strings containing the source code to be loaded into the shader
length -> specifies an array of string lengths
sets the source code in shader to the source code in the array of strings specified in strings