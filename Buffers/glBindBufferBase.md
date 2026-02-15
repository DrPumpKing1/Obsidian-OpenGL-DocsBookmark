bind a buffer object to an indexed buffer target
```c
void glBindBufferBase(GLenum target, GLuint index, GLuint buffer);
```
target -> specify the target of the bind operation. target must be one of **GL_ATOMIC_COUNTER_BUFFER**, **GL_TRANSFORM_FEEDBACK_BUFFER**, ***GL_UNIFORM_BUFFER*** or **GL_SHADER_STORAGE_BUFFER**
index -> specify the index of the binding point within the array specified by target
buffer -> the name of a buffer object to bind to the specified binding point
binds the buffer object buffer to the binding point at index index of the array of targets specified by target