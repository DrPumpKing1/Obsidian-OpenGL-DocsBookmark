establishes the data storage, format, dimensions, and number of samples of a multisample texture's image
```c
void glTexImage2DMultisample(GLenum target, GLsizei samples, GLenum internalformat, GLsizei width, GLsizei height, GLboolean fixedsamplelocations);
```
target -> specifies the target of the operation. _`target`_ must be **GL_TEXTURE_2D_MULTISAMPLE** or **GL_PROXY_TEXTURE_2D_MULTISAMPLE**
samples -> the number of samples in the multisample texture's image
internalformat -> the internal format to be used to store the multisample texture's image. internalformat must specify a color-renderable, depth-renderable, or stencil-renderable format
width -> the width of the multisample texture's image, in texels
height -> the height of the multisample texture's image, in texels
fixedsamplelocations -> specifies whether the image will use identical sample locations and the same number of samples for all texels in the image, and the sample locations will not depend on the internal format or size of the image
establishes the data storage, format, dimensions and number of samples of a multisample texture's image