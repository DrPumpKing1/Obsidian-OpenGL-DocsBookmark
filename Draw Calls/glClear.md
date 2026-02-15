clear buffers to preset values
```c
void glClear(GLbitfield mask);
```
mask -> bitwise OR of masks that indicate the buffers to be cleared. The three masks are **GL_COLOR_BUFFER_BIT**, **GL_DEPTH_BUFFER_BIT**, **GL_STENCIL_BUFFER_BIT**
sets the bitplane area of the window to values previously selected by glClearColor, glClearDepth, and glClearStencil