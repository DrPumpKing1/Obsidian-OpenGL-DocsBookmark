enable or disable writing into the depth buffer
```c
void glDepthMask(GLboolean flag);
```
flag -> specifies whether the depth buffer is enabled for writing. If flag is **GL_FALSE**, depth buffer writing is disabled. Otherwise, it is enabled. Initially, depth buffer writing is enabled