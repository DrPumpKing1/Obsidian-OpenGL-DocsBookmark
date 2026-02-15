render primitives from array data
```c
void glDrawElements(GLenum mode, GLsizei count, GLenum type, const void *indices);
```
mode -> specifies what kind of primitives to render. Symbolic constants **GL_POINTS**, **GL_LINE_STRIP**, **GL_LINE_LOOP**, **GL_LINES**, **GL_LINE_STRIP_ADJACENCY**, **GL_LINES_ADJACENCY**, **GL_TRIANGLE_STRIP**, **GL_TRIANGLE_FAN**, **GL_TRIANGLES**, **GL_TRIANGLE_STRIP_ADJACENCY**, **GL_TRIANGLES_ADJACENCY** and **GL_PATCHES** are accepted
count -> specifies the number of elements to be rendered
type -> specifies the type of the values in indices. Must be one of **GL_UNSIGNED_BYTE**, **GL_UNSIGNED_SHORT**, **GL_UNSIGNED_INT**
indices -> specifies a byte offset (cast to a pointer type) into the buffer bound to **GL_ELEMENT_ARRAY_BUFFER** to start reading indices from
specifies multiple geometric primitives with very few subroutine calls. Instead of calling a GL function to pass each individual vertex, normal, texture coordinate, edge flag, or color, you can prespecify separate arrays of vertices, normals, and so on, and use them to construct a sequence of primitives with a single call