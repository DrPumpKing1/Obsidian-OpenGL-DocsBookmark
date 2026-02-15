copy all or part of the data store of a buffer object to the data store of another buffer object
```c
void glCopyBufferSubData(GLEnum readTarget, GLenum writeTarget, GLintptr readOffset, GLintptr writeOffset, GLsizeiptr size);
void glCopyNamedBufferSubData(GLuint readBuffer, GLuint writeBuffer, GLintptr readOffset, GLintptr writeOffset, GLsizeiptr size);
```
readTarget -> specifies the target to which the source buffer object is bound for glCopyBufferSubData
writeTarget -> specifies the target to which the destination buffer object is bound for glCopyBufferSubData
renderBuffer -> specifies the name of the source buffer object for glCopyNamedBufferSubData
writeBuffer -> specifies the name of the destination buffer object for glCopyNamedBufferSubData
readOffset -> specifies the offset, in basic machine units, within the data store of the source buffer object at which data will be read
writeOffset -> specifies the offset, in basic machine units, within the data store of the destination buffer object at which data will be written
size -> specifies the size, in basic machine units, of the data to be copied from the source buffer object to the destination buffer object
copy part of the data store attached to a source buffer object to the data store attached to a destination buffer object