render primitives from array data
```c
void glDrawArrays(GLenum mode, GLint first, GLsizei count);
```
mode -> specifies what kind of primitives to render. Symbolic constants **GL_POINTS**, **GL_LINE_STRIP**, **GL_LINE_LOOP**, **GL_LINES**, **GL_LINE_STRIP_ADJACENCY**, **GL_LINES_ADJACENCY**, **GL_TRIANGLE_STRIP**, **GL_TRIANGLE_FAN**, **GL_TRIANGLES**, **GL_TRIANGLE_STRIP_ADJACENCY**, **GL_TRIANGLES_ADJACENCY** and **GL_PATCHES** are accepted
first -> specifies the starting index in the enabled arrays
count -> specifies the number of indices to be rendered
specifies multiple geometric primitives with very few subroutine calls. Instead of calling a GL procedure to pass each individual vertex, normal, texture coordinate, edge flag, or color, you can prespecify separate arrays of vertices, normals, and colors and use them to construct a sequence of primitives with a single call