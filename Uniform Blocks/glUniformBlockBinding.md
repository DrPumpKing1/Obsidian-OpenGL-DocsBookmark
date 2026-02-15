assign a binding point to an active uniform block
```c 
void glUniformBlockBinding(GLuint program, GLuint uniformBlockIndex, GLuint uniformBlockBinding);
```
program -> specifies the name of a program object containing the active uniform block whose binding to assign
uniformBlockIndex -> specifies the index of the active uniform block within  program whose binding to assign
uniformBlockBinding -> specifies the binding point to which to bind the uniform block with index uniformBlockIndex within program
If successful, specifies that program will use the data store of the buffer object bound to the binding point uniformBlockBinding to extract the values  of the uniforms in the uniform block identified by uniformBlockIndex