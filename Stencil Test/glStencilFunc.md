set front and back function and reference value for stencil testing
```c
void glStencilFunc(GLenum func, GLint ref, GLuint mask);
```
func -> specifies the test function. Eight symbolic constants are valid: **GL_NEVER**, **GL_LESS**, **GL_LEQUAL**, **GL_GREATER**, **GL_GEQUAL**, **GL_EQUAL**, **GL_NOTEQUAL**, and **GL_ALWAYS**. The initial value is **GL_ALWAYS**
ref -> specifies the reference value for the stencil test. ref is clamped to the range \[0,2<sup>n−1</sup>\], where n is the number of bitplanes in the stencil buffer. The initial value is 0
mask -> specifies a mask that is ANDed with both the reference value and the stored stencil value when the test is done. The initial value is all 1's

The following values are accepted by func:
**GL_NEVER** -> Always fails
**GL_LESS** -> Passes if ( ref & mask ) < ( stencil & mask )
**GL_LEQUAL** -> Passes if ( ref & mask ) <= ( stencil & mask )
**GL_GREATER** -> Passes if ( ref & mask ) > ( stencil & mask )
**GL_GEQUAL** -> Passes if ( ref & mask ) >= ( stencil & mask )
**GL_EQUAL** -> Passes if ( ref & mask ) = ( stencil & mask )
**GL_NOTEQUAL** -> Passes if ( ref & mask ) != ( stencil & mask )
**GL_ALWAYS** -> Always passes