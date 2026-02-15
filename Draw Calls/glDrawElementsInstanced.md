draw multiple instances of a set of elements
```c
void glDrawElementsInstanced(GLenum mode, GLsizei count, GLenum type, const void *indices, GLsizei instancecount);
```
mode -> specifies what kind of primitives to render. Symbolic constants **GL_POINTS**, **GL_LINE_STRIP**, **GL_LINE_LOOP**, **GL_LINES**, **GL_LINE_STRIP_ADJACENCY**, **GL_LINES_ADJACENCY**, **GL_TRIANGLE_STRIP**, **GL_TRIANGLE_FAN**, **GL_TRIANGLES**, **GL_TRIANGLE_STRIP_ADJACENCY**, **GL_TRIANGLES_ADJACENCY** and **GL_PATCHES** are accepted
count -> specifies the number of elements to be rendered
type -> specifies the type of the values in indices. Must be one of **GL_UNSIGNED_BYTE**, **GL_UNSIGNED_SHORT**, **GL_UNSIGNED_INT**
indices -> specifies a byte offset (cast to a pointer type) into the buffer bound to **GL_ELEMENT_ARRAY_BUFFER** to start reading indices from
instancecount -> specifies the number of instances of the specified range of indices to be rendered