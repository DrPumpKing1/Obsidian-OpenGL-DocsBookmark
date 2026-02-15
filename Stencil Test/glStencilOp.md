set front and back stencil test actions
```c
void glStencilOp(GLenum sfail, GLenum dpfail, GLenum dppass);
```
sfail -> specifies the action to take when the stencil test fails. Eight symbolic constants are accepted: **GL_KEEP**, **GL_ZERO**, **GL_REPLACE**, **GL_INCR**, **GL_INCR_WRAP**, **GL_DECR**, **GL_DECR_WRAP**, **GL_INVERT**. The initial value is **GL_KEEP**
dpfail -> specifies the stencil action when the stencil test passes, but the depth test fails. dpfail accepts the same symbolic constants as sfail. The initial value is **GL_KEEP**.
dppass -> specifies the stencil action when both the stencil test and the depth test pass, or when the stencil test passes and either there is no depth buffer or depth testing is not enabled. dppass accepts the same symbolic constants as sfail. The initial value is **GL_KEEP**.
Stenciling, like depth-buffering, enables and disables drawing on a per-pixel basis. You draw into the stencil planes using GL drawing primitives, then render geometry and images, using the stencil planes to mask out portions of the screen. Stenciling is typically used in multipass rendering algorithms to achieve special effects, such as decals, outlining, and constructive solid geometry rendering

glStencilOp takes three arguments that indicate what happens to the stored stencil value while stenciling is enabled. If the stencil test fails, no change is made to the pixel's color or depth buffers, and sfail specifies what happens to the stencil buffer contents. The following eight actions are possible.

**GL_KEEP** -> Keeps the current value
**GL_ZERO** -> Sets the stencil buffer value to 0
**GL_REPLACE** -> Sets the stencil buffer value to ref, as specified by glStencilFunc
**GL_INCR** -> Increments the current stencil buffer value. Clamps to the maximum representable unsigned value
**GL_INCR_WRAP** -> Increments the current stencil buffer value. Wraps stencil buffer value to zero when incrementing the maximum representable unsigned value
**GL_DECR** -> Decrements the current stencil buffer value. Clamps to 0
**GL_DECR_WRAP** -> Decrements the current stencil buffer value. Wraps stencil buffer value to the maximum representable unsigned value when decrementing a stencil buffer value of zero
**GL_INVERT** -> Bitwise inverts the current stencil buffer value.