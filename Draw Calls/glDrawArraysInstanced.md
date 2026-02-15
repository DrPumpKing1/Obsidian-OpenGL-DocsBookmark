draw multiple instances of a range of elements
```c
void glDrawArraysInstanced(GLenum mode, GLint first, GLsizei count, GLsizei instancecount);
```
mode -> specifies what kind of primitives to render. Symbolic constants **GL_POINTS**, **GL_LINE_STRIP**, **GL_LINE_LOOP**, **GL_LINES**, **GL_LINE_STRIP_ADJACENCY**, **GL_LINES_ADJACENCY**, **GL_TRIANGLE_STRIP**, **GL_TRIANGLE_FAN**, **GL_TRIANGLES**, **GL_TRIANGLE_STRIP_ADJACENCY**, **GL_TRIANGLES_ADJACENCY** and **GL_PATCHES** are accepted
first -> specifies the starting index in the enabled arrays
count -> specifies the number of indices to be rendered
instancecount -> specifies the number of instances of the specified range of indices to be rendered