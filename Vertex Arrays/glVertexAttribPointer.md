define an array of generic vertex attribute data
```c
void glVertexAttribPointer(GLuint index, GLint size, GLenum type, GLboolean normalized, GLsizei stride, const void *pointer);
void glVertexAttribIPointer(GLuint index, GLint size, GLenum type, GLsizei stride, const void *pointer); 
void glVertexAttribLPointer(GLuint index, GLint size, GLenum type, GLsizei stride, const void *pointer); 
```
index -> specifies the index of the generic vertex attribute to be modified
size -> specifies the number of components per generic vertex attribute. Must be 1, 2, 3, 4. Additionally, the symbolic constant **GL_BGRA** is accepted by glVertexAttribPointer. The initial value is 4.
type -> specifies the data type of each component in the array. The symbolic constants **GL_BYTE**, **GL_UNSIGNED_BYTE**, **GL_SHORT**, **GL_UNSIGNED_SHORT**, **GL_INT**, and **GL_UNSIGNED_INT** are accepted by glVertexAttribPointer and glVertexAttribIPointer. Additionally **GL_HALF_FLOAT**, **GL_FLOAT**, **GL_DOUBLE**, **GL_FIXED**, **GL_INT_2_10_10_10_REV**, **GL_UNSIGNED_INT_2_10_10_10_REV** and **GL_UNSIGNED_INT_10F_11F_11F_REV** are accepted by glVertexAttribPointer. **GL_DOUBLE** is also accepted by glVertexAttribLPointer and is the only token accepted by the type parameter for that function. The initial value is **GL_FLOAT**
normalized -> for glVertexAttribPointer, specifies whether fixed-point data values should be normalized ( **GL_TRUE** ) or converted directly as fixed point values ( **GL_FALSE** ) when they  are accessed
stride-> specifies the byte offset between consecutive generic vertex attributes. If stride is 0, the generic vertex attributes are understood to be tightly packed in the array. The initial value is 0.
pointer -> specifies the offset of the first component of the first generic vertex attribute in the array in the data store of the buffer currently bound to the **GL_ARRAY_BUFFER** target. The initial value is 0.
specify the location and data format of the array of generic vertex attributes at index index to use when rendering