delete vertex array object
```c
void glDeleteVertexArrays(GLsizei n, GLuint *arrays);
```
n -> specifies the number of vertex array objects to be deleted
arrays -> specifies the address of an array containing the n names of the objects to be deleted
deletes n vertex array objects whose names are stored in the array addressed by arrays.