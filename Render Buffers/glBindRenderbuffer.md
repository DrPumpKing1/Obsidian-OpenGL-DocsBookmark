bind a renderbuffer to a renderbuffer target
```c
void glBindRenderbuffer(GLenum target, GLuint renderbuffer);
```
target -> specifies the renderbuffer target of the binding operation. target must be **GL_RENDERBUFFER**.
renderbuffer -> specifies the name of the renderbuffer object to bind
binds the renderbuffer object with name renderbuffer to the renderbuffer target specified by target