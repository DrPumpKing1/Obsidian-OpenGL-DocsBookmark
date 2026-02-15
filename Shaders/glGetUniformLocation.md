```c
GLint glGetUniformLocation(GLuint program, const GLchar *name);
```
program -> specifies the program object to be queried
name -> points to a null terminated string containing the name of the uniform variable whose location is to be queried.
returns an integer that represents the location of a specific uniform variable within a program object