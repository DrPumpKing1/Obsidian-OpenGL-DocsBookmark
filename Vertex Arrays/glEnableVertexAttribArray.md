enable or disable a generic vertex attribute array
```c
void glEnableVertexAttribArray(GLuint index);
void glDisableVertexAttribArray(GLuint index);
void glEnableVertexArrayAttrib(GLuint vaobj, GLuint index);
void glDisableVertexArrayAttrib(GLuint vaobj, GLuint index);
```
vaobj -> specifies the name of the vertex array object for glDisableVertexArrayAttrib and glEnableVertexArrayAttrib functions
index -> specifies the index of the generic vertex attribute to be enabled or disabled
enable or disable the generic vertex attribute array specified by index