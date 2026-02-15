set texture parameters
```c
void glTexParameterf(GLenum target, GLenum pname, GLfloat param)
void glTexParameteri(GLenum target, GLenum pname, GLint param)
void glTextureParameterf(GLuint texture, GLenum pname, GLfloat param)
void glTextureParameteri(GLuint texture, GLenum pname, GLint param)
void glTexParameterfv(GLenum target, GLenum pname, GLfloat *params)
void glTexParameteriv(GLenum target, GLenum pname, GLint *params)
void glTexParameterIiv(GLenum target, GLenum pname, GLint *params)
void glTexParameterIuiv(GLenum target, GLenum pname, GLuint *params)
void glTextureParameterfv(GLuint texture, GLenum pname, GLfloat *params)
void glTextureParameteriv(GLuint texture, GLenum pname, GLint *params)
void glTextureParameterIiv(GLuint texture, GLenum pname, GLint *params)
void glTextureParameterIuiv(GLuint texture, GLenum pname, GLuint *params)
```
target -> specifies the target to which the texture is bound for glTexParameter functions. Must be **GL_TEXTURE_2D**, **GL_PROXY_TEXTURE_2D**, **GL_TEXTURE_1D_ARRAY**, **GL_PROXY_TEXTURE_1D_ARRAY**, **GL_TEXTURE_RECTANGLE**, **GL_PROXY_TEXTURE_RECTANGLE**, **GL_TEXTURE_CUBE_MAP_POSITIVE_X**, **GL_TEXTURE_CUBE_MAP_NEGATIVE_X**, **GL_CUBE_MAP_TEXTURE_POSITIVE_Y**, **GL_TEXTURE_CUBE_MAP_NEGATIVE_Y**, **GL_TEXTURE_CUBE_MAP_POSITIVE_Z**, **GL_TEXTURE_CUBE_MAP_NEGATIVE_Z**, **GL_PROXY_TEXTURE_CUBE_MAP**
texture -> specifies the texture object name for glTextureParameter functions
pname -> specifies the symbolic name of a single-valued texture parameter. pname can be one of the following: **GL_DEPTH_STENCIL_TEXTURE_MODE**, **GL_TEXTURE_BASE_LEVEL**, **GL_TEXTURE_COMPARE_FUNC**, **GL_TEXTURE_COMPARE_MODE**, **GL_TEXTURE_LOD_BIAS**, **GL_TEXTURE_MIN_FILTER**, **GL_TEXTURE_MAG_FILTER**, **GL_TEXTURE_MIN_LOD**, **GL_TEXTURE_MAX_LOD**, **GL_TEXTURE_MAX_LEVEL**, **GL_TEXTURE_SWIZZLE_R**, **GL_TEXTURE_SWIZZLE_G**, **GL_TEXTURE_SWIZZLE_B**, **GL_TEXTURE_SWIZZLE_A**, **GL_TEXTURE_WRAP_S**, **GL_TEXTURE_WRAP_T**, **GL_TEXTURE_WRAP_R**.
For the vector commands (glTexParameter\*v), pname can also be one of **GL_TEXTURE_BORDER_COLOR** or **GL_TEXTURE_SWIZZLE_RGBA**
param -> for the scalar commands, specifies the value of pname
params -> for the vector commands, specifies a pointer to an array where the value or values of pname are stored.
assign the value or values in params to the texture parameter specified in pname