specify the equation used for both the RGB blend equation and the Alpha blend equation
```c
void glBlendEquation(GLenum mode);
void glBlendEquationi(GLint buf, GLenum mode);
```
buf -> for glBlendEquationi, specifies the index of the draw buffer for which to set the blend function
mode -> specifies how source and destination colors are combined. It must be **GL_FUNC_ADD**, **GL_FUNC_SUBTRACT**, **GL_FUNC_REVERSE_SUBTRACT**, **GL_MIN**, **GL_MAX**.