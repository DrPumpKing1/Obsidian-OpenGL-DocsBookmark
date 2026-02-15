specify whether front- or back-facing facets can be culled
```c
void glCullFace(GLenum mode);
```
mode -> specifies whether front- or back-facing facets are candidates for culling. Symbolic constants **GL_FRONT**, **GL_BACK**, and **GL_FRONT_AND_BACK** are accepted. The initial value is **GL_BACK**
specifies whether front- or back-facing facets are culled (as specified by mode) when facet culling is enabled

If mode is **GL_FRONT_AND_BACK**, no facets are drawn, but other primitives such as points and lines are drawn.