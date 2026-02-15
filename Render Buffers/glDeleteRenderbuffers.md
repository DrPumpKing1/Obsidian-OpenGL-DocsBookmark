delete renderbuffer objects
```c
void glDeleteRenderbuffers(GLsizei n, GLuint *renderbuffers);
```
n -> specifies the number of renderbuffer objects to be deleted
renderbuffers -> a pointer to an array containing n renderbuffer objects to be deleted
deletes the n renderbuffer objects whose names are stored in the array addressed by renderbuffers