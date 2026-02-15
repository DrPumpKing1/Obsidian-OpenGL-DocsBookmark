retrieve the index of a named uniform block
```c
GLuint glGetUniformBlockIndex(GLuint program, const GLchar *uniformBlockName);
```
program -> specifies the name of a program containing the uniform block
uniformBlockName -> specifies the address to an array of characters containing the name of the uniform block whose index to retrieve
retrieves the uniform block index for the uniform block named uniformBlockName of program