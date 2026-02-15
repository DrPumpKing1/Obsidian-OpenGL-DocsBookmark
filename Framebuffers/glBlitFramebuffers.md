copy a block or pixels from one framebuffer object to another
```c
void glBlitFramebuffer(GLint srcX0, GLint srcY0, GLint srcX1, GLint srcY1, GLint dstX0, GLint dstY0, GLint dstX1, GLint dstY1, GLbitfield mask, GLenum filter);

void glBlitNamedFramebuffer(GLuint readFramebuffer, GLuint drawFramebuffer, GLint srcX0, GLint srcY0, GLint srcX1, GLint srcY1, GLint dstX0, GLint dstY0, GLint dstX1, GLint dstY1, GLbitfield mask, GLenum filter);
```
readFramebuffer -> specifies the name of the source framebuffer object for glBlitNamedFramebuffer
drawFramebuffer -> specifies the name of the destination framebuffer object for glBlitNamedFramebuffer
srcX0, srcY0, srcX1, srcY1 -> specify the bounds of the source rectangle within the read buffer of the read framebuffer
dstX0, dstY0, dstX1, dstY1 -> specify the bounds of the destination rectangle within the write buffer of the write framebuffer
mask -> the bitwise OR of the flags indicating which buffers are to be copied. The allowed flags are **GL_COLOR_BUFFER_BIT**, **GL_DEPTH_BUFFER_BIT** and **GL_STENCIL_BUFFER_BIT**.
filter -> specifies the interpolation to be applied if the image is stretched. Must be **GL_NEAREST** or **GL_LINEAR**.
transfer a rectangle of pixel values from one region of a read framebuffer to another region of a draw framebuffer