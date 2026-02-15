bind a framebuffer to a framebuffer target
```c
void glBindFramebuffer(GLenum target, GLuint framebuffer);
```
target -> specifies the framebuffer target of the binding operation. Must be one of **GL_DRAW_FRAMEBUFFER**, **GL_READ_FRAMEBUFFER**, **GL_FRAMEBUFFER**
binds the framebuffer object with name framebuffer to the framebuffer target specified by target