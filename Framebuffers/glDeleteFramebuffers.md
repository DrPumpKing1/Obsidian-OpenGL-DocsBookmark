delete framebuffer objects
```c
void glDeleteFramebuffers(GLsizei n, GLuint *framebuffers);
```
n -> specifies the number of framebuffer objects to be deleted
framebuffers -> a pointer to an array containing n framebuffer objects to be deleted
deletes the n framebuffer objects whose names are stored in the array addressed by framebuffers