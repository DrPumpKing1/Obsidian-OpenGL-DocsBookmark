creates and initializes a buffers object's data store
```c
void glBufferData(GLenum target, GLsizeiptr size, const void *data, GLenum usage);

void glNamedBufferData(GLuint buffer, GLsizeiptr size, const void *data, GLenum usage);
```

target -> specifies the target to which the buffer object is bound for glBufferData
buffer -> specifies the name of the buffer object for glNamedBufferData
size -> specifies the size in bytes of the buffer object's new data store
data -> specifies a pointer to data that will be copied into the data store for initialization, or NULL if not data is to be copied
usage -> specifies the expected usage pattern of the data store. The symbolic constant must be **GL_STREAM_DRAW**,  **GL_STREAM_READ**, **GL_STREAM_COPY**, **GL_STATIC_DRAW**, **GL_STATIC_READ**, **GL_STATIC_COPY**, **GL_DYNAMIC_DRAW**, **GL_DYNAMIC_READ** or **GL_DYNAMIC_COPY**
create a new data store for a buffer object.

The frequency of access may be one of these:
**STREAM** -> The data store contents will be modified once and used at most a few times.
**STATIC** -> The data store contents will be modified once and used many times.
**DYNAMIC** -> The data store contents will be modified repeatedly and used many times.

The nature of access may be one of these:
**DRAW** -> The data store contents are modified by the application, and used as the source for GL drawing and image specification commands.
**READ** -> The data store contents are modified by reading data from the GL, and used to return that data when queried by the application.
**COPY** -> The data store contents are modified by reading data from the GL, and used as the source for GL drawing and image specification commands.