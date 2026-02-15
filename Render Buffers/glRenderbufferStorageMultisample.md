establish data storage, format, dimensions and sample count of a renderbuffer object's image
```c
void glRenderbufferStorageMultisample(GLenum target, GLsizei samples, GLenum internalformat, GLsizei width, GLsizei height);
```
 target -> specifies a binding target of the allocation and must be **GL_RENDERBUFFER**
 samples -> specifies the number of samples to be used for the renderbuffer object's storage
 internalformat -> specifies the internal format to use for the renderbuffer object's image.
 width -> specifies the width of the renderbuffer, in pixels
 height -> specifies the height of the renderbuffer, in pixels
 establishes the data storage, format, dimensions and number of samples of a renderbuffer object's image