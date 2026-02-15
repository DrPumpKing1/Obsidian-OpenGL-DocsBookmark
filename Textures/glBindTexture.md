bind a named texture to a texturing target
```c
void glBindTexture(GLenum target, GLuint texture);
```
target -> specifies the target to which the texture is bound. Must be one of **GL_TEXTURE_1D**, **GL_TEXTURE_2D**, **GL_TEXTURE_3D**, **GL_TEXTURE_1D_ARRAY**, **GL_TEXTURE_2D_ARRAY**, **GL_TEXTURE_RECTANGLE**, **GL_TEXTURE_CUBE_MAP**, **GL_TEXTURE_CUBE_MAP_ARRAY**, **GL_TEXTURE_BUFFER**, **GL_TEXTURE_2D_MULTISAMPLE** or **GL_TEXTURE_2D_MULTISAMPLE_ARRAY**
texute -> specifies the name of a texture
lets you create or use a named texture