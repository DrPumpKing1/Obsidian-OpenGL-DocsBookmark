 establish data storage, format and dimensions of a renderbuffer object's image
 ```c
void glRenderbufferStorage(GLenum target, GLenum internalformat, GLsizei width, GLsizei height);
void glNamedRenderbufferStorage(GLuint renderbuffer, GLenum internalformat, GLsizei width, GLsizei height);
 ```
 target -> specifies a binding target of the allocation for glRenderbufferStorages function. Must be **GL_RENDERBUFFER**
 renderbuffer -> specifies the name of the renderbuffer object for glNamedRenderbufferStorage function
 internalformat -> specifies the internal format to use for the renderbuffer object's image.
 width -> specifies the width of the renderbuffer, in pixels
 height -> specifies the height of the renderbuffer, in pixels