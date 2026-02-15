attach a level of a texture object as a logical buffer of a framebuffer object
```c
void glFramebufferTexture(GLenum target, GLenum attachment, GLuint texture, GLint level);
void glFramebufferTexture1D(GLenum target, GLenum attachment, GLenum textarget, GLuint texture, GLint level);
void glFramebufferTexture2D(GLenum target, GLenum attachment, GLenum textarget, GLuint texture, GLint level);
void glFramebufferTexture3D(GLenum target, GLenum attachment, GLenum textarget, GLuint texture, GLint level, GLint layer);
void glNamedFramebufferTexture(GLuint framebuffer, GLenum attachment, GLuint texture, GLint level);
```
target -> specifies the target to which the framebuffer is bound for all commands except glNamedFramebufferTexture
framebuffer -> specifies the name of the framebuffer object for glNamedFramebufferTexture.
attachment -> specifies the attachment point of the framebuffer
textarget -> for glFramebufferTexture1D, glFramebufferTexture2D and glFramebufferTexture3D, specifies what type of texture is expected in the texture parameter, or for cube map textures, which face is to be attached
texture -> specifies the name of an existing texture object to attach
level -> specifies the mipmap level of the texture object to attach
layer -> specifies the layer of a 2-dimensional image within a 3-dimensional texture
Texturing allows elements of an image array to be read by shaders

attachment specifies the logical attachment of the framebuffer and must be **GL_COLOR_ATTACHMENTi**,  **GL_DEPTH_ATTACHMENT**, **GL_STENCIL_ATTACHMENT** or **GL_DEPTH_STENCIL_ATTACHMENT**. i in **GL_COLOR_ATTACHMENTi** may range from zero to the value of **GL_MAX_COLOR_ATTACHMENTS** minus one. Attaching a level of a texture to **GL_DEPTH_STENCIL_ATTACHMENT** is equivalent to attaching that level to both the **GL_DEPTH_ATTACHMENT** and the **GL_STENCIL_ATTACHMENT** attachment points simultaneously