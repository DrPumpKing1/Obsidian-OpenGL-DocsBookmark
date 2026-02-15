bind a range within a buffer object to an indexed buffer target
```c
void glBindBufferRange(GLenum target, GLuint index, GLuint buffer, GLintptr offset, GLsizeiptr size);
```
target -> specify the target of the bind operation. target must be one of **GL_ATOMIC_COUNTER_BUFFER**, **GL_TRANSFORM_FEEDBACK_BUFFER**, ***GL_UNIFORM_BUFFER*** or **GL_SHADER_STORAGE_BUFFER**
index -> specify the index of the binding point within the array specified by target
buffer -> the name of a buffer object to bind to the specified binding point
offset -> the starting offset in basic machine units into the buffer object buffer
size -> the amount of data in machine units that can be read from the buffer object while used as an indexed target
binds a range the buffer object buffer represented by offset and size to the binding point at index of the array of targets specified by target