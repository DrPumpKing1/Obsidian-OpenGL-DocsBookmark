attach a renderbuffer as a logical buffer of a framebuffer object
```c
void glFramebufferRenderbuffer(GLenum target, GLenum attachment, GLenum renderbuffertarget, GLuint renderbuffer);
void glNamedFramebufferRenderbuffer(GLuint framebuffer, GLenum attachment, GLenum renderbuffertarget, GLuint renderbuffer);
```
target -> specifies the target to which the framebuffer is bound for glFramebufferRenderbuffers
framebuffer -> specifies the name of the framebuffer object for glNamedFramebufferRenderbuffer
attachment -> specifies the attachment point of the framebuffer
renderbuffertarget -> specifies the renderbuffer target. Must be **GL_RENDERBUFFER**.
renderbuffer -> specifies the name of an existing renderbuffer object of type renderbuffertarget to attach.
attaches a renderbuffer as one of the logical buffers of the specified framebuffer object