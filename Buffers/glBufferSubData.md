updates a subset of a buffer object's data store
```c
void glBufferSubData(GLenum target, GLintptr offset, GLsizeiptr size, const void *data);

void glNamedBufferSubData(GLuint buffer, GLintptr offset, GLsizeiptr size, const void *data);
```
target -> specifies the target to which the buffer object is bound for glBufferSubData
buffer -> specifies the name of the buffer object for glNamedBufferSubData
offset -> specifies the offset into the buffer object's data store where data replacement will begin, measured in bytes
size -> specifies the size in bytes of the data store region being replaced
data -> specifies a pointer to the new data that will be copied into the data store
redefine some or all of the data store for the specified buffer object.