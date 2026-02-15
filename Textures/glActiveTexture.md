select active texture unit
```c
void glActiveTexture(GLenum texture);
```
texture -> specifies which texture unit to make active. The number of texture units is implementation dependent, but must be at least 80. texture must be one of **GL_TEXTUREi** where i ranges from zero to the value of **GL_MAX_COMBINED_TEXTURE_IMAGES_UNITS** minus one. The initial value is **GL_TEXTURE0**
selects which texture unit subsequent texture state calls will affect